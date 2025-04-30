# Devops and Infrastructure

## Azure Terraform

The terraform code for azure is held within the [Capgemini-RAISE-UK/RAISE-CORE-Terraform](https://github.com/Capgemini-RAISE-UK/RAISE-CORE-Terraform) repository  

The devops code is held within the [Capgemini-RAISE-UK/RAISE-DEVOPS](https://github.com/Capgemini-RAISE-UK/RAISE-DEVOPS) repository

### Azure POC Setup

Currently we are testing within the Azure Subscription / Resource Group

| Name | Type | Id / Description |
| ------- | ---- | ------------- |
| capgemini.onmicrosoft.com | Tenant | 76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61 |
| HMRC Market Unit GenAI Initiative | Subscription | 5089a88c-3250-49d7-af25-36725379a43f |
| [rg-terraform-test](https://portal.azure.com/#@capgemini.onmicrosoft.com/resource/subscriptions/5089a88c-3250-49d7-af25-36725379a43f/resourceGroups/rg-terraform-test/overview) |
Resource Group | Proof of Concept resources |
| vm-raise-test-build-agent | Virtual Machine | Linux build agent, linked to Azure Pipelines Agent Pool |

## Azure Devops

* [Azure Devops Setup](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/AzureDevopsSetup#azure-devops-setup)

### Azure Devops Pipelines

For more technical information see [Azure Devops Documentation](https://learn.microsoft.com/en-us/azure/devops/?view=azure-devops)

Where ever posable a data driven approach has been adopted, there may be some updates required to fully deploy to another 'Environment'.

```mermaid
---
title: Pipeline Summary
---

flowchart TD
  AzDO[Azure Devops: cg-hmrc-genai-costops] --> Proj-1[POC-Raise-Implementation]
  Proj-1 --> PipelinePoc[[Capgemini-RAISE-UK.RAISE-DEVOPS]]
  PipelinePoc --> gh-repo1[RAISE-DEVOPS]
  gh-repo1 --> mainYaml[/ azure\pipelines\Raise-Core-Terraform-CD-Stages.yml \]
  ```

We have setup a poc free (5-User) Azure Devops organisation: [cg-hmrc-genai-costops](https://dev.azure.com/cg-hmrc-genai-costops/)

The initial project set up [POC-Raise-Implementation](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation) is just a `shell` to implement Azure Pipelines (`yaml`) with scripts and code held within [Capgemini-RAISE-UK](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Capgemini-RAISE-UK_main) organisation.

The following repositories are referenced for pipeline and terraform code:

* [RAISE-DEVOPS](https://github.com/Capgemini-RAISE-UK/RAISE-DEVOPS)
  * [Pipeline: Capgemini-RAISE-UK.RAISE-DEVOPS](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation/_build?definitionId=11)  
* [RAISE-CORE-Terraform](https://github.com/Capgemini-RAISE-UK/RAISE-CORE-Terraform)

### Build Execution

Builds are setup to execute manually, against any branch within the RAISE-DEVOPS repository, using:

```:yaml
azure/pipelines/Raise-Core-Terraform-CD-Stages.yml
```

#### Parameters

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| Environment ID | string | poc | A code which determines the variables and settings used |
| Run Action | string | apply | Apply will deploy or destroy will remove NB: A plan is always run |
| Implement Plan | boolean | false | If false the generated plan is not executed |

#### Variables

Common variables are pre loaded from `/common-deploy-var.yml`

#### Pipeline Execution

##### Initialise for each job

```mermaid
flowchart TD
  Init-Checkout-self[(RAISE-DEVOPS)] --> Init-Checkout-terraform[(RAISE-CORE-Terraform)]
  Init-Checkout-terraform --> Job-Setup[[Prerequisite Setup]]
  Init-Checkout-terraform --> jobPlan_PrevJobOk{Setup ran successfully?}
  jobPlan_PrevJobOk -->|No| PipelineStop((STOP PIPELINE))
  jobPlan_PrevJobOk -->|Yes| Job-Plan[[Terraform Create Plan]]
  Init-Checkout-terraform --> jobRun_PrevJobOk{Create Plan ran successfully?}
  jobRun_PrevJobOk -->|No| PipelineStop((STOP PIPELINE))
  jobRun_PrevJobOk -->|Yes| jobRun_Flag{Run Apply or Destroy?}
  jobRun_Flag -->|No| PipelineStop((STOP PIPELINE))
  jobRun_Flag -->|Yes| jobRun[[Terraform Implement Plan]]

```

##### Prerequisite Setup

```mermaid
flowchart TD
  step-100-pwshInstall[[Install Required PowerShell Modules]] --> step-200-yamlvar2json([Convert 'xxx-tf-deploy-var.yaml' to json])
  step-200-yamlvar2json --> step-300-TfBackend[[Ensure terraform backend is created]]
  step-200-yamlvar2json --> |Artifacts Staging| step-200-var-json-file[(xxx-tf-deploy-var.json)]
  step-200-var-json-file --> |Read| step-300-TfBackend
  step-300-TfBackend --> step-300-RG[Ensure 'tfvar.backend.rg.name' resource group exists]
  step-300-RG --> step-300-SA[Ensure 'tfvar.backend.storage.account.name' storage account exists]
  step-300-SA --> step-300-SA-Container[Ensure 'tfvar.backend.container.name' storage account container exists]
  step-300-TfBackend -->|Make artifacts available| step-400-Publish[/Publish to Build/]
  step-200-yamlvar2json --> step-400-Publish
```

##### Terraform Create Plan

```mermaid
flowchart TD
  step-100-Download[[Download Build Artifacts]] --> |Artifacts Staging| step-100-var-json-file[(xxx-tf-deploy-var.json)]
  step-100-Download --> step-200-Install-TF[[Install Terraform]]
  %% START: Detokenize terraform files
  step-200-Install-TF --> |/scripts/pwsh/ReplaceTokensInTerraformFiles.ps1| step-300-TF-Detokenize[[Replace Tokens In Terraform Files']]
  step-100-var-json-file --> |Read|step-300-TF-Detokenize
  step-300-TF-Detokenize --> |Replace Tokens| step-310-TF-Detokenize[('main.tf' and 'terraform.tfvars')]
  %% END:  Detokenize terraform files
  step-300-TF-Detokenize --> |/scripts/pwsh/TerraformCreatePlan.ps1| step-400-TF-Plan[[Create Terraform Plan 'apply or destroy']]
  step-400-TF-Plan --> step-400-SetLoc[Set folder to 'RAISE-CORE-Terraform/Terraform_azure']
  step-400-SetLoc --> step-400-FindTfVars{terraform.tfvars exits?}
  step-400-FindTfVars --> |No| PipelineStop((STOP PIPELINE))
  step-400-FindTfVars --> |Yes| step-400-Flag{Apply or Destroy?}
  step-400-Flag --> |Apply| step-400-RunTfPlanApply[terraform plan for apply]
  step-400-Flag --> |Destroy| step-400-RunTfPlanDestroy[terraform plan for destroy]
  step-400-RunTfPlanApply --> |Artifacts Staging| step-400-TfPlanFile[raise-cd-xxx-1.0.yyyymmdd.rev.tfplan]
  step-400-RunTfPlanDestroy --> |Artifacts Staging| step-400-TfPlanFile
  step-400-TF-Plan --> |Make artifacts available| step-500-Publish[/Publish to Build/]
  step-400-TfPlanFile --> step-500-Publish
```

##### Terraform Implement Plan

```mermaid
flowchart TD
  step-100-Download[[Download Build Artifacts]] --> |Artifacts Staging| step-110-Download[(xxx-tf-deploy-var.json)]
  step-100-Download --> |Artifacts Staging| step-120-Download[(raise-cd-xxx-1.0.yyyymmdd.rev.tfplan)]
  step-100-Download --> step-200-Install-TF[[Install Terraform]]
  %% START: Detokenize terraform files
  step-200-Install-TF --> |/scripts/pwsh/ReplaceTokensInTerraformFiles.ps1| step-300-TF-Detokenize[[Replace Tokens In Terraform Files']]
  step-110-Download --> |Read|step-300-TF-Detokenize
  step-300-TF-Detokenize --> |Replace Tokens| step-310-TF-Detokenize[('main.tf' and 'terraform.tfvars')]
  %% END:  Detokenize terraform files
  step-300-TF-Detokenize --> |/scripts/pwsh/TerraformCreatePlan.ps1| step-400-TF-Apply[[Execute Terraform Plan']]
  step-120-Download --> |Read|step-400-TF-Apply
  step-400-TF-Apply --> step-410-TF-Apply[Set folder to 'RAISE-CORE-Terraform/Terraform_azure']
  step-410-TF-Apply --> step-420-TF-Apply{terraform.tfvars exits?}
  step-420-TF-Apply --> |No| PipelineStop((STOP PIPELINE))
  step-420-TF-Apply --> |Yes| step-430-TF-Apply{Apply or Destroy?}
  step-430-TF-Apply --> |Apply| step-440-TF-Apply[terraform apply]
  step-430-TF-Apply --> |Apply| step-450-TF-Apply[terraform destroy]
```
