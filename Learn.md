
> See [[Terminology]] which describes some terms used here.

### Stations

First of all, one or more _stations_, which are _Junc_ work units, have to be implemented. `Station` interface is declared in `module herd.junc.api` and contains only one method:
```Ceylon
shared formal Promise<Object> start(JuncTrack track, Junc junc);
```
The method takes:
* `JuncTrack` argument which is internally created station track, but you can instantiate more tracks using `Junc.newTrack()` method, see [managing tracks](#managing-tracks).  
* `Junc` argument which allows to interact with _Junc_ itself, create some general objects and get some lifecycle values.  

`Start` method has to return `promise` resolved with some `Object` (doesn't matter exact value of) if _station_
is successfully started or rejected if starting is failed.  

The `start` method is called internally by _Junc_ when station is [deploying](#deploying-stations).  

Well, _station_ is ready and it may:  
- [register services](#services)
- [connecting to services](#connecting-to-service)
- [register connectors](#connectors)
- [register workshops](#workshops)

But before going to services and connections let's look addressing approach adopted by _Junc_.


### Addressing

One of the _Junc_ idea is to interact with any services (local, TCP, http, file or other) using common unified aprroach.
This approach is based on emitter-publisher pattern. At the same time connecting to specific service requires some specific parameters. For example, _TCP_ requires host, port and optionally SSL/TLS data, _file_ requires path, etc...
Within _Junc_ the exact service to be connected is defined by type of address declaration and the given declaration identifies all required parameters. Each address declaration has to be extended from `JuncAddress` declared in `module herd.junc.api`.  

_Junc_ core defines only one address type - `ServiceAddress` and therefore only one type of service, called here _local service_. This service acts with similar aims as event bus or actors and allows _point-to-many_ connections which work within current _Junc_ launching.  

In order to implement other service types (TCP, file, etc) [connectors](#connectors) and [workshops](#workshops) may be used.


### Services

Service may be described as unit which do some job once requested and provides response on results.
Service is identified by data types, address type and address value:  
* Data types are types service receives and sends. These types may depend on address type. Type of data send to client and send to service from client may differ.  
* Address type (declaration) identifies service type. I.e. local service, TCP, file, etc (see section [addressing](#addresing) above).  
* Address value depends on exact service. For local service it is `String` address, for file it is file path, for TCP it is host + port, etc.  

New service may be created using
```Ceylon
JuncTrack.registerService<From, To, Address>(Address address)
    given Address satisfies JuncAddress
```
method.

Method has following type parameters:  
* `From` type of data will be send from service to client.  
* `To` type of data will be send from client to service.  
* `Address` identifies service type and type of address used to connect to service.  

> `From` and `To` types may not be any but exact service type may requires some type restrictions.
  For example, file service may restrict `From` and `To` types to `Byte[]` of something similar.
  If service is registered or connected with unapropriate types the error is returned.

`registerService` method takes only one argument - exact value of `Address` the service has to listen to.  




### Connecting to service


### Messages


### Eventing approach 


### Managing tracks


### Connectors


### Workshops


### Starting _Junc_ 


### Deploying stations

Stations make _Junc_ be configurable. You deploy only that stations you really need.


