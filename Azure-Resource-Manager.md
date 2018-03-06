TODO

Login-AzureRmAccount

.\Deploy-AzureResourceGroup.ps1 -ResourceGroupLocation "southcentralus" -ResourceGroupName "testInfusion" -Template
File ".\azuredeploy.json" -TemplateParametersFile ".\azuredeploy.parameters.json" -UploadArtifacts