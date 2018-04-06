## Available tags

`rm-template`

## Choose Subscription

If you are subscribed to more than one subscription, you can choose which one to use during deployment. Go to https://portal.azure.com, click on the profile at top right corner and click "View my bill".

![View my bill](https://image.ibb.co/iVrcTS/view_my_bill.png)

On the left menu click "Subscriptions".

![Subscriptions](https://image.ibb.co/iLpmNn/subscriptions.png)

Copy subscription id or name.

![Subscription name](https://image.ibb.co/hwhUa7/my_subscriptions.png)

## Deployment

`git checkout rm-template`

Open Deploy-AzureResourceGroup.ps1 file and edit line 32.

![Code](https://image.ibb.co/mPpQxH/subscription_Id.png)

Open **azuredeploy.parameters.json** file and edit line 6. Set custom value of a prefix.

![Code](https://image.ibb.co/bResCn/code.png)

Open PowerShell window from:

`\avanade-azure-workshop\src\Avanade.AzureWorkshop\Avanade.AzureWorkshop.ResourceGroup`.

Type:

`Login-AzureRmAccount`

Provide your credentials and continue.

Run template deployment:

`.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "southcentralus" -ResourceGroupName "AvanadeWorkshop" -TemplateFile ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts`