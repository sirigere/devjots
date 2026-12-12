---
layout: post
author: Sanjeev
comments: true
categories: [Azure, Terraform, Datadog]
tags: [Azure, AppService, Terraform, Datadog, PowerShell, SiteExtension]
identifier: Terraform-Datadog-AppService-Extension
title: Installing the Datadog App Service Extension with Terraform
---

Recently, I needed to install the Datadog site extension across several Azure App Service
applications. The applications use different technology stacks, and some use private
endpoints, so this needed to be reliable, reusable, and easy to roll out.

The result was a Terraform module that follows a simple stop-install-start lifecycle:

1. Stop the App Service application.
2. Install or upgrade the extension.
3. Verify that the requested version is installed.
4. Start the application again.

This is a description of the approach and lessons learned, not a drop-in implementation.
The exact Datadog package URL and installation details should be verified for your
environment.

## Start with the Application Lifecycle

Stopping the application before installing or upgrading the extension is important. It
reduces the chance of an application process continuing to use files while they are being
changed.

The module should also restore the application to a running state if installation fails.
That recovery behavior should not hide the original failure; Terraform should still report
the operation as unsuccessful.

I used Azure CLI for the App Service stop and start operations:

```powershell
az webapp stop --ids $AppResourceId
az webapp start --ids $AppResourceId
```

## Why AzApi Was Not the Final Design

My initial implementation used the AzApi provider. It worked for experimenting with Azure
operations, but it did not give me enough control over the complete lifecycle for a
multi-application rollout.

The requirements included retrying temporary failures, downloading the package, verifying
the installed version, stopping and starting the application, and making the operation
safe to run again.

For this module, a lifecycle script was easier to understand and maintain. AzApi was no
longer needed for this extension operation.

## Terraform Parallelism Amplified Failures

I also used Azure CLI for the extension installation at first. When Terraform ran with a
parallelism of 10, multiple installations failed at the same time.

I switched the installation step to PowerShell `Invoke-WebRequest` to retrieve the verified
package from the CDN URL. Azure CLI continued to make sense for stopping and starting the
application:

```powershell
az webapp stop --ids $AppResourceId
Invoke-WebRequest -Uri $CdnUrl -OutFile $PackagePath -UseBasicParsing
az webapp start --ids $AppResourceId
```

Azure throttling, CDN availability, application restarts, and runner network limits can all
contribute to failures during a large rollout. In my environment, controlling parallelism
and adding retries was necessary.

I began the rollout with:

```shell
terraform apply -parallelism=1
```

Parallelism was increased gradually only after validating the subscription, region, and
runner. A low initial parallelism is much safer than discovering limits across dozens of
applications at once.

## Made the Solution Reusable

I wrapped the lifecycle in a Terraform module with explicit inputs for:

- App Service resource ID
- Application name
- Optional deployment slot
- Extension name
- Extension version
- CDN URL
- Retry count and retry delay

The extension name was deliberately an input. It should not be inferred from a generic
application name or package filename. This matters because the extension name can vary
across technology stacks.

I used `terraform_data` to represent the externally managed lifecycle operation and rerun
it when the desired values changed.

The useful replacement triggers were:

```hcl
triggers_replace = [
  var.app_resource_id,
  var.extension_name,
  var.extension_version,
]
```

This makes changes to the application or requested extension version trigger a new
lifecycle operation.

## Private Endpoints Need an Explicit Dependency

For applications that do not allow public network access, private endpoint creation must
finish before the extension installation starts.

The Terraform lifecycle resource should declare the private endpoint as a dependency:

```hcl
resource "terraform_data" "private_app_extension" {
  input = var.app_resource_id

  depends_on = [
    azurerm_private_endpoint.app
  ]
}
```

This dependency controls execution order. It does not guarantee network access. DNS,
private routing, and access from the Terraform runner must also be available.

We therefore made the private endpoint dependency conditional for private applications.
Public applications do not need the dependency.

## Verify the Version

A successful download or installation script is not enough. Terraform also needs to verify
that the requested extension name and version are present.

The verification logic should distinguish:

- Extension missing
- Wrong extension version
- Partial installation
- Temporary propagation delay
- Permanent configuration error

Temporary propagation failures can be retried. A definite mismatch should fail the
operation.

Running Terraform again should also detect drift and repair a manually removed or changed
extension.

## Extension Names Vary by Stack

The module should keep the extension name explicit, because the same Datadog extension may
not apply to every runtime in the same way.

For example, .NET, Java, Node.js, and other deployment stacks may use different package or
extension names. The application configuration should contain the stack-specific values
rather than relying on one global name.

Slot-specific installations require additional care. We confirmed how installation,
version verification, stop, and start behave for each deployment model before expanding the
rollout.

## Retry Strategy

Retries covered temporary CDN download, DNS, Azure throttling, stop, start, and verification
failures.

At first, I used delays such as 15, 30, 60, 120, and 240 seconds. The exact retry count and
timeout should match the environment and application startup time.

Some failures should not be retried:

- Missing application identity
- Invalid CDN URL or missing package
- Unsupported extension name
- Authentication failure
- A confirmed wrong version that cannot be resolved by waiting

The module should always preserve the original installation error and attempt application
start recovery separately.

## Rollout Approach

I applied the module in small groups:

1. One pilot application
2. A public network application
3. A private network application
4. Application groups by environment or technology stack

Before broad rollout, we tested installation failure and forced recovery, private endpoint
networking, version drift, and stop/start behavior.

This approach turned a fragile one-time installation into a reusable Terraform lifecycle:
Azure CLI for stop and start, `Invoke-WebRequest` for package retrieval, explicit extension
inputs, private endpoint ordering, retries, and version verification.
