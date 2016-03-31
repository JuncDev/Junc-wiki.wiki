
> See [[Terminology]] which describes some terms used here.

### Stations

First of all, one or more _stations_, which are _Junc_ work units, have to be implemented. `Station` interface is declared in `module herd.junc.api` and contains only one method:
```Ceylon
shared formal Promise<Object> start(JuncTrack track, Junc junc);
```
The method takes:
* `JuncTrack` argument which is internally created station track, but you can instantiate more tracks using `Junc.newTrack()` method, see [managing tracks](#managing-tracks).  
* `Junc` argument which allows to interact with _Junc_, create some general objects and get some lifecycle values.  

`Start` method has to return `promise` resolved with some `Object` (doesn't matter exact value of) if _station_
is successfully started or rejected if starting is failed.  

Well, _station_ is ready and it may:  
- [register services](#service)
- [connecting to some service](#connecting-to-service)
- [register connector](#connector)
- [register workshop](#workshop)

But before going to services and connections let's look addressing approach adopted by _Junc_.


### Address



### Service


### Connecting to service


### Managing tracks


### Connector


### Workshop


### Starting _Junc_ and deploying stations

