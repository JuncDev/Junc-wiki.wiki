> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

What _Junc_ may offer in terms of scalability? Well, there is a combination of asyncronousity, track system, multithreading with flexible thread management system and services system.  
But let's look everything step by step.

### Tracks

First of all let's say a couple words about tracks. Reading [[beginning tour|Beginning]] you might ask yourself why service is registered on track and connections are established via track also. Hope this section gives an answer.

Tracks are like circulatory system of the _Junc_ and every function is always called on some specific track. Moreover it is guaranteed that everything registered or created on some track works on that and only that track, i.e. all subsequent functions are called on that track.
For example, if service is registered on some track all corresponding handlers of connections, sockets, listeners etc are called on that track. The same is true for client sockets.  

Such system solves racing and synchronization issues and allows to optimize a number of executed threads. Simply, if all you do works on a one track you may forget about synchronization. At the same time exchanging data with `JuncSocket` allows to interact with service worked on another track in effective asynchronous way.  

Now, I have to say - please, don't block a track! This may be common bottleneck of every asynchronous frameworks / libraries. And this is well applied to the _Junc_ also. Blocking means that some code takes a lot of time to compute and everything waits until it completes. This leads to losing 'asynchronousity'. So, repeat again - please, don't block!

"- But if I need block?" Look on `JuncTrack.executeBlocked()` method which uses separated thread pool to execute blocking code.

> Note: track is not the same as thread! Several tracks may work on the same thread and tracks may be redistributed over executed threads at any time in order to reach optimal load level. 

### Thread management

_Junc_ utilizes flexible approach in thread management: the number of threads is vary depending on actual load level. Well, is it better than just fixed thread pool? In conventional servers with known number of cores it must have no significant effect, since sleepped thread consumes a little resources. But in modern cloud system with variable number of available core _Junc_ approach may be usefull.  

Periodically _Junc_ runs thread optimization, which redistributes tracks over executed threads in order to reach optimal load level, runs new threads if necessary and removes unused threads.

