## Discovery service
The discovery service is the first to start up. The way this sample is implemented it is purely in-memory so shutting down the discovery service will make the system forget everything. When starting up the discovery service it will sit and listen for services to register with it. Once a service registers the discovery service will call a heartbeat url for the service to make sure it responds and is alive. All services will contain a reference to the url of the discovery service to be able to get the location of other service types.

If a service goes down it will not be available for other services to be fetched from the discovery service. For instance the handler service will ask the discovery service to get the url for the service of type queue.

Any service can also report another service to the service locator if it starts reporting errors and misbehaving.