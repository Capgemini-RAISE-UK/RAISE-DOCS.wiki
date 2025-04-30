# Devops and Infrastructure

## Azure Terraform

### Azure Devops Pipelines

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

#### Pipeline Execution

```mermaid
---
title: Initialise for each job
---
flowchart TD
  Load-Common-Var([/common-deploy-var.yml]) --> Init-Checkout-self[(RAISE-DEVOPS)]
  Init-Checkout-self --> Init-Checkout-terraform[(RAISE-CORE-Terraform)]
  Init-Checkout-terraform --> Job-Setup[[Prerequisite Setup]]
  Init-Checkout-terraform --> Job-Plan[[Terraform Create Plan]]
  Init-Checkout-terraform --> jobRun_Flag{Run Apply or Destroy?}
  jobRun_Flag -->|No| PipelineStop((STOP PIPELINE))
  jobRun_Flag -->|Yes| jobRun[[Terraform Implement Plan]]

```

```mermaid
---
title: Prerequisite Setup
---
flowchart TD
  step-001-pwshInstall[[Install Required PowerShell Modules]] --> step-002-yamlvar2json([Convert 'xxx-tf-deploy-var.yaml' to json])
  step-002-yamlvar2json --> step-003-TfBackend[[Ensure terraform backend is created]]
  step-002-yamlvar2json --> |Artifacts Staging| step-002-var-json-file[(xxx-tf-deploy-var.json)]
  step-002-var-json-file --> |Read| step-003-TfBackend
  step-003-TfBackend --> step-003-RG[Ensure 'tfvar.backend.rg.name' resource group exists]
  step-003-RG --> step-003-SA[Ensure 'tfvar.backend.storage.account.name' storage account exists]
  step-003-SA --> step-003-SA-Container[Ensure 'tfvar.backend.container.name' storage account container exists]
  step-003-TfBackend -->|Make artifacts available| step-004-Publish[/Publish to Build/]
```


### Azure POC Setup

| Name | Type | Id / Description |
| ------- | ---- | ------------- |
| capgemini.onmicrosoft.com | Tenant | 76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61 |
| HMRC Market Unit GenAI Initiative | Subscription | 5089a88c-3250-49d7-af25-36725379a43f |
| [rg-terraform-test](https://portal.azure.com/#@capgemini.onmicrosoft.com/resource/subscriptions/5089a88c-3250-49d7-af25-36725379a43f/resourceGroups/rg-terraform-test/overview) |
Resource Group | Proof of Concept resources |
| vm-raise-test-build-agent | Virtual Machine | Linux build agent, linked to Azure Pipelines Agent Pool |

