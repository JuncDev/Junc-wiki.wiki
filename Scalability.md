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

_Junc_ utilizes flexible approach in thread management: the number of threads is vary depending on actual load level. 
Periodically _Junc_ runs thread optimization, which redistributes tracks over executed threads in order to reach optimal load level, runs new threads if necessary and stops unused threads.  

Well, is it better than just fixed thread pool? In conventional servers with known number of cores it must have no significant effect since sleepped thread consumes a little resources. But in modern cloud system with variable number of available cores _Junc_ approach may be usefull. 

Ok, may I control the thread management? Yes, _Junc_ offers three parameters to do this:  
* Maximum number of threads the _Junc_ may execute. The number is computed as _a given factor_ multiply by _number of available cores_. With possibly variable number of available cores.  
* Period in event loop cycles used to perform threads optimization.  
* Control percentage. This is percent the control execution (or _Junc_ internal execution time) may take from full event loop execution time at middle load level. This parameter determines computed load level and may be used to control when _Junc_ takes decision that more threads are needed. Basically, increasing `controlPercent` leads to computed load level growth and therefore more threads may be executed with the same actual load.  

All three parameters are passed to _Junc_ when starting, see [[general Junc options|Junc application#general-junc-options]].  

The first two parameters look like clear but the last parameter may be described with more details:  
> Let **Pc** is a given control percentage.  
> Let **Tf** is full event loop execution time.  
> Let **Tj** is time during this event loop the _Junc_ performs its own calculations.  
> Let **P = Pc * (Tf - Tj ) / Tj**.  
> Then:  
> * if **P** is about 1 the load level is middle.  
> * if **P** is less than 1 then load level is low.  
> * if **P** is greater than 1 then load level is high.  
>
> This is, basically, a way how _Junc_ estimates thread load level.  
> Note: the real procedure is more complicated than described. It uses avegraged data over a number of cycles, takes into acount sleepping time and other. But, basically, this is close to described one.  

Well, thread load level has been computed, what's next? Next _Junc_ periodically runs optimization cycle which:  
1. Looks if it is possible to redistribute tracks over currently executed threads in order to get optimal load level.
   Optimal means close to middle for each thread.  
2. Looks if some threads have low load level and if it is possible to move all tracks from such threads to other ones and stop low load thread.  
3. Looks is some threads have high load level and starts new thread if number of currently executed thread is less than admitted number.  

I hope everything is clear now with tracks and thread management. Let's see how we can use this in terms of scalability.

### Repeatable servicing


