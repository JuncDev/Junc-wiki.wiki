> Before reading this page it is recommended to take a tour with [[Terminology]] and [[Beginning]].

One of the ways to extend the _Junc_ is implementing different services which we have learnt in [[beggining tour|Beginning#services]]. There are two more ways we will look here.   

### Connectors

Connector is intended to establish connections to some service and to provide a way to work with. That service may be, for example, a file or TCP client.  

Steps to setup new connector:  
1. Declare address connector will use. The address has to extends `JuncAddress`.  
2. Implement `Connector` interface declared in `herd.junc.api`.
3. Push implemented connector to `JuncTrack.registerConnector` method.

`Connector` interface has just a one method `connect`, which is called by _Junc_ when new connection with address type supported by the given connector is requested. Connector is responsible to treat all requests from client and redirect them to the service it represents.

>Some connector examples may be found in [[junc.file|https://github.com/JuncDev/junc.file]]
or [[junc.net|https://github.com/JuncDev/junc.net]].


### Workshops