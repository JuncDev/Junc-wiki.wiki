> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].

One of the ways to extend the _Junc_ is implementing different services which we have learnt in [[beggining tour|Beginning#services]]. There are two more ways we will look here.   

### Connectors

Connector is intended to establish and maintain connections to some service outside _Junc_. The service which the connector deals with may be, for example, a file or TCP client.  

Steps to setup new connector:  
1. Declare address which the connector uses and which identifies the connector type. Note: the address has to extends `JuncAddress`.  
2. Implement `Connector` interface declared in `herd.junc.api`.  
3. Provide a way to interact with outside service in asynchronous manner.  
4. Push implemented connector to `JuncTrack.registerConnector` method.  

`Connector` interface declares just a one method `connect`, which is called internally by _Junc_ when new connection with address type supported by the given connector is requested. Connector is responsible to treat and maintain all requests from client and to redirect them to (or from) the service it represents in asynchronous way.

> Connector examples may be found in [[junc.file|https://github.com/JuncDev/junc.file]]
or [[junc.net|https://github.com/JuncDev/junc.net]].


### Workshops

Workshop is service factory and maintainer responsible for creating and maintaining services of particular type (read `JuncAddress` subtype and given send/receive data types).

Steps to setup new workshop:  
1. Declare address which the workshop services use and which identifies services type. Note: the address has to extends `JuncAddress`.  
2. Implement `Workshop` interface declared in `herd.junc.api`.  
3. Provide a way created services to work in asynchronous manner. 
4. Push implemented workshop to `JuncTrack.registerWorkshop` method.  

`Workshop` interface declares just a one method - `provideService`, which is called internally by _Junc_ when service registration is requested with parameters the workshop supports. Workshop is responsible that all created services do not block but work in ansynchronous manner.  

> Workshop example may be found in [[junc.net|https://github.com/JuncDev/junc.net]].

It may be a lack of guide and example of the connector and workshop implementation. But it is very specific for each particular case. There is only a one requirement: everything must be done in asynchronous way.  
If you are interested in implement connectors or workshops, please look source code of [[junc.file|https://github.com/JuncDev/junc.file]]
or [[junc.net|https://github.com/JuncDev/junc.net]].

***

Our learning is almost completed here. The rest subjects of [[monitoring|Monitoring]] and [[timers|Timers]] are utilities which fill _Junc_ with some completeness.
