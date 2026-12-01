# Basic Administration with Azure Cloud Shell

## Objective
Practise basic Azure administration using Azure Cloud Shell and Azure CLI, including confirming subscription context and inspecting common Azure resources.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal
- Azure Cloud Shell
- Azure CLI

## Architecture
This lab focused on administrative access rather than deployment. Azure Cloud Shell provided a browser-based terminal for managing resources in the temporary subscription.

## Configuration
- Launched Azure Cloud Shell
- Selected the appropriate shell environment
- Confirmed the active subscription context
- Used Azure CLI to inspect Azure resources
- Reviewed authentication, permission, subscription-context and shell issues

## What I Did
I used Cloud Shell to administer Azure without relying entirely on Portal navigation. I practised reasoning about CLI syntax as `az -> resource/service -> action -> options` rather than memorising long command strings.

Commands reviewed included:

```bash
az vm list
az group list
az vm show
```

## Verification / Evidence
I confirmed Cloud Shell operated against the intended temporary subscription and successfully queried resources with Azure CLI. No screenshots were retained because the evidence-capture process was introduced after this initial lab.

## What I Learned
Cloud Shell provides a browser-based Azure administration environment. I also learned to distinguish identity (who I am), permissions (what I can do), and subscription context (where the command is targeted).

## Security / Operational Considerations
Always confirm subscription context before administrative changes, particularly when an identity can access multiple subscriptions. Do not publish credentials, tokens, secrets or subscription identifiers from CLI output.

## Cleanup
The lab used a temporary Pluralsight sandbox. Resources and credentials were ephemeral.
