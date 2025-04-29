# Devops and Infrastructure

## Azure Terraform

### Azure Devops Pipelines

```mermaid
---
title: Build POC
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

### Azure POC Setup

| Name | Type | Id / Description |
| ------- | ---- | ------------- |
| capgemini.onmicrosoft.com | Tenant | 76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61 |
| HMRC Market Unit GenAI Initiative | Subscription | 5089a88c-3250-49d7-af25-36725379a43f |
| [rg-terraform-test](https://portal.azure.com/#@capgemini.onmicrosoft.com/resource/subscriptions/5089a88c-3250-49d7-af25-36725379a43f/resourceGroups/rg-terraform-test/overview) | Resource Group | Proof of Concept resources |

