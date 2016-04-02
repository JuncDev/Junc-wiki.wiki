
> See [[Terminology]] which describes some terms used here.


### _Junc_ structure
_Junc_ consists of two main modules:
* `herd.juc.api` aimed to write _Junc_ components. This module contains interfaces and data classes used in interaction between _Junc_ components. Source code is available [[here|https://github.com/JuncDev/junc.api]].
* `herd.junc.core` aimed to launch _Junc_ applications. The module contains a lot of unshared items and just a few shared ones. Where all of shared items are related to _Junc_ starting. Look on [[source code|https://github.com/JuncDev/junc.core]] also!  

Let's learn how to use these modules and write _Junc_ applications.

### Stations

First of all, one or more _stations_, which are _Junc_ work units, have to be implemented. `Station` interface is declared in `module herd.junc.api` and contains only one method:
```Ceylon
shared formal Promise<Object> start(JuncTrack track, Junc junc);
```
The method takes:
* `JuncTrack` argument which is internally created station track, but you can instantiate more tracks using `Junc.newTrack()` method, see also [[scalability|Scalability]] page.  
* `Junc` argument which allows to interact with _Junc_ itself, create some general objects and get some lifecycle values.  

`Start` method has to return `Promise` resolved with some `Object` (doesn't matter exact value of) if _station_
is successfully started or rejected if starting is failed. Note: `Promise` may be instantiated using `JuncTrack.context.deferredPromise()` method.  

> The `start` method is called internally by _Junc_ when station is [deploying](#deploying-stations).  


Well, _station_ is ready and it may:  
* [Register services](#services).
* [Connecting to services](#connecting-to-service).
* [[Register connectors|Extensions#connectors]].
* [[Register workshops|Extensions#workshops]].

But before going to services and connections let's look addressing approach adopted by _Junc_.


### Addressing

One of the _Junc_ idea is to interact with any services (local, TCP, http, file or other) using common unified aprroach.
This approach is based on emitter-publisher pattern. At the same time connecting to specific service requires some specific parameters. For example, _TCP_ requires host, port and optionally SSL/TLS data, _file_ requires path, etc...
Within _Junc_ the exact service to be connected is defined by type of address declaration and the given declaration identifies all required parameters.

> Each address declaration has to be extended from `JuncAddress` declared in `module herd.junc.api`.  

_Junc_ core defines only one address type - `ServiceAddress` and therefore only one type of service, called here _local service_. This service acts with similar aims as event bus or actors and allows _point-to-point_ connections which work within current _Junc_ launching.  

> In order to implement other service types (TCP, file, etc) [[connectors|Extensions#connectors]] and [[workshops|Extensions#workshops]] may be used.


### Services

Service may be described as unit which do some job once requested and provides response on results.
Service is identified by data types, address type and address value:  
* Data types are types service receives and sends. These types may depend on address type. Type of data send to client and send to service from client may differ.  
* Address type (declaration) identifies service type. I.e. local service, TCP, file, etc (see section [addressing](#addressing) above).  
* Address value depends on exact service. For local service it is `String` address, for file it is file path, for TCP it is host + port, etc.  

New service may be created using
```Ceylon
JuncTrack.registerService<From, To, Address>(Address address)
    given Address satisfies JuncAddress
```

This method has following type parameters:  
* `From` type of data will be send from service to client.  
* `To` type of data will be send from client to service.  
* `Address` identifies service type and type of address used to connect to service.  

> `From` and `To` types may not be any but exact service type may put some type restrictions.
  For example, _TCP_ service may restrict `From` and `To` types to `Byte[]` or something similar.
  If service is registered or connected with unapropriate types the error is returned.

`registerService` method takes only one argument - exact value of `Address` the service has to listen to.  
The method returnes `Promise` resolved with `JuncService` which represents registered service or rejected with some error if occured.

Once service is registered it may listen on:  
* Income connections using `JuncService.onConnected()` method, which is declared as follow  
```Ceylon
Registration onConnected<Receive, Send> (
    void connected(JuncSocket<Receive, Send> socket)
)
	given Receive satisfies To
	given Send satisfies From;
```  
  where `connected` is income connection handler.  
* Errors using `JuncService.onError(void error(Throwable err))`, where `error` is error handler.
* Closing using `JuncService.onClose(void close()), where `close` is close handler.

All methods `onConnected`, `onError` and `onClose` return `Registration` object, which may cancel the listener registration.

`Connected` handler takes `JuncSocket`, which implements _emitter-publisher_ pattern and may be used to exchange data with client.  

> `Connected` handler may be registered using narrowing types of service. 

Since close handler is presented the question may be raised - 'may service be closed outside'? The answer is yes, it may be. Here is list of cases when service is going to be closed and `close` handlers are called:  
* Calling `JuncService.close()` method.
* _Track_ the service is registered on is closed.
* _Station_ owns the service is undeployed.
* _Workshop_ which has created the service is closed (see [[workshops|Extensions#workshops]] for more details).
* _Junc_ is stopped.

And the last question in this section - 'is it possible to register several `connected`, `error` or `close` handlers'? - Yes, it is.  

This, basically, everything about services, next section shows how to connect to a service.


### Connecting to a service

Connection request provides the same `JuncSocket` as service connection listener. So, service and client communicate with the same approach. To connect to some service call  `JuncTrack.connect()` method, which is declared as follow:  
```Ceylon
Promise<JuncSocket<To, From>> connect<To, From, Address>(Address address)
  given Address satisfies JuncAddress;
```  

The method takes the same type parameters as `JuncTrack.registerService()` (see section [Services](#services) above).

> If service is registered using `union` types like `String|Integer` it is possible to connect to using narrow type, like just `String` in the given case.  

Connection method returns `Promise` resolved with `JuncSocket` which may be used to communicate to service.


### JuncSocket

Both service and client use `JuncSocket` to communicate to each other. The socket provides:  
* Data publishing with `publish`, error publishing with `error` and closing with `close` methods.  
* Corresponding subscriptions `onData`, `onError` and `onClose` to recipient publishing.  


### Local services

As was mentioned above _Junc_ core provides only one service type, which called _local_ and may be registered and connected using `ServiceAddress`. At the same time local services don't have any restrictions on send/receive data types.  

> Other service types may be implemented with [[connectors|Extensions#connectors]] and
  [[workshops|Extensions#workshops]].  


### Example

Now we know everything to implement the first workable _station_. This station registers local echo service and connects to.

```Ceylon

shared class EchoStation() satisfies Station {

    // address implementing echo service has to listen to
    ServiceAddress echoAddress = ServiceAddress("echo service");

    // handler - echo service connected
    void onEchoService(JuncSocket<String, String> socket) {
        // listen data emission and resend it back
        socket.onData((String data) => socket.publish(data));
    }

    // handler - echo client connection established
    void onEchoClient(JuncSocket<String, String> socket) {
        String hello = "Hello!";
        // listen data emission - it must be the same as sent 'hello'
        socket.onData (
            (String data) => print("sent '``hello``' and received '``data``'")
        );
        // send data to service
        socket.publish(hello);
    }

    // station start method
    shared actual Promise<Object> start(JuncTrack track, Junc junc) {
       // register echo service
       return track.registerService<String, String, ServiceAddress>(echoAddress)
         .compose (
             // service registration handler
             (JuncService<String, String> service) {
                // service has been registered - listen connection
                service.onConnected(onEchoService);
                // establish connection to echo service
                return track.connect<String, String, ServiceAddress>(echoAddress)
                  .onComplete(onEchoClient);
              }
         );
    }
}

```

> Of course, it is not required to connect to registered service from the same station or track. Any station / track may do this.

This is workable station but it still need to be deployed on _Junc_. See section [Deploying stations](#deploying-stations) below in order to learn how. But before going to the doplyement we will learn how to start the _Junc_.

### Starting _Junc_ 

Everything we have learnt above were about `herd.junc.api` module. But this module contains just _Junc_ API and is sufficient for stations coding. The _Junc_ core which manages stations and all elements they operates with is contained in module `herd.junc.core`. This module provides `startJuncCore` function to start the _Junc_.  
The function takes a one argument of `JuncOptions` type which provides general _Junc_ options (see [[General Junc options]] for details) and returns `Promise` resolved with `Railway` object. This object allows to deploy stations, adding log and metric writers (see [[Monitoring]]) and stopping the _Junc_.


### Deploying stations

Stations make _Junc_ be configurable. You deploy only that stations you really need.  
Station may be deployed by two ways:
* Calling `Railway.deployStation()` method of `Railway` object which is returned by `startJuncCore` function, see section [Starting Junc](#starting-junc) above.
* Calling `Junc.deployStation()` method of `Junc` object  which is provided to `Station.start()` of another deployed station.

And as a summary - run function intended to start the _Junc_ and deploy _echo station_ coded [above](#example):  

```Ceylon
shared void run() {
    // starting Junc
    startJuncCore().onComplete (
        // listen the Junc is started
        (Railway railway) {
            // deploying echo station
            railway.deployStation(EchoStation()).onComplete (
                (Object obj)
                    => print("echo station is successfully deployed"),
                (Throwable reason)
                    => print("error while deploying echo station ``reason``")
            );
        }
    );
}
```  


### Tracks

At the end of beginning tour let's say a couple words about tracks. Reading above sections you might ask yourself why service is registered on track and connections are established via track also. Hope this section gives an answer.

Tracks are like circulatory system of the _Junc_ and every function is always called on some specific track. Moreover it is guaranteed that everything registered or created on some track works on that and only that track, i.e. all subsequent functions are called on that track.
For example, if service is registered on some track all corresponding handlers of connections, sockets, listeners etc are called on that track. The same is true for client sockets.  

Such system solves racing and synchronization issues and allows to optimize a number of executed threads. Simply, if all you do works on a one track you may forget about synchronization. At the same time exchanging data with `JuncSocket` allows to interact with service worked on another track in effective asynchronous way.  

Now, I have to say - please, don't block a track! This may be common bottleneck of every asynchronous frameworks / libraries. And this is well applied to the _Junc_ also. Blocking means that some code takes a lot of time to compute and everything waits until it completes. This leads to losing 'asynchronousity'. So, repeat again - please, don't block!

"- But if I need block?" Look on `JuncTrack.executeBlocked()` method which uses separated thread pool to execute blocking code.

> Note: track is not the same as thread! Several tracks may work on the same thread and tracks may be redistributed over executed threads at any time in order to reach optimal load level.  

More details about tracks management see in [[scalability|Scalability]] page.  


***

Begginning tour is completed here but you might continue with:  
* [[Advanced communication]].  
* [[Scalability]].  
* [[Extensions]].  
* [[Monitoring]].  
* [[Timers]].  
* [[Available stations|Stations]].
