## Available tags
`service-bus-infrastructure` `service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus Basics

`git checkout service-bus-infrastructure`

Add **WindowsAzure.ServiceBus** NuGet to **WebApp** project.
![](https://image.ibb.co/bJs2VH/install_windowsazure.png)

Add Service Bus keys to Web.config.

`<add key="serviceBusScheme" value="sb" />`

<add key="serviceBusServiceName" value="NAME_OF_SERVICE_BUS_RESOURCE" />

<add key="serviceBusSharedAccessKeyName" value="RootManageSharedAccessKey" />

<add key="serviceBusSharedAccessKeyValue" value="" />

Get values from Azure Portal. Click on Service Bus resource, go to "Shared access policies" and copy one of the keys.

![](https://image.ibb.co/nmEPAH/servicebus_keys.png)

`Open BusinessLogic/TeamService.cs` class and add the code to send a message to the Service Bus at the end of `PlayGame` method:

            var gameMessageModel = new GameMessageModel
            {
                Group = group,
                Team1Name = team1Name,
                Team2Name = team2Name,
                DateOfGame = DateTime.Now,
                Team1Goals = team1Goals,
                Team2Goals = team2Goals,
                Team1Scorers = team1Scorers,
                Team2Scorers = team2Scorers
            };

            _topicService.SendMessage(gameMessageModel);