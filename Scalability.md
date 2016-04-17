> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

What _Junc_ may offer in terms of scalability? Well, there is a combination of asyncronousity, track system, multithreading with flexible thread management and service system. In the previous [[chapter|Tracks and threads]] we have learnt track and thread management system. Let's look how we may combine this with [[service system|Beginning#services]] in order to reach desired scalability.  

This combination is based on a _multiservice_ feature - allowing to register a number services with the same address simultaneously.

> Strictly speaking _multiservices_ may not be supported everywhere but depends on [[service maintainer|extensions#workshops]] (workshop). At the same time every service maintainer implemented under [[JuncDev|https://github.com/JuncDev]] supports this feature, including _Junc_ [[local services|https://github.com/JuncDev/junc.core]] and [[TCP servers|https://github.com/JuncDev/junc.net]].  

Clients see _multiservice_ as usual service and each connection request is redirected only to a one service from the set. _Junc_ somehow selects this one service from the set, generally, a one with the minimum number of currently opened connections is selected. Registering services from _multiservice_ set on different tracks leads to desired scalability.  


### Static multiservicing.

You may register some fixed number of services on separated tracks. The number of services / tracks is prescribed and doesn't depend on actual load level and available cores. It is no reason to register more services / tracks then number of available threads which is defined as multiplication of number of available cores and a factor defined using [[General Junc options|junc-application#general-junc-options]]. This is ok for conventional servers where number of available cores is known.


### Dynamic multiservicing.

This is a technique which allows to register / unregister new services dynamically at runtime. It may be useful in cloud system where number of available cores may depend on actual system loading.  


1. Register new service on some track. See [[services|Beginning#services]] on details.  
2. Examine `JuncTrack.loadLevel` when new connection to service is requested.  
3. If load level is high examine `Junc.overloaded`.
4. If `Junc.overloaded` is `true` it means that all threads are executed with high load level and thread number reaches maximum allowable value. And there is nothing to do to improve the situation.  
5. If `Junc.overloaded` is `false` new track may be added fairly.  
6. Create new track using `Junc.newTrack()`. Register on the track the same service with the same address as in 1.  

This strategy is basic and there several open questions:  
* Every track with registered service has to be examined on loadl level, not only first one.  
* At some time load level become low - is it possible to stop some services and tracks?




