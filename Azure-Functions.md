Azure functions poc


# Document to create a python azure function
https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python

az login

## create a resource group if needed.
az group create --name AzureFunctionsQuickstart-rg --location <REGION>

## Storage account also if needed.
az storage account create --name <STORAGE_NAME> --location <REGION> --resource-group AzureFunctionsQuickstart-rg --sku Standard_LRS

## create a function app
az functionapp create --resource-group AzureFunctionsQuickstart-rg --consumption-plan-location westeurope --runtime python --runtime-version <PYTHON_VERSION> --functions-version 4 --name <APP_NAME> --os-type linux --storage-account <STORAGE_NAME>

az functionapp create --resource-group form-proxy --consumption-plan-location southindia --runtime python --runtime-version 3.9 --functions-version 4 --name full_flow_form_processing --os-type linux --storage-account formproxystorage

## to publish the function to azure
func azure functionapp publish FRFlow --publish-local-settings

## to download the settings from azure to local
func azure functionapp fetch-app-settings FRFlow

## to publish the settings only from the local to azure function
func azure functionapp publish <function-name> --publish-settings-only
func azure functionapp publish FRFlow --publish-settings-only

## to encrypt/decrypt local settings file
func settings encrypt
func settings decrypt


