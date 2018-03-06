## Available tags

`rm-template`

## Deployment

`git checkout rm-template`

Open PowerShell command line from .
Type:
`Login-AzureRmAccount`

Provide your credentials and continue.

Run template deployment:
`.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "southcentralus" -ResourceGroupName "testInfusion" -Template
File ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts`