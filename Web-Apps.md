## Available tags

`web-app-deployment`
`web-app-alerts`

## Deployment

`git checkout web-app-deployment`

Click **Get Publish Profile** on App Service Overview tab. This will start `yourAppName.PublishSettings` file download. ![](https://image.ibb.co/dppohn/image.png)

In Visual Studio right click on ASP.NET MVC project and select `Publish` option. Choose `Import` option and select file. Click `Publish` in the last step.

You should be able to browse your application deployed on azurewebsites.net domain.

## Alerts

`git checkout web-app-alerts`

Open `Web.config` file and observe `system.webServer` section.

Open `Alerts` tab for Web App.

![](https://image.ibb.co/jVtLv7/image.png)

Add new alert for Web App (not for App Service Plan) where Data Out is greater than 5MB for the last 5 minutes. 

Deploy your Web Application.

Try to open `Music` tab and watch the video.

Navigate back to alerts tab. Observe the results.

You should be able to see that the event has happened.

Open `Quotas` tab for a Web App and observe Free tier limits.

## Scale-out

## Working with App Settings