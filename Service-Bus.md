## Available tags
`service-bus-infrastructure` `service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus send message

`git checkout service-bus-infrastructure`

Add **WindowsAzure.ServiceBus** NuGet to **WebApp** project.
![](https://image.ibb.co/bJs2VH/install_windowsazure.png)

Populate values of these keys in application settings in Azure Portal. Note, that you need to rename existing keys to the following ones:

`<add key="serviceBusScheme" value="sb" />`

`<add key="serviceBusServiceName" value="NAME_OF_SERVICE_BUS_RESOURCE" />`

`<add key="serviceBusSharedAccessKeyName" value="RootManageSharedAccessKey" />`

`<add key="serviceBusSharedAccessKeyValue" value="" />`

Get values from Azure Portal. Click on Service Bus resource, go to "Shared access policies" and copy one of the keys.

![](https://image.ibb.co/nmEPAH/servicebus_keys.png)

Open `Models/ServiceBusModels` folder in WebApp and add following classes:

    public class BaseMessageModel
    {
    }

And

    public class GameMessageModel : BaseMessageModel
    {
        public string Group { get; set; }
        public string Team1Name { get; set; }
        public string Team2Name { get; set; }
        public int Team1Goals { get; set; }
        public int Team2Goals { get; set; }
        public IEnumerable<string> Team1Scorers { get; set; }
        public IEnumerable<string> Team2Scorers { get; set; }
        public DateTime DateOfGame { get; set; }
    }

Create `TopicService` in `Services` directory and paste the following code:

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

Register the `TopicService` in `Global.asax`.

      builder.RegisterGeneric(typeof(TopicService<>));

Open `BusinessLogic/TeamService.cs` class and add a TopicService property in TeamService.cs

    private readonly TopicService<GameMessageModel> _topicService;

initialize it in the constructor and add the code to send a message to the Service Bus. Put the code at the end of `PlayGame` method:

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

At this moment you should be able to deploy the app and add a message to the topic.

## Azure Service Bus add webjob

`git checkout service-bus-send-message`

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

## Azure Service Bus process message

`git checkout service-bus-add-webjob`

This part gives you a clear vision what are the proper steps to share services between an app and a web job. Read the step carefully and jump to the next step. Register services in the web jobs project. Add a new file `IocConfig.cs`:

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

Add a new service that will process incomming message:

    public class GamesService
    {
        private readonly TeamsRepository _teamsRepository;

        public GamesService(TeamsRepository teamsRepository)
        {
            _teamsRepository = teamsRepository;
        }

        public async Task SaveGameResult(GameMessageModel gameMessageModel)
        {
            await SaveGame(gameMessageModel);
            UpdateTeamPoints(gameMessageModel);
            UpdatePlayersGoals(gameMessageModel);
        }

        private async Task SaveGame(GameMessageModel gameMessageModel)
        {
            var game = new GameEntity(gameMessageModel.Group, Guid.NewGuid().ToString())
            {
                DateOfGame = gameMessageModel.DateOfGame,
                Team1Name = gameMessageModel.Team1Name,
                Team2Name = gameMessageModel.Team2Name,
                Team1Goals = gameMessageModel.Team1Goals,
                Team2Goals = gameMessageModel.Team2Goals,
            };

            await _teamsRepository.StoreGame(game);
        }

        private void UpdatePlayersGoals(GameMessageModel gameMessageModel)
        {
            var team1players = _teamsRepository.FetchPlayers(gameMessageModel.Team1Name.Replace(" ", "")).ToList();
            var team2players = _teamsRepository.FetchPlayers(gameMessageModel.Team2Name.Replace(" ", "")).ToList();

            foreach (var scorer in gameMessageModel.Team1Scorers)
            {
                var player = team1players.Find(x => x.FullName == scorer);
                if (player != null)
                {
                    player.Goals++;
                }
            }

            foreach (var scorer in gameMessageModel.Team2Scorers)
            {
                var player = team2players.Find(x => x.FullName == scorer);
                if (player != null)
                {
                    player.Goals++;
                }
            }

            _teamsRepository.UpdatePlayers(team1players);
            _teamsRepository.UpdatePlayers(team2players);
        }

        private void UpdateTeamPoints(GameMessageModel gameMessageModel)
        {
            var team1 = _teamsRepository.FetchTeam(gameMessageModel.Team1Name);
            var team2 = _teamsRepository.FetchTeam(gameMessageModel.Team2Name);

            team1.Games++;
            team2.Games++;

            if (gameMessageModel.Team1Goals > gameMessageModel.Team2Goals)
            {
                team1.Points += 3;
            }
            else if (gameMessageModel.Team1Goals < gameMessageModel.Team2Goals)
            {
                team2.Points += 3;
            }
            else
            {
                team1.Points++;
                team2.Points++;
            }

            _teamsRepository.UpdateTeam(team1);
            _teamsRepository.UpdateTeam(team2);
        }
    }

Update `Functions.cs`, update ProcessTopic method body with the following code:

            using (var scope = Program.Container.BeginLifetimeScope())
            {
                try
                {
                    await WriteMessage($"Processing topic message {typeof(TTopic).Name}. Body: {JsonConvert.SerializeObject(message)}", textWriter);

                    var gamesService = scope.Resolve<GamesService>();
                    await gamesService.SaveGameResult(message as GameMessageModel);
                }
                catch (Exception ex)
                {
                    textWriter.WriteLine($"Unexpected error {ex.Message} {ex.StackTrace} {ex.InnerException}");
                    throw;
                }
            }

Jump to the next section to get entirely working solution.


## Azure Service Bus full flow

`git checkout service-bus-process-message`

Publish the **WebApp**, then go to Azure Portal. Find the App Service and edit Application settings.

![](https://image.ibb.co/dT4waH/service_bus_settings.png)

Add application settings and connection strings. Save changes and restart the service.