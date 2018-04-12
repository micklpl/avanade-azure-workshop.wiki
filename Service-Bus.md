## Available tags
`service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus add webjob

`git checkout service-bus-send-message`

Populate values of these keys in application settings in Azure Portal.

`<add key="serviceBusScheme" value="sb" />`

`<add key="serviceBusServiceName" value="NAME_OF_SERVICE_BUS_RESOURCE" />`

`<add key="serviceBusSharedAccessKeyName" value="RootManageSharedAccessKey" />`

`<add key="serviceBusSharedAccessKeyValue" value="" />`

Get values from Azure Portal. Click on Service Bus resource, go to "Shared access policies" and copy one of the keys.

![](https://image.ibb.co/nmEPAH/servicebus_keys.png)


Right click on **WebApp** project and add `New Azure WebJob Project`.

![](https://image.ibb.co/eD1J4c/add_webjob.png)

Make sure that newly created project is in the same .Net Framework version.

Add **Autofac** and **Microsoft.Azure.WebJobs.ServiceBus** NuGet to **Topics** project.

![](https://image.ibb.co/hKzhVH/install_servicebus.png)

Check if other packages such as `Newtonsoft.Json` and `WindowsAzure.Storage` are at same versions across other projects.

Paste the following code to Program.cs file:

    internal class Program
    {
        private static void Main()
        { 
            var config = new JobHostConfiguration();
            config.UseServiceBus();
            var host = new JobHost(config);
            // The following code ensures that the WebJob will be running continuously
            host.RunAndBlock();
        }
    }

And the following code to Functions.cs file:

    public class Functions
    {
        private const string SubscriptionName = "webjobssubscription";

        public async Task ProcessGameMessage([ServiceBusTrigger(nameof(GameMessageModel), SubscriptionName)] GameMessageModel message, TextWriter textWriter)
        {
            await ProcessTopic(message, textWriter);
        }

        private async Task ProcessTopic<TTopic>(TTopic message, TextWriter textWriter) where TTopic : BaseMessageModel
        {
            await WriteMessage($"Processing topic message {typeof(TTopic).Name}. Body: {JsonConvert.SerializeObject(message)}", textWriter);
        }

        private static async Task WriteMessage(string message, TextWriter writer)
        {
            await writer.WriteLineAsync(message);
        }
    }

Manually create `games` table in the storage. Publish the app. At this point you should be able to consume messages. Open Web Jobs logs to check if the message has arrived.

## Azure Service Bus full flow

`git checkout service-bus-process-message`

Publish the **WebApp**, then go to Azure Portal. Find the App Service and edit Application settings.

![](https://image.ibb.co/dT4waH/service_bus_settings.png)

Add application settings and connection strings. Save changes and restart the service.