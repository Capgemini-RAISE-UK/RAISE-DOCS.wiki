## Table of Contents

- [Self Hosted Devops Agent](#self-hosted-devops-agent)
  - [Table of Contents](#table-of-contents)
  - [Bootstrap VM on local machine](#bootstrap-vm-on-local-machine)
    - [Assumptions](#assumptions)
    - [Manual Azure Linux VM Agent Install](#manual-azure-linux-vm-agent-install)
      - [Create a Personal Access Token (PAT)](#create-a-personal-access-token-pat)
      - [Connect to your Azure Linux VM](#connect-to-your-azure-linux-vm)
      - [Install dependencies](#install-dependencies)
        - [Git](#git)
        - [Install PowerShell](#install-powershell)
        - [Azure CLI](#azure-cli)
      - [Download the agent and install the agent](#download-the-agent-and-install-the-agent)

## Bootstrap VM on local machine

### Assumptions

1. Azure Subscription
2. Contributor Access to Create or use a Resource Group

### Manual Azure Linux VM Agent Install

Here are the steps to install an Azure Pipelines agent on an Azure Linux VM:

#### Create a Personal Access Token (PAT)

- Go to your Azure DevOps organization.
- Navigate to User settings > Personal access tokens.
- Click New Token and create a token with the necessary scopes.

#### Connect to your Azure Linux VM

- Use SSH to connect to your VM.

```:bash
§ ssh -i ~/.ssh/vm-raise-test-build-agent_key.pem sysadmin@20.162.230.136
```

#### Install dependencies

##### Git

```:bash
sudo apt-get update
sudo apt-get install git
```

##### Install PowerShell

```:bash
###################################
# Prerequisites

# Update the list of packages
sudo apt-get update

# Install pre-requisite packages.
sudo apt-get install -y wget apt-transport-https software-properties-common

# Get the version of Ubuntu
source /etc/os-release

# Download the Microsoft repository keys
wget -q https://packages.microsoft.com/config/ubuntu/$VERSION_ID/packages-microsoft-prod.deb

# Register the Microsoft repository keys
sudo dpkg -i packages-microsoft-prod.deb

# Delete the Microsoft repository keys file
rm packages-microsoft-prod.deb

# Update the list of packages after we added packages.microsoft.com
sudo apt-get update

###################################
# Install PowerShell
sudo apt-get install -y powershell

# Start PowerShell
pwsh

```

##### Azure CLI

The easiest way to install the Azure CLI is through a script maintained by the Azure CLI team. This script runs all installation commands in one step. This script is downloaded via `curl` and piped directly to `bash` to install the CLI.

If you wish to inspect the contents of the script yourself before executing, download the script first using `curl` and inspect it in your favorite text editor.

- Install the Azure CLI: `curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`
- Verify the installation: `az version`

This will install the Azure CLI using the apt package manager, which is the recommended method for Ubuntu

#### Download the agent and install the agent

- Navigate to the directory where you want to install the agent.
- Download the agent package:

```:bash
 mkdir myagent && cd myagent
 curl -O https://vstsagentpackage.azureedge.net/agent/4.252.0/vsts-agent-linux-x64-4.252.0.tar.gz
 tar zxvf vsts-agent-linux-x64-4.252.0.tar.gz
 ```

Configure the agent:

- Run the configuration script:

```:bash
 ./config.sh
```

- Follow the prompts to configure the agent. You will need your Azure DevOps organization URL and the PAT you created earlier.

Install dependencies and run the agent (*This will set up the agent as a service on your Linux VM*):

```:bash
./bin/installdependencies.sh
./svc.sh install
./svc.sh start
```
