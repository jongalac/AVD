# StrawberryBanana Azure DevOps pipeline

This example uses Azure DevOps to orchestrate ARM template deployments for an AVD lab. The [master pipeline](DevOps%20Pipelines/Master/deploy-avd-environment.yml) sets `trigger: none` for manual runs.

1. The pipeline creates a resource group, network security group and virtual network.
2. It creates a shared image gallery and builds an initial VM, then prepares the VM with Sysprep and creates a gallery image version.
3. It deploys the AVD environment and provisions the first session host.

The pipeline uses the `StrawberryVariables` variable group and an Azure Resource Manager service connection. Review the [parameter files](Parameters/), [ARM templates](Templates/) and [pipeline helper](DevOps%20Pipelines/Templates/create-pipelinevariables.yml). Compare the YAML paths with the checkout layout. Several paths use `StrawberryBanana/` directly under `Build.SourcesDirectory`, while the example lives under `Deployment/StrawberryBanana/` in this repository.
