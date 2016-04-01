> Before reading this page it is recommended to take a tour with [[Terminology]] and [[Beginning]].

Time management is one of the essential feature of any asynchronous platform. _Junc_ offers interesting and flexible approach for the timers.

Instead of force to use periodic timers, _Junc_ introduces `TimeRow` which may be interpreted as stream of fire times and intending to control thte timer fires.  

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

