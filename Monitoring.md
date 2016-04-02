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
* `Counter`.
* `Average`.
* `Meter`.
 

##### Metrics evaluation and writing.

Metrics are evaluated and written periodically using period specified to _Junc_ starting function (see [[general Junc options|Junc application#general-junc-options]]).

In order to write metrics `MetricWriter` has to be added using `Railaway.addMetricWriter()` method, see [[starting Junc|Junc application]] on `Railaway` interface.  


##### Junc core metrics


