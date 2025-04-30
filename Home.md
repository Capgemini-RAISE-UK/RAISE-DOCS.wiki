# Raise

This is where we have documented the Capgemini UK implementation of RAISE

TODO: Either link to or copy a definition of RAISE

## Target Audiences

* Users
  * Non-Technical
  * Technical
* Developers
* [Devops / Infrastructure](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Devops-Inftrastructure)

<!-- BEGIN_WIKI_DOC: ./diagrams/mermaid_overview-target-audiences.md -->
```mermaid
flowchart TD
  OVIEW[Overview] --> U-0[Users]
  U-0 --> U-NT[Non-Technical]
  U-0 --> U-T[Technical]
  OVIEW --> D-0[Developers]
  OVIEW --> D-OPS[DevOps / Infrastructure]
```
<!-- END_WIKI_DOC -->

## Overview

RAISE code and documentation are being developed globally in Github [Capgemini-RAISE](https://github.com/Capgemini-RAISE) and for the UK derivations are in [Capgemini-RAISE-UK](https://github.com/Capgemini-RAISE-UK)

```mermaid
flowchart TD
  GH-G[Capgemini-RAISE] --> GH-UK[Capgemini-RAISE-UK]
```

The organisation details where known are detailed on the respective pages.

* [Capgemini-RAISE](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Capgemini-RAISE_main)
* [Capgemini-RAISE-UK](https://github.com/Capgemini-RAISE-UK/RAISE-DOCS/wiki/Capgemini-RAISE-UK_main)

This initial wiki is aimed to give a general overview and a 'technical' introduction initially around Infrastructure deployed with Terraform into Azure via a Azure Devops Pipeline.

### Azure POC Setup

Currently we are testing within the Azure Subscription / Resource Group

| Name | Type | Id / Description |
| ------- | ---- | ------------- |
| capgemini.onmicrosoft.com | Tenant | 76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61 |
| HMRC Market Unit GenAI Initiative | Subscription | 5089a88c-3250-49d7-af25-36725379a43f |
| [rg-terraform-test](https://portal.azure.com/#@capgemini.onmicrosoft.com/resource/subscriptions/5089a88c-3250-49d7-af25-36725379a43f/resourceGroups/rg-terraform-test/overview) | Resource Group | Proof of Concept resources |
| vm-raise-test-build-agent | Virtual Machine | Linux build agent, linked to Azure Pipelines Agent Pool |

