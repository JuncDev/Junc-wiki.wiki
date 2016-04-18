_Junc_ operates with following elements descibed in `herd.junc.api` module (see _junc.api_ repository):

##### Track and work context.
 
_Work context_ is an element which provides execution of functions of any _Junc_ elements.
I.e. any _Junc_ element executes on one and only one work context. This context provides function execution
in a given order, so any elements working on the same context can avoid synchronization problems.   
At the same time work context is not the same as `thread`. Several context can be executed on a one `thread`.
Moreover each given context is not attached to some specific `thread`
and can be moved to another one during lifecycle. At the same time it is guaranteed that only one thread executes given context at a given time.  

Context may not be instantiated separately, it is always go together with _track_ which provides registration, deploying and instantiation _Junc_ elements. Track is provided to _station_ at deploying (see below) also new track may be created using `Junc.newTrack`method.  
 
 
##### Promise and resolver.
 
`Promise` is a value which may not be available right now.  
`Resolver` is intended to resolve / reject promise.  
`Deferred` is resolver with promise.  
 
 
##### Emitter, publisher and socket.
 
`Emitter` is some kind of asynchronous stream - it periodically emits some values.  
`Publisher` is intended to publish to the given `Emitter`.  
`JuncSocket` is intended to communicate to other _Junc_ components and to the World.  
Basically, _junc socket_ is a combination of `Emitter` and `Publisher`. Sockets always work in pair.
So, first socket in pair publishes to second one and emits values published to paired socket.  

`Emitter / Publisher` pair may be create using `Junc.messanger`.  
Socket pair may be created using `Junc.socketPair`.  


##### Message.
 
`Message` is a convinient way to exchange some data, reply on and organize dialog.    


##### Service.

`JuncService` may be described as unit which do some job once requested and provides response on results. One service connected both service and client get `JunckSocket` to exchange data between.  

Services are differ by data types and address.  Several _local_ services can be registered on the same address.
In this case _Junc_ chooses specific service when connection is requested by number of actual connections. This may not be true for every service type but depends on particular [[workshop|Extensions#workshops]].


##### Address.

Address identifies specific service to connect to by:
* Actual `type` of address value which defines type of service to connect to.
  For example, net or file.
* Address identificator.
  For example, `ServiceAddress` uses `String` name.
  Some net service may use host and port identification.
 
`ServiceAddress` is used when registering or connecting to local _Junc_ service.  
 
 
##### Connector.
 
Connector is intended to establish connection with specific remote or outside service (identified by data and address types). To register new connector implement `Connector` interface and pass an instance to `JuncTrack.registerConnector()`.   
 
Local _Junc_ connector which provides connection to services using `ServiceAddress` is registered internally
at _Junc_ starting.
 
> To connect to local service is has to be registerd before using `JuncTrack.registerService()`.


##### Workshop.
 
Workshop creates and maintains specific services.  
To register new workshop implement `Workshop` interface and pass an instance to `JuncTrack.registerWorkshop()`.
 
Local _Junc_ workshop which maintains local services connected using `ServiceAddress` is registered internally at _Junc_ starting.

> Once _workshop_ is registered services this workshop provides may be registered using `JuncTrack.registerService()`.


##### Station.
 
Station is a component or _Junc_ work unit.   
Station may be created by implement `Station` interface and deploy an instance using `Junc.deployStation()`.  
 
 
##### Timer.
 
Timer is intended to run some tasks on time. To create a timer use `JuncTrack.createTimer()`.


***

Now, when terminology is clear, it is time to [[learn the Junc|Beginning]].