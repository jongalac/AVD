# Azure Virtual Desktop deployment examples

This repository collects several approaches to building an Azure Virtual Desktop (AVD) lab. Each folder is a separate example with its own assumptions and inputs.

| Example | Approach | Start here |
| --- | --- | --- |
| [CoconutBeach](Deployment/CoconutBeach/) | Az PowerShell | [deploy-avd.ps1](Deployment/CoconutBeach/deploy-avd.ps1) builds Azure networking, a VM image, an AVD host pool, a desktop application group, a workspace and a session host. It also creates a Key Vault and includes role assignment and Start VM on Connect steps. |
| [MintyBreeze](Deployment/MintyBreeze/) | Bicep | [Template and parameter guide](Deployment/MintyBreeze/README.md) maps the modular templates and their dependencies. |
| [OrangeSunset](Deployment/OrangeSunset/) | Azure CLI from PowerShell | [avd-azure-cli-commands.ps1](Deployment/OrangeSunset/avd-azure-cli-commands.ps1) walks through deployment commands, image preparation and VM extensions, including Microsoft Entra join examples. |
| [PineappleCitrus](Deployment/PineappleCitrus/) | Azure Resource Manager REST from PowerShell | [Authentication example](Deployment/PineappleCitrus/authentication.ps1) and [REST commands](Deployment/PineappleCitrus/rest-apicommands.ps1) cover networking, image preparation, AVD resources, diagnostics and session host registration. |
| [StrawberryBanana](Deployment/StrawberryBanana/) | Azure DevOps and ARM JSON | [Pipeline guide](Deployment/StrawberryBanana/README.md) describes the pipeline inputs and sequence. |

## Before using an example

1. Pick the approach you want to study and read its scripts or templates in deployment order.
2. Check the target subscription, region, resource names, VM sizes and images, network ranges, identity and join method. Some examples contain inline environment settings and relative paths.
3. Use the tools and permissions required by that example. Az PowerShell, Azure CLI, Bicep and Azure DevOps each have different requirements. Review the permissions needed for role assignment, directory objects and deployment before running anything.
4. Validate the API versions and image SKUs against the target Azure environment. Test in a dedicated lab resource group or subscription. The examples can create billable resources and some generalise or shut down the image-building VM.

[addsessionhost.ps1](Deployment/CoconutBeach/addsessionhost.ps1) is a session host setup helper. The Sysprep scripts are image preparation examples. Review their target VM and inputs before use.
