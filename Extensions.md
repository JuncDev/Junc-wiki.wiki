> Before reading this page it is recommended to take a tour with [[Terminology]] and [[Beginning]].

One of the ways to extend the _Junc_ is implementing different services which we have learnt in [[beggining tour|Beginning#services]]. There are two more ways we will look here.   

### Connectors

Connector is intended to establish and maintain connections to some service outside _Junc_. The service connector deals with may be, for example, a file or TCP client.  

Steps to setup new connector:  
1. Declare address which the connector uses and which identifies the connector type. Note: the address has to extends `JuncAddress`.  
2. Implement `Connector` interface declared in `herd.junc.api`.  
3. Provide a way to interact with outside service in asynchronous manner.  
4. Push implemented connector to `JuncTrack.registerConnector` method.  

`Connector` interface has just a one method `connect`, which is called internally by _Junc_ when new connection with address type supported by the given connector is requested. Connector is responsible to treat and maintain all requests from client and to redirect them to the service it represents.

>Connector examples may be found in [[junc.file|https://github.com/JuncDev/junc.file]]
or [[junc.net|https://github.com/JuncDev/junc.net]].


### Workshops

Workshop is some kind of service factory intended to create new service of particular type (read `JuncAdress` subtype and given send/receive data types). This factory is called internally by _Junc_ when service registration is requested with parameters the workshop supports.




>Workshop example may be found in [[junc.net|https://github.com/JuncDev/junc.net]].
