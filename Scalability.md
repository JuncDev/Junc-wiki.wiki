> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

What _Junc_ may offer in terms of scalability? Well, there is a combination of asyncronousity, track system, multithreading with flexible thread management system and service system. In the previous [[chapter|Tracks and threads]] we have learnt track and thread management system. Let's look how we may combine this with [[service system|Beginning#services]] in order to reach desired scalability.  


### Repeatable servicing

Don't know if this term is correct. It means here simple registration a number of services with the same address. Strictly speaking this may not be possible everywhere but depends on service [[maintainer|Extensions#Workshops]] (workshop). At the same time every service maintainer implemented under [[JuncDev|https://github.com/JuncDev]] supports this feature, including _Junc_ [[local services|https://github.com/JuncDev/junc.core]] and [[TCP servers|https://github.com/JuncDev/junc.net]].  

When new connection is requested to such repeated services (registered with the same address), _Junc_ somehow selects only one of them, generally one with the minimum number of currently opened connections. So, if the services are registered on different tracks they may be executed on different threads which gives desired scalability level. Looks like rather simple. But there are a number features and possibilities, let's learn them.



