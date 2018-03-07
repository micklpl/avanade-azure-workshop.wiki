## Available tags

`rm-template`

## Choose Subscription

If you are subscribed to more than one subscription you can choose which one to use during deployment. Go to http://portal.azure.com, click on use profile at top right corner and click "View my bill".

## Deployment

`git checkout rm-template`

Open PowerShell command line from .
Type:
`Login-AzureRmAccount`

Provide your credentials and continue.

Run template deployment:
`.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "southcentralus" -ResourceGroupName "testInfusion" -Template
File ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts`