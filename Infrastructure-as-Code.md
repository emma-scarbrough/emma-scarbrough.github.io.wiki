Infrastructure as Code is a method of putting together directives for how resources should be provisioned on a Virtual Private Cloud. Can be used for automated Azure infrastructure builds, and documenting the resources that make up the infrastructure.

One of the most common implementations of this is HashiCorp's Terraform.

Terraform makes the following possible:
- Changes and configurations can be published to a repo and reviewed like any other source file
- The same Terraform configurations can be tested on a staging environment, modified if needed, and reproduced on a production environment
- The code can be re-used, removing the need for manual reproduction

Related tools:
- Azure Devops 
- Azure CLI 
- Powershell 

The rest of this wiki discusses Terraform in the context of Microsoft Azure.

----
## Setting Up Terraform Locally
Terraform is used locally, as a command line program, for PowerShell or Bash.

In PowerShell, run the following as the administrator account:
```powershell
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi; Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'; rm .\AzureCLI.msi
```

This is to start the Azure CLI, which is used for authenticating with Azure remotely:
```powershell
az login
```

After authenticating, it's important to use the correct subscription for building the infrastructure using Terraform:
```powershell
az account set --subscription "subscription-id"
```

Terraform will need a Service Principal and permissions to perform actions on the Azure subscription:
```powershell
$ az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<SUBSCRIPTION_ID>"
```

The Service Principal details returned should be set as the local Terraform variables:
```powershell
$Env:ARM_CLIENT_ID = "<APPID_VALUE>"
$Env:ARM_CLIENT_SECRET = "<PASSWORD_VALUE>"
$Env:ARM_SUBSCRIPTION_ID = "<SUBSCRIPTION_ID>"
$Env:ARM_TENANT_ID = "<TENANT_VALUE>"
```

----
## Terraform File Structure
A Terraform directory can include the following:
|-- modules/
|	|-- keyvault/
|	|	|-- main.tf
|	|	|-- output.tf
|	|	|-- variables.tf
|	|-- storage-accounts/
|-- main.tf
|-- output.tf
|-- variables.tf

Module .tf files can be used to break down a larger Terraform script into sections that each deal with the provisioning of specific resources.

Example of a .tf file:

```
# We strongly recommend using the required_providers block to set the
# Azure Provider source and version being used
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "=5.0.0"
    }
  }
}

----
## Example Terraform Configuration
# Configure the Microsoft Azure Provider
provider "azurerm" {
  features {}
}

# Create a resource group
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

# Create a virtual network within the resource group
resource "azurerm_virtual_network" "example" {
  name                = "example-network"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  address_space       = ["10.0.0.0/16"]
}
```

Variables:
```json
variable "environment" {}
variable "sshpub" {}
variable "tenantId" {}
variable "clientId" {}
variable "wildcard_certificate_pwd" {}
variable "secret_storage_allowed_ip" {}
```

----
Azure Resource Manager APIs (AzureRM)
This is referenced in the main Terraform files.

Azure DevOps API
Provides REST API for managing DevOps on Azure.

----

## Alternatives
Open source version of Terraform is OpenTofu.

----
## Further Reading
- [HashiCorp Developer - Terraform](https://developer.hashicorp.com/terraform)
- [HashiCorp Developer - Terraform on Azure](https://developer.hashicorp.com/terraform/tutorials/azure-get-started)