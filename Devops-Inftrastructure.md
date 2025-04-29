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
  gh-repo1 --> mainYaml[/ pipeline.yml \]
  ```

We have setup a poc free (5-User) Azure Devops organisation: [cg-hmrc-genai-costops](https://dev.azure.com/cg-hmrc-genai-costops/)

The initial project set up [POC-Raise-Implementation](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation) is just a `shell` to implement Azure Pipelines (`yaml`) with scripts and code held within [Capgemini-RAISE-UK](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Capgemini-RAISE-UK_main) organisation.

The following repositories are referenced for pipeline and terraform code:

* [RAISE-DEVOPS](https://github.com/Capgemini-RAISE-UK/RAISE-DEVOPS)
  * [Pipeline: Capgemini-RAISE-UK.RAISE-DEVOPS](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation/_build?definitionId=11)  
* [RAISE-CORE-Terraform](https://github.com/Capgemini-RAISE-UK/RAISE-CORE-Terraform)

### Azure POC Setup




TODO: PAT Tokens / SSH Certificates

## Azure Devops (Pipelines)

### Create a test org

### Requirements builds

- Hosted Agent
