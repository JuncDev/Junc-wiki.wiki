> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

### Tracks

Reading [[beginning tour|Beginning]] you might ask yourself why service is registered on track and connections are established via track also. Hope this section gives an answer.

Tracks are like circulatory system of the _Junc_ and every function is always called on some specific track. Moreover it is guaranteed that everything registered or created on some track works on that and only that track, i.e. all subsequent functions are called on that track.
For example, if service is registered on some track all corresponding handlers of connections, sockets, listeners etc are called on that track. The same is true for client sockets.  

Such system solves racing and synchronization issues and allows to optimize a number of executed threads. Simply, if all you do works on a one track you may forget about synchronization. At the same time exchanging data with `JuncSocket` allows to interact with service worked on another track in effective asynchronous way.  

Now, I have to say - please, don't block a track! This may be common bottleneck of every asynchronous frameworks / libraries. And this is well applied to the _Junc_ also. Blocking means that some code takes a lot of time to compute and everything waits until it completes. This leads to losing 'asynchronousity'. So, repeat again - please, don't block!

"- But if I need to block?" Look on `JuncTrack.executeBlocked()` method which uses separated thread pool to execute blocking code.

> Note: track is not the same as thread! Several tracks may work on the same thread and tracks may be redistributed over executed threads at any time in order to reach optimal load level. 

### Thread management

_Junc_ utilizes flexible approach in thread management: the number of threads is vary depending on actual load level. 
Periodically _Junc_ runs thread optimization, which redistributes tracks over executed threads in order to reach optimal load level, runs new threads if necessary and stops unused threads.  

Well, is it better than just fixed thread pool? In conventional servers with known number of cores it must have no significant effect since sleepped thread consumes a little resources. But in modern cloud system with variable number of available cores _Junc_ approach may be usefull. 

Ok, may I control the thread management? Yes, _Junc_ offers three parameters to do this:  
* Maximum number of threads the _Junc_ may execute. The number is computed as _a given factor_ multiply by _number of available cores_. With possibly variable number of available cores.  
* Period in event loop cycles used to perform threads optimization.  
* Time limit. This parameter is used to calculate track load level.  

All three parameters are passed to _Junc_ when starting, see [[general Junc options|Junc application#general-junc-options]].  

### Track and thread load level

Load level can be one of low, middle or high:  
> Let *T* is averaged over a number of loops track loop time.  
> Let *Tlim* is time limit provided with [[general Junc options|Junc application#general-junc-options]].  
> If *T* is much smaller than *Tlim* then track load level is low.  
> If *T* is greater than *Tlim* then track load level is high.  
> Otherwise track load level is middle.  

Thread load level is calculated using weighted mean load level of tracks currently worked on the thread. Where the weight is ratio of track loop time and sum of loop times of all tracks worked on the thread.  

Well, thread load level has been computed, what's next? Next _Junc_ periodically runs optimization cycle which:  
1. Looks if it is possible to redistribute tracks over currently executed threads in order to get optimal load level.
   Optimal means close to middle for each thread.  
2. Looks if some threads have low load level and if it is possible to move all tracks from such threads to other ones and stop low load threads.  
3. Looks is some threads have high load level and starts new thread if number of currently executed thread is less than admitted number.  

> optimization period may be specified with [[general Junc options|Junc application#general-junc-options]].

***

I hope everything is clear with tracks and threads management. Now that's time to learn how to employ this in terms of [[scalability|Scalability]].


