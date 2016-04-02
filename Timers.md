> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].

Time management is one of the essential feature of any asynchronous platform. _Junc_ offers interesting and flexible approach for the timers.

Instead of force to use periodic timers, _Junc_ introduces `TimeRow` which may be interpreted as stream of fire times and intended to control the timer fires. Basically, `TimeRow` has to return next fire time in milliseconds of epoch each time when asked.   

Steps to create and use timers:  
* Implement `TimeRow` interface available in module `herd.junc.api`.
  Of course, simple periodic time row is already implemented in `PeriodicTimeRow`.  
* Create a timer with `Timer JuncTrack.createTimer(TimeRow timeRow);`.
* Subscribe timer events using `Timer.onData(TimeEvent event)`.
* Start the timer!

Example:

```Ceylon
// create timer
value timer = track.createTimer (
    // time row which controls the timer fires
    PeriodicTimeRow( delayInMilliseconds, totalNumberOfFires )
);
// listen timer events
timer.onData (
    (TimeEvent event) {
        ...
    }
);
timer.onClose (
    // timer completed listener
    () => ...
);
// start the timer
timer.start();
```  

> Timer may be paused and resumed using `Timer.pause()` and `Timer.resume()` methods correspondently.  

Time row approach is rather flexible and allows to implement a lot of time strategies. For example, cron style timer or other may be introduced.

***

Well, what's next? You might play with _Junc_ or look through [[learning|Learn]] content. Also [[available stations|Stations]] page provides a list of _Junc_ components ready for usage.
