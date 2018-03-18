## Available tags
`service-bus-infrastructure` `service-bus-send-message` `service-bus-add-webjob` `service-bus-process-message`

## Azure Service Bus Basics

`git checkout service-bus-infrastructure`

Add **WindowsAzure.ServiceBus** NuGet to **WebApp** project.
![](https://image.ibb.co/bJs2VH/install_windowsazure.png)

Add Service Bus keys to Web.config.

`    <add key="serviceBusScheme" value="" />
    <add key="serviceBusServiceName" value="" />
    <add key="serviceBusSharedAccessKeyName" value="" />
    <add key="serviceBusSharedAccessKeyValue" value="" />`
