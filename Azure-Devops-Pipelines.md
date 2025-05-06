Where ever posable a data driven approach has been adopted, there may be some updates required to fully deploy to another 'Environment'.

```mermaid
---
title: Pipeline Summary
---

flowchart TD
  AzDO[Azure Devops: cg-hmrc-genai-costops] --> Proj-1[POC-Raise-Implementation]
  Proj-1 --> PipelinePoc[[Capgemini-RAISE-UK.RAISE-DEVOPS]]
  PipelinePoc --> gh-repo1[RAISE-DEVOPS]
  gh-repo1 --> mainYamlAzPoc1[/ azure\pipelines\Raise-Core-Terraform-CD-Stages.yml \]
  gh-repo1 --> mainYamlGhExport1[/ azure\pipelines\Raise-Core-Global-Repo-Export.yml \]
  ```

We have setup a poc free (5-User) Azure Devops organisation: [cg-hmrc-genai-costops](https://dev.azure.com/cg-hmrc-genai-costops/)

The initial project set up [POC-Raise-Implementation](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation) is just a `shell` to implement Azure Pipelines (`yaml`) with scripts and code held within [Capgemini-RAISE-UK](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Capgemini-RAISE-UK_main) organisation.

The following repositories are referenced for pipeline and terraform code:

* [RAISE-DEVOPS](https://github.com/Capgemini-RAISE-UK/RAISE-DEVOPS)
  * [Pipeline: Capgemini-RAISE-UK.RAISE-DEVOPS](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation/_build?definitionId=11)  
  * [Pipeline: Capgemini-RAISE-Global-Repo-Export](https://dev.azure.com/cg-hmrc-genai-costops/POC-Raise-Implementation/_build?definitionId=13)  
* [RAISE-CORE-Terraform](https://github.com/Capgemini-RAISE-UK/RAISE-CORE-Terraform)

