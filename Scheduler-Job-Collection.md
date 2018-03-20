## Available tags
`scheduler-` `scheduler-`

## Azure Service Bus send message

`git checkout scheduler-`

Add this code to **Topics** project, Functions.cs

        private const string NewsletterTriggerName = "Newsletter";

        public async Task ProcessNewsletter([ServiceBusTrigger(NewsletterTriggerName, SubscriptionName)] BrokeredMessage message, TextWriter textWriter)
        {
            await WriteMessage("Newsletter arrived", textWriter);
        }

Test connection by triggering a message from Portal Azure.