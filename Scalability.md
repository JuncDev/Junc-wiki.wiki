> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

What _Junc_ may offer in terms of scalability? Well, there is a combination of asyncronousity, track system, multithreading with flexible thread management and service system. In the previous [[chapter|Tracks and threads]] we have learnt track and thread management system. Let's look how we may combine this with [[service system|Beginning#services]] in order to reach desired scalability.  

This combination is based on a _multiservice_ feature - allowing to register a number services with the same address simultaneously.

> Strictly speaking _multiservices_ may not be supported everywhere but depends on [[service maintainer|extensions#workshops]] (workshop). At the same time every service maintainer implemented under [[JuncDev|https://github.com/JuncDev]] supports this feature, including _Junc_ [[local services|https://github.com/JuncDev/junc.core]] and [[TCP servers|https://github.com/JuncDev/junc.net]].  

Clients see _multiservice_ as usual service and each connection request is redirected only to a one service from the set. _Junc_ somehow selects this one service from the set, generally, a one with the minimum number of currently opened connections is selected. Registering services from _multiservice_ set on different tracks leads to desired scalability.  


### Static multiservicing.

You may register some fixed number of services on separated tracks. The number of services / tracks is prescribed and doesn't depend on actual load level and available cores. It is no reason to register more services / tracks then number of available threads which is defined as factor of available cores number (see [[general Junc options|junc-application#general-junc-options]]). This is ok for conventional servers where number of available cores is known.


### Intelligent multiservicing.

This technique allows to register / unregister new services dynamically at runtime. It may be useful in cloud system where number of available cores may depend on actual system loading. Following strategy may be proposed in order to utilize intelligent multiservicing:

1. Let's take a list of registered services and tracks the services work on.  
2. Periodically examine `JuncTrack.loadLevel` of each used track. This may be done using timers or even more better each time when new connection is requested.  
3. If every track load level is high then it is time to [[register new service|Beginning#services]].  
4. Before registering new service check if _Junc_ may create new thread (see `Junc.threadable`). If no new thread can be run then there is no positive effect of new service registering.  
5. Again - periodically examine `JuncTrack.loadLevel` of each used track. This may be done when connection is closed.  6. If no tracks work at high level, then block services with low load level track. Blocked services are forbidden to connect to.  
7. Check if blocked service have no opened connections and close the service and track it works on.  

For the convenience this strategy is already implemented - see `herd.junc.api.MultiService` class. Which implements above strategy and works as service factory. So, you have to implement inner `ServiceHandler` class which is responsible for particular service business and request treatment.  


***

We have learnt architecture of the _Junc_ application, communications between application units, track / thread system and ways to make application scalable. Let's see [[next section|Extensions]] which describes posibilities the _Junc_ offers to make extensible applications.  

