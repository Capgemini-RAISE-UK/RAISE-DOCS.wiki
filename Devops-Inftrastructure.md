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

Builds are setup to execute manually, against any branch within the RAISE-DEVOPS repository

#### Parameters

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| Environment ID | string | poc | A code which determines the variables and settings used |
| Run Action | string | apply | Apply will deploy or destroy will remove NB: A plan is always run |
| Implement Plan | boolean | false | If false the generated plan is not executed |

```mermaid
---
title: Pipeline Details
---
flowchart TD
  mainYaml[/ azure\pipelines\Raise-Core-Terraform-CD-Stages.yml \] <--> var-1([/common-deploy-var.yml])
  mainYaml <--> repoSelf[(RAISE-DEVOPS)]
  repoSelf <--> repoTF[(RAISE-CORE-Terraform)]
  repoTF --> jobSetup[[1 Setup Terraform]]
  jobSetup --> jobSetup-pwshInstall[Install Required PowerShell Modules]
  jobSetup-pwshInstall --> jobSetup-yamlvar2json([Convert 'xxx-tf-deploy-var.yaml' to json])
  jobSetup-yamlvar2json --> jobSetup-TfBackend[[Ensure terraform backend is created]]
  jobSetup-TfBackend --> AzureRg[(rg-terraform-test)]
  repoTF --> jobPlan[[2 Create Terraform plan]]
  jobPlan --> jobPlan_yamlvar2json([Read Environment Variables])
  jobSetup-yamlvar2json --> jobPlan_yamlvar2json
  jobPlan_yamlvar2json --> jobPlan_install_tf[Install Terraform]
  jobPlan_install_tf --> jobPlan_tf_createPlan[Terraform Create Plan]
  jobPlan_tf_createPlan --> jobPlan_planFile([Terraform Plan File for apply or destroy])
  repoTF --> jobRun_Flag{Run Apply or Destroy?}
  jobRun_Flag -->|Yes| jobRun[[3 Run Apply or Destroy]]
  jobRun --> jobRun_yamlvar2json([Read Environment Variables])
  jobSetup-yamlvar2json --> jobRun_yamlvar2json
  jobRun_Flag -->|No| jobStop((STOP))

```

### Azure POC Setup

| Name | Type | Id / Description |
| ------- | ---- | ------------- |
| capgemini.onmicrosoft.com | Tenant | 76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61 |
| HMRC Market Unit GenAI Initiative | Subscription | 5089a88c-3250-49d7-af25-36725379a43f |
| [rg-terraform-test](https://portal.azure.com/#@capgemini.onmicrosoft.com/resource/subscriptions/5089a88c-3250-49d7-af25-36725379a43f/resourceGroups/rg-terraform-test/overview) |
Resource Group | Proof of Concept resources |
| vm-raise-test-build-agent | Virtual Machine | Linux build agent, linked to Azure Pipelines Agent Pool |

