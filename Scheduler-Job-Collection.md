## Available tags
`scheduler-consume-message` `scheduler-`

## Azure Scheduler Job Collection consume message

`git checkout scheduler-`

Add this code to **Topics** project, Functions.cs

        private const string NewsletterTriggerName = "Newsletter";

        public async Task ProcessNewsletter([ServiceBusTrigger(NewsletterTriggerName, SubscriptionName)] BrokeredMessage message, TextWriter textWriter)
        {
            await WriteMessage("Newsletter arrived", textWriter);
        }

Test connection by triggering a message from Portal Azure.

## Azure Scheduler Job Collection send email

`git scheduler-consume-message`

Install RestSharp nuget package.

Create MailgunService in Services.

﻿using Avanade.AzureWorkshop.WebApp.Services;
using System.Threading.Tasks;

namespace Avanade.AzureWorkshop.WebApp.BusinessLogic
{
    public class NewsletterService
    {
        private readonly MailgunService _mailgunService;

        public NewsletterService(MailgunService mailgunService)
        {
            _mailgunService = mailgunService;
        }

        public async Task SendNewsletter()
        {
            await Task.FromResult<object>(_mailgunService.SendEmail());
        }
    }
}

Create NewsletterService in BusinessLogic.

﻿using Avanade.AzureWorkshop.WebApp.Services;
using System.Threading.Tasks;

namespace Avanade.AzureWorkshop.WebApp.BusinessLogic
{
    public class NewsletterService
    {
        private readonly MailgunService _mailgunService;

        public NewsletterService(MailgunService mailgunService)
        {
            _mailgunService = mailgunService;
        }

        public async Task SendNewsletter()
        {
            await Task.FromResult<object>(_mailgunService.SendEmail());
        }
    }
}

Register new services in Autofac.

Update Functions.cs

                var newsletterService = scope.Resolve<NewsletterService>();
                await newsletterService.SendNewsletter();
