
Everything we have learnt in [[beginning tour|Beginning]] were about `herd.junc.api` module. But this module contains just _Junc_ API and is sufficient for stations coding but not for _Junc_ running. The _Junc_ core which manages stations and all elements they operates with is contained in module `herd.junc.core`.


### Starting _Junc_ 

This module provides `startJuncCore` function to start the _Junc_.  
The function takes a one argument of `JuncOptions` type which provides general _Junc_ options and returns `Promise` resolved with `Railway` object. This object allows to deploy stations, adding log and metric writers (see [[monitoring|Monitoring]]) and stopping the _Junc_.


### General Junc options

_Junc_ start function takes argument of `JuncOptions` type, which provides _Junc_ general options.  
Let's look the options in details:  
* `monitorPeriod` is period in seconds at which monitoring is to be performed.
  Monitoring means here monitored values evaluation and writing. 
* `logPriority` is priority the logging utilizes.  
* `coreFactor` is factor applied to number of system cores (processors) to calculate maximum allowed number of threads.
  For example, if `coreFactor` is 2 and total number of system cores is 4 than _Junc_ uses not more than 8 threads.
  Actual number of used threads may be less if load level is low.
* `optimizationPeriodInCycles` is period in event loop cycles used to perform _tracks_ optimization. This means the _Junc_ optimizes or redistributes tracks over executed threads each `optimizationPeriodInCycles` event loop cycle.
* `controlPercent` is percents the control execution (or _Junc_ internal execution time) may take from full event loop execution time at middle load level. This parameter may be used to control when _Junc_ takes decision that more threads are needed. Increasing `controlPercent` leads to increasing of calculated load level and therefore more threads may be run with the same actual load.  

See [[monitoring|Monitoring]] for details about logging and monitoring.  
See also [[tracks and threads|Tracks and threads]] for details about tracks and threads management.  


### Deploying stations

Stations make _Junc_ be configurable. You deploy only that stations you really need.  
Station may be deployed by two ways:
* Calling `Railway.deployStation()` method of `Railway` object which is returned by `startJuncCore` function, see section [Starting Junc](#starting-junc) above.
* Calling `Junc.deployStation()` method of `Junc` object  which is provided to `Station.start()` of another deployed station.

***

And as a summary - run function intended to start the _Junc_ and deploy _echo station_ coded in [[beginning tour|Beginning#example]]:  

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


Now you know everything to start coding with _Junc_ but there are more _Junc_ features to learn about:  
* [[Advanced communication]].  
* [[Tracks and threads]].  
* [[Scalability]].  
* [[Extensions]].  
* [[Monitoring]].  
* [[Timers]].  
* [[Available stations|Stations]].
