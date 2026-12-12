---
layout: post
author: Sanjeev
comments: true
categories: [Azure, Terraform, Datadog]
tags: [Azure, AppService, Terraform, Datadog, PowerShell, SiteExtension]
identifier: Terraform-Datadog-AppService-Extension
title: Installing the Datadog App Service Extension with Terraform
---

Installing or upgrading a Datadog site extension on Azure App Service requires more care than
running a conventional Terraform resource. When applications run across multiple stacks,
subscriptions, and private networks, lifecycle ordering and repeatability become important.

While installing the Datadog extension on several App Service applications, I found that the
reliable sequence is:

1. Stop the application.
2. Download the verified extension package.
3. Install or upgrade the extension.
4. Verify the installed extension and version.
5. Start the application.
6. Repeat with retries for transient failures.

This article describes the reusable Terraform module pattern that grew out of that work.
The exact Datadog CDN URL, package format, extension name, and installation command must
be confirmed for each deployment environment. Those values should remain explicit inputs
rather than being guessed or hard-coded in a generic module.

## Start with the Application Lifecycle

The stop-install-start sequence is important because an application may continue executing
while its runtime files are being changed. Changing the extension during active requests can
produce inconsistent behavior, partial deployments, or a process that is still loaded with
the previous version.

```text
Stop
  |
  +--> Wait for Azure to complete the stop
  |
Download package
  |
Install extension
  |
Verify extension and version
  |
Start
```

The module should always attempt to start the application after a failure. This behavior
protects availability, but it must not hide the original installation error. Terraform should
still report the lifecycle operation as failed.

## Why AzApi Was Not the Final Design

AzApi is useful for Azure operations that do not have a mature provider resource. I initially
used it to control the extension lifecycle, but the implementation did not provide enough
control over retries, package download, validation, and failure recovery.

The final design used Azure CLI for application stop and start:

```powershell
az webapp stop --ids $AppResourceId
az webapp start --ids $AppResourceId
```

Package retrieval and lifecycle control were handled with PowerShell:

```powershell
Invoke-WebRequest `
    -Uri $CdnUrl `
    -OutFile $PackagePath `
    -MaximumRedirection 10 `
    -UseBasicParsing
```

Azure CLI was the right fit for lifecycle operations. It was not the right mechanism for
automating every installation step, because installation needs the verified Datadog package
procedure and explicit package or version validation.

## Terraform Parallelism Can Amplify Failures

Terraform defaults to parallel operations. A parallelism of 10 caused many simultaneous
extension installations to fail.

I had initially used Azure CLI for the installation too, but parallel execution made that
approach unreliable. Switching the installation step to PowerShell `Invoke-WebRequest`
worked for retrieving the verified package and gave the module a simpler, more predictable
installation workflow. Azure CLI still made sense for stop and start:

```powershell
az webapp stop --ids $AppResourceId
Invoke-WebRequest -Uri $CdnUrl -OutFile $PackagePath -UseBasicParsing
az webapp start --ids $AppResourceId
```

The likely contributing factors include Azure throttling, CDN availability, application
restart activity, network limits on the Terraform runner, and insufficient time for a
previous installation to settle.

Start a rollout with low parallelism:

```shell
terraform apply -parallelism=1
```

After verifying the application lifecycle, increase parallelism gradually:

```shell
terraform apply -parallelism=2
terraform apply -parallelism=5
```

Choose the final limit only after measuring the target subscription and region. The module
can also stagger operations or use a separate rollout map, but Terraform parallelism alone
should not be used as the retry mechanism.

## Build a Reusable Module

A useful module separates external lifecycle operations from the infrastructure that creates
the App Services.

```text
modules/app-service-extension/
  main.tf
  variables.tf
  outputs.tf
  scripts/install-extension.ps1
```

### Variables

The module should receive the application identity and desired extension state explicitly:

```hcl
variable "app_resource_id" {
  type = string
}

variable "app_name" {
  type = string
}

variable "slot_name" {
  type    = string
  default = null
}

variable "extension_name" {
  type = string
}

variable "extension_version" {
  type = string
}

variable "extension_cdn_url" {
  type = string
}

variable "package_checksum" {
  type    = string
  default = null
}

variable "max_retries" {
  type    = number
  default = 5
}

variable "retry_delay_seconds" {
  type    = number
  default = 15
}
```

The extension name is deliberately an input. It must not be inferred from a generic
application name or package filename.

### External Lifecycle Resource

Terraform's `terraform_data` resource can represent an external operation and rerun it when
the desired inputs change:

```hcl
resource "terraform_data" "app_service_extension" {
  triggers_replace = [
    var.app_resource_id,
    var.extension_name,
    var.extension_version,
    var.extension_cdn_url,
    var.package_checksum,
  ]

  provisioner "local-exec" {
    environment = {
      APP_RESOURCE_ID   = var.app_resource_id
      APP_NAME          = var.app_name
      SLOT_NAME         = var.slot_name == null ? "" : var.slot_name
      EXTENSION_NAME    = var.extension_name
      EXTENSION_VERSION = var.extension_version
      CDN_URL           = var.extension_cdn_url
      MAX_RETRIES       = tostring(var.max_retries)
      RETRY_DELAY       = tostring(var.retry_delay_seconds)
    }

    command = "pwsh -NoProfile -File ${path.module}/scripts/install-extension.ps1"
  }
}
```

Use the resource type supported by the Terraform version in the repository. A mature
module should also avoid running against multiple slot names unless slot behavior has been
explicitly tested.

## PowerShell Lifecycle Script

A compact module script should stop the application, install the package, verify the version,
and always start the application:

```powershell
$ErrorActionPreference = "Stop"

function Invoke-WithRetry {
    param(
        [Parameter(Mandatory)]
        [scriptblock]$Operation,
        [Parameter(Mandatory)]
        [string]$Description
    )

    $maxRetries = [int]$env:MAX_RETRIES
    $delay = [int]$env:RETRY_DELAY

    for ($attempt = 1; $attempt -le $maxRetries; $attempt++) {
        try {
            & $Operation
            return
        }
        catch {
            if ($attempt -eq $maxRetries) {
                throw "$Description failed after $maxRetries attempts: $($_.Exception.Message)"
            }

            $backoff = $delay * [Math]::Pow(2, $attempt - 1)
            Write-Warning "$Description failed. Retrying in $backoff seconds."
            Start-Sleep -Seconds $backoff
        }
    }
}

function Stop-App {
    Invoke-WithRetry -Description "Stopping App Service" -Operation {
        az webapp stop --ids $env:APP_RESOURCE_ID
        if ($LASTEXITCODE -ne 0) {
            throw "Azure CLI failed to stop App Service."
        }
    }
}

function Start-App {
    Invoke-WithRetry -Description "Starting App Service" -Operation {
        az webapp start --ids $env:APP_RESOURCE_ID
        if ($LASTEXITCODE -ne 0) {
            throw "Azure CLI failed to start App Service."
        }
    }
}

function Install-Extension {
    Invoke-WithRetry -Description "Downloading the extension" -Operation {
        $packageDirectory = Join-Path ([IO.Path]::GetTempPath()) "app-service-extension"
        $packagePath = Join-Path $packageDirectory "$env:EXTENSION_NAME-$env:EXTENSION_VERSION.package"

        New-Item -ItemType Directory -Force -Path $packageDirectory | Out-Null
        Remove-Item -Force -ErrorAction SilentlyContinue $packagePath

        Invoke-WebRequest `
            -Uri $env:CDN_URL `
            -OutFile $packagePath `
            -MaximumRedirection 10 `
            -UseBasicParsing

        if (-not (Test-Path $packagePath)) {
            throw "The extension package was not downloaded."
        }
    }

    # Replace this section with the verified package installation procedure
    # for the target App Service runtime and Datadog extension release.
}

function Confirm-InstalledVersion {
    # Query the supported App Service location or management API and compare
    # the observed extension name and version with EXTENSION_NAME and
    # EXTENSION_VERSION. Propagation may require verification retries.
}

Stop-App

try {
    Install-Extension
    Confirm-InstalledVersion
}
finally {
    Start-App
}
```

The package installation and version verification sections are intentionally
environment-specific. The exact Datadog package format and supported verification method
must be obtained from the package or release documentation used by the organization.

## Always Verify the Installed Version

Terraform state can show that a resource ran successfully even when Azure has drifted or the
extension was not installed completely.

The verification phase should:

- Read the installed extension name.
- Read the installed extension version.
- Compare the result with the requested values.
- Distinguish missing, wrong, partial, and old installations.
- Retry only temporary propagation failures.
- Fail conclusively when the observed version does not match after retries.

The CDN URL alone is not sufficient for drift detection. Package URLs can remain unchanged
while content changes, depending on the release process. A package checksum or immutable
release identifier should be included when available.

```hcl
triggers_replace = [
  var.app_resource_id,
  var.extension_name,
  var.extension_version,
  var.extension_cdn_url,
  var.package_checksum,
]
```

After a manual removal or version change, running Terraform again should trigger the
lifecycle resource and restore the desired state.

## Extension Names Vary Across Technology Stacks

Do not assume that one extension name works for every runtime. The name and package can vary
for applications such as .NET, Java, Node.js, and other deployment stacks. The appropriate
combination should be stored in application configuration:

```hcl
applications = {
  dotnet-app = {
    app_name          = "orders-api"
    extension_name    = "verified-dotnet-extension-name"
    extension_version = "verified-dotnet-extension-version"
  }

  node-app = {
    app_name          = "customer-worker"
    extension_name    = "verified-node-extension-name"
    extension_version = "verified-node-extension-version"
  }
}
```

The values in this example are placeholders. Before a rollout, confirm:

- The supported extension name for each stack.
- Whether the package is slot-specific or shared.
- Whether different runtimes require different package locations.
- Whether slot-specific start and stop arguments are needed.
- Whether application restart behavior differs by runtime.

Keeping extension names explicit prevents a generic module from silently targeting the
wrong runtime.

## Private Endpoints Change the Dependency Graph

When public network access to App Service is disabled, the private endpoint and DNS routing
must exist before extension installation begins.

The Terraform resource that performs the lifecycle operation should depend on the private
endpoint resource:

```hcl
resource "terraform_data" "private_app_extension" {
  input = var.app_resource_id

  depends_on = [
    azurerm_private_endpoint.app
  ]

  provisioner "local-exec" {
    command = "pwsh -NoProfile -File ./install-extension.ps1"
  }
}
```

A private endpoint dependency controls ordering, but it does not guarantee network
accessibility. DNS resolution and routing from the Terraform runner must also be tested.
The runner may need access to both private App Service routes and the public CDN.

If public access is enabled, the private endpoint dependency is unnecessary. For private
applications, adding the dependency prevents a race where the installation starts before
private networking is ready.

## Retry Strategy

Retries should cover transient CDN, DNS, Azure throttling, stop, start, and verification
failures. A sensible starting sequence is 15, 30, 60, 120, and 240 seconds.

Do not retry deterministic failures such as:

- Missing application identity.
- Invalid CDN URL or missing package.
- Unsupported extension name.
- Authentication failure.
- A confirmed wrong version that cannot be resolved by waiting.

Every retry should preserve the last useful error and attempt count. A package download
failure and an application start failure should be reported independently.

The application should not remain stopped indefinitely after an installation failure.
The script should use a `finally`-style start operation so that an installation or
verification exception cannot accidentally skip recovery.

## Apply Across Many Applications

Map applications to the reusable module with `for_each`:

```hcl
module "datadog_extension" {
  for_each = var.applications
  source   = "./modules/app-service-extension"

  app_resource_id     = each.value.app_resource_id
  app_name            = each.value.app_name
  slot_name           = try(each.value.slot_name, null)
  extension_name      = each.value.extension_name
  extension_version   = each.value.extension_version
  extension_cdn_url   = var.datadog_extension_cdn_url
  package_checksum    = try(each.value.package_checksum, null)
  max_retries         = 5
  retry_delay_seconds = 15
}
```

Roll out in small groups:

1. Start with one pilot application.
2. Test public and private network configurations.
3. Verify stop, install, version check, and start.
4. Test installation failure and forced recovery.
5. Run with `-parallelism=1`.
6. Increase parallelism gradually.
7. Roll out by environment or application group.

Avoid applying an unbounded `for_each` across hundreds of applications until the lifecycle
has been measured in production-like conditions.

## Production Checklist

Before broad rollout, confirm:

- The exact CDN URL and package format.
- The exact installation procedure.
- The extension name for every runtime.
- Whether the extension is slot-specific.
- The supported method for reading installed versions.
- Whether package URLs are immutable or require a checksum.
- Private endpoint DNS and runner routing.
- Azure CLI authentication and required permissions.
- Retry and timeout behavior.
- Stop and start behavior for deployment slots.
- Recovery after download, install, verification, and start failures.
- Terraform drift behavior after manual changes.

The result is not simply a wrapper around AzApi or an Azure CLI loop. It is a controlled
lifecycle module that uses Azure CLI for App Service start and stop, PowerShell and
`Invoke-WebRequest` for verified package retrieval, explicit extension identity, private
network dependencies, bounded retries, and independent drift verification.
