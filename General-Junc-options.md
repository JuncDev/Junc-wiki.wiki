
_Junc_ start function (see [[starting Junc|Learn#starting-junc]]) takes argument of `JuncOptions` type, which provides _Junc_ general options.  
Let's look the options in details:  
* `monitorPeriod` is period in seconds at which monitoring is to be performed.
  Monitoring means here monitored values calculation and writing. 
  See [[monitoring|Monitoring]] page for details about monitoring.
* `logPriority` is priority the logging utilizes.
  See [[monitoring|Monitoring]] page for details about logging.
* `coreFactor` is factor applied to number of system cores (processors) to calculate maximum allowed number of threads.
  For example, if `coreFactor` is 2 and total number of system cores is 4 than _Junc_ uses not more than 8 threads.
  Actual number of used threads may be less if load level is low.
  See [[scalability|Scalability]] page for details about threads management.
* `optimizationPeriodInCycles` is period in event loop cycles used to perform _tracks_ optimization. This means the _Junc_ optimizes or redistributes tracks over threads each `optimizationPeriodInCycles` event loop cycle.
  See [[scalability|Scalability]] page for details about threads management.
* `controlPercent` is percents the control execution may take from full execution time at middle load level.
  This parameter may be used to control when _Junc_ takes decision that more threads are needed. Increasing `controlPercent` leads to increasing of calculated load level and therefore more threads may be run with the same actual load.
  See [[scalability|Scalability]] page for details about threads management.
