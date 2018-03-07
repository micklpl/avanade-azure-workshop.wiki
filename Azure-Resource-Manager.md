## Available tags

`rm-template`

## Choose Subscription

If you are subscribed to more than one subscription you can choose which one to use during deployment. Go to http://portal.azure.com, click on use profile at top right corner and click "View my bill".

![View my bill](https://ibb.co/cvnvF7)

On left menu click "Subscriptions".

![Subscriptions](https://ibb.co/jrgcTS)

Copy subscription id or name.

![Subscription name](https://ibb.co/eFDroS)

## Deployment

`git checkout rm-template`

Open Deploy-AzureResourceGroup.ps1 file and edit line 32.

![Code](https://ibb.co/eCifhn)

Open PowerShell window from:

`\avanade-azure-workshop\src\Avanade.AzureWorkshop\Avanade.AzureWorkshop.ResourceGroup`.
Type: `Login-AzureRmAccount`

Provide your credentials and continue.

Run template deployment:

`.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "southcentralus" -ResourceGroupName "AvanadeWorkshop" -TemplateFile ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts`