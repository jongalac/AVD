# MintyBreeze Bicep examples

The [Templates](Templates/) folder contains separate Bicep deployments. The [Parameters](Parameters/) folder contains sample inputs. Review both before assembling a deployment.

| Area | Templates | Purpose |
| --- | --- | --- |
| Network | [Network](Templates/Network/) | Network security group and virtual network with subnet. |
| Image build | [VM](Templates/VM/) and [SIG](Templates/SIG/) | Windows 10 VM example and Azure Compute Gallery image definition and version examples. |
| AVD | [AVD](Templates/AVD/) | Host pool, session host VM deployment, application-group assignment and diagnostics examples. |
| Supporting services | [KeyVault](Templates/KeyVault/) and [LogAnalytics](Templates/LogAnalytics/) | Vault and secret deployment example and Log Analytics workspace. |

Start by mapping network, image and AVD resource dependencies. Supply existing resource IDs or deploy the corresponding templates first. Review join and registration inputs and pass sensitive values through your deployment tooling. Check any module references locally before deployment. The `test.bicep` and `test.json` files are separate exploratory examples.
