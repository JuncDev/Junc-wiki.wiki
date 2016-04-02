> Before reading this page it is recommended to take a tour with [[terminology|Terminology]] and [[beginning|Beginning]].  

Lifecycle monitoring of _Junc_ application is available using `Monitor` interface declared in `herd.junc.api.monitor` package. The instance of the `Monitor` is available at `Junc.monitor` attribute. Application monitoring consists of two subjects: logging and instrumenting with metrics. Let's look on them in details.

### Logging.

The main reason the logging is incorporated into monitoring is to provide a unified way to log within different _Junc_ components. This doesn't limit you to use your favourite logging framework since _Junc_ just put logging messages into a common place and asks registered _log writers_ to write log message.  

Log writer is used to write log messages to the 'World'. The writer has to satisfy `LogWriter` interface declared in `herd.junc.core` module. Before logging the writer has to be registered using `Railway.addLogWriter()` method, see [[starting Junc|Junc application]] on `Railaway` interface.

Example:
```Ceylon
startJuncCore().onComplete (
    (Railway railway) {
        railway.addLogWriter (
            object satisfies LogWriter {
                shared actual void writeLogMessage (
                    String identifier,
                    Priority priority,
                    String message,
                    Throwable? throwable
                ) {
                    String str = if (exists t = throwable)
                                then " with error ``t.message```" else "";
                    print (
                        "``priority``: ``identifier`` sends '``message``'``str``"
                    );
                }
            }
        );
    }
);
```

Every `Monitor.logXXX` methods and `LogWriter.writeLogMessage` methods take _identifier_ parameter of `String` type. This parametr may be used in order to identify exact unit which sends the log message.  

Described _logging_ approach provides collecting log messages from different _Junc_ components into a one place and then write logging in independed from components way at application level.  

Logging may be done using `logXXX` methods of `Monitor` object.  
Log priority may be set at _Junc_ starting, see [[general Junc options|Junc application#general-junc-options]].


### Metrics.

This is a way to instrumenting application with some lifecycle parameters, priodically evaluate them and write to the 'World'. Metrics classes / interfaces are declared in package `herd.junc.api.monitor`.  
Metric may be accessed or created by passing unique metric name to corresponding `Monitor` method.  


##### Metric types.  

_Junc_ offers four types of metrics:  
* `Gauge` represents some, possibly mutable, value. When gauge is avaluated it just return value it contains at avaluation time.  
* `Counter` measures some number, for example, number of opened files or number of connections etc.
* `Average` measures some averaged or mean value. The averaging is performed within evaluaton period, see [next section](#metrics-evaluation-and-writing). This means the value is counted from one evaluation and up to next and then it is reseted to inital state. Such averaging is useful to see dynamic of some value with time.  
* `Meter` measures a mean rate (per second) at which a set of events occur. This may be used to measure, for example, a number of bytes send via TCP socket per second or something like that.  

> Metrics are evaluated internally by _Junc_ using given evaluation period.  

##### Metrics evaluation and writing.

Metrics are evaluated and written periodically using period specified to _Junc_ starting function (see [[general Junc options|Junc application#general-junc-options]]).

> Metrics evaluation period is specified in _seconds_.

In order to write metrics `MetricWriter` has to be added using `Railaway.addMetricWriter()` method, see [[starting Junc|Junc application]] on `Railaway` interface.  

`MetricWriter` declares only one method `MetricWriter.writeMetric()` which takes only a one argument with a set of all currently available metrics.  

##### Example:

At first, implement metric writer, here it just prints all metrics.

```Ceylon
class MetricWriterImpl() satisfies MetricWriter {
    shared actual void writeMetric(MetricSet metrics) {
        print("\nMetric at timestamp ``system.milliseconds``");
        print("GAUGES:");
        for (gauge in metrics.gauges) {
            print("``gauge.name`` = ``gauge.measure() else "<null>"``");
        }
        print("COUNTERS:");
        for (counter in metrics.counters) {
            print("``counter.name`` = ``counter.measure()``");
        }
        print("AVERAGES:");
        for (average in metrics.averages) {
            print("``average.name`` = ``formatFloat(average.measure(), 2, 2)``");
        }
        print("METERS:");
        for (meter in metrics.meters) {
            print("``meter.name`` = ``formatFloat(meter.measure(), 2, 2)``");
        }
        print("");
    }	
}
```

At second, add implemented metric writer to use it to write metrics and set monitoring period (period metrics are evaluated and written).  

```Ceylon
startJuncCore(
    JuncOptions {
        monitorPeriod = monitorPeriodSeconds;
    }
).onComplete (
    railway.addMetricWriter( MetricWriterImpl() );
);
```

And at third, get metrics and force them to put values:

```Ceylon
// create or get Gauge of String with name 'my gauge'
// and store 'gauge value' as value
Gauger<String> myGauge = junc.monitor.gauge<String>("my gauge");
myGauge.put("gauge value");

// create or get Counter with name 'my counter'
// and increment it by a one
Counter myCounter = junc.monitor.counter("my counter");
counter.increment();

// create or get Average with name 'my average'
// and add averaging sample of XXX.XXX
Average myAverage = junc.monitor.average("my average");
meAverage.sample(XXX.XXX);

// create or get Meter with name 'my meter'
// and tick it with 1 event
Meter myMeter = junc.monitor.meter("my meter");
myMeter.tick();
```


##### Junc core metrics

_Junc core_ provides following metrics to be monitored:  

* `Counter` of total number of deployed stations with name 'junc.core.stations'.   
* `Counter` of number of currently executed threads with name 'junc.core.number of threads'.  
* For each executed thread:  
  * `Average` of thread load level (value from 0.0 to 1.0) with name
    'junc.core.thread._thread ID_.load level'.  
  * `Average` of thread execution queue size per execution loop
    (number of functions in execution queue) with name
    'junc.core.thread._thread ID_.size of queue per loop'.  
* Each local service provide monitoring of:  
  * `Counter` of number of connections with name 'service address.number of sockets'.  
  * `Meter` of connection rate per second with name 'service address.connection rate'.  

***

Well, you are welcome to look through [[timers|Timers]] - the last subject of _Junc_ learning. 
