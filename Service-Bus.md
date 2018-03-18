## Available tags
`service-bus-infrastructure` `service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus Basics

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