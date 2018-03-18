## Available tags
`service-bus-infrastructure` `service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus send message

`git checkout service-bus-infrastructure`

Add **WindowsAzure.ServiceBus** NuGet to **WebApp** project.
![](https://image.ibb.co/bJs2VH/install_windowsazure.png)

Add Service Bus keys to Web.config.

`<add key="serviceBusScheme" value="sb" />`

`<add key="serviceBusServiceName" value="NAME_OF_SERVICE_BUS_RESOURCE" />`

`<add key="serviceBusSharedAccessKeyName" value="RootManageSharedAccessKey" />`

`<add key="serviceBusSharedAccessKeyValue" value="" />`

Get values from Azure Portal. Click on Service Bus resource, go to "Shared access policies" and copy one of the keys.

![](https://image.ibb.co/nmEPAH/servicebus_keys.png)

Open `Models/ServiceBusModels` folder in WebApp and add following classes:

    [DataContract]
    public class BaseMessageModel
    {
    }

And

    public class GameMessageModel : BaseMessageModel
    {
        [DataMember]
        public string Group { get; set; }
        public string Team1Name { get; set; }
        public string Team2Name { get; set; }
        public int Team1Goals { get; set; }
        public int Team2Goals { get; set; }
        public IEnumerable<string> Team1Scorers { get; set; }
        public IEnumerable<string> Team2Scorers { get; set; }
        public DateTime DateOfGame { get; set; }
    }

Create `TopicService` and paste the following code:

    public class TopicService<TTopic> where TTopic : BaseMessageModel
    {
        private readonly NamespaceManager _namespaceManager;
        private readonly MessagingFactory _messagingFactory;
        private TopicClient _topicClient;

        public TopicService()
        {
            var scheme = ConfigurationManager.AppSettings["serviceBusScheme"];
            var serviceName = ConfigurationManager.AppSettings["serviceBusServiceName"];
            var sharedAccessKeyName = ConfigurationManager.AppSettings["serviceBusSharedAccessKeyName"];
            var sharedAccessKeyValue = ConfigurationManager.AppSettings["serviceBusSharedAccessKeyValue"];

            var uri = ServiceBusEnvironment.CreateServiceUri(scheme, serviceName, string.Empty);
            var tokenProvider = TokenProvider.CreateSharedAccessSignatureTokenProvider(sharedAccessKeyName, sharedAccessKeyValue);

            _namespaceManager = new NamespaceManager(uri, tokenProvider);
            _messagingFactory = MessagingFactory.Create(uri, tokenProvider);
        }

        private void SendMessageToServiceBus(BrokeredMessage brokeredMessage)
        {
            try
            {
                _topicClient.Send(brokeredMessage);
            }
            catch (Exception ex)
            {
                
            }
        }

        private void CreateAssetIfNotExists(string topicName)
        {
            if (!_namespaceManager.TopicExists(topicName))
            {
                _namespaceManager.CreateTopic(topicName);
            }

            _topicClient = _messagingFactory.CreateTopicClient(topicName);
        }

        private static BrokeredMessage CreateBrokeredMessage(TTopic message, DateTime? scheduledTime = default(DateTime?))
        {
            var brokeredMessage = new BrokeredMessage(message);

            if (scheduledTime != null)
            {
                brokeredMessage.ScheduledEnqueueTimeUtc = scheduledTime.Value;
            }
            return brokeredMessage;
        }

        public void SendMessage(TTopic message, DateTime? scheduledTime = default(DateTime?)) 
        {
            CreateAssetIfNotExists(message.GetType().Name);

            var brokeredMessage = CreateBrokeredMessage(message, scheduledTime);

            SendMessageToServiceBus(brokeredMessage);

        }
    }

Open `BusinessLogic/TeamService.cs` class and add the code to send a message to the Service Bus. Put the code at the end of `PlayGame` method:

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


## Azure Service Bus add webjob

`git checkout service-bus-send-message`

Right click on **WebApp** project and add `New Azure WebJob Project`.

![](https://image.ibb.co/eD1J4c/add_webjob.png)

Make sure that newly created project is in the same .Net Framework version.

Add **Autofac** and **Microsoft.Azure.WebJobs.ServiceBus** NuGet to **WebApp** project.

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


## Azure Service Bus process message

`git checkout service-bus-add-webjob`

Register services in the web jobs project. Add a new file `IocConfig.cs`:

    public class IocConfig
    {
        private static IContainer _container;

        public IocConfig()
        {
            var builder = new ContainerBuilder();

            builder.RegisterType<GamesService>();
            builder.RegisterType<TeamsRepository>();

            _container = builder.Build();
        }

        public IContainer GetConfiguredContainer()
        {
            return _container;
        }
    }

Update `Program.cs` class, add this property:

public static IContainer Container { get; private set; }

and include this code at the beginning of `Main()` method:

            var container = new IocConfig();
            Container = container.GetConfiguredContainer();
