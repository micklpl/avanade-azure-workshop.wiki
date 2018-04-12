## Available tags

`rm-template`

## Deployment

`git checkout rm-template`

If you are subscribed to more than one subscription, you can choose which one to use during deployment. Go to https://portal.azure.com, click on the profile at top right corner and click "View my bill".

![View my bill](https://image.ibb.co/iVrcTS/view_my_bill.png)

On the left menu click "Subscriptions".

![Subscriptions](https://image.ibb.co/iLpmNn/subscriptions.png)

Copy subscription id.

![Subscription name](https://image.ibb.co/hwhUa7/my_subscriptions.png)

Open **Deploy-AzureResourceGroup.ps1** file and edit line 32. Paste your subscription id into quotes.

    $subscriptionId = ""
    Select-AzureRmSubscription -SubscriptionId $subscriptionId

Open **azuredeploy.parameters.json** file and edit line 6. Set some custom value of the parameter avanadeAppEnvironment. The value should be unique among learners.

![Code](https://image.ibb.co/bResCn/code.png)

Open PowerShell window from the following directory:

`\avanade-azure-workshop\src\Avanade.AzureWorkshop\Avanade.AzureWorkshop.ResourceGroup`.

Type:

`Login-AzureRmAccount`

Provide your credentials and continue.

Run template deployment:

`.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "northeurope" -ResourceGroupName "AvanadeWorkshop" -TemplateFile ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts`