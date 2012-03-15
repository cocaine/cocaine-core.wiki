Driver Types
============

Timers
------

There're two simple types of timers available for now — `recurring-timer` and `drifting-timer`. The only difference is that the drifting timer will not start another job if the previous one is not yet completed, even though the time is right.

### Arguments

* `interval`, milliseconds - time between job invocations.

Filesystem Monitor
------------------

The `filesystem-monitor` will watch for changes in the specified path in the best possible way on your platform and trigger the job when such changes happen (new or deleted file, file changes, etc.)

### Arguments

* `path`, string - filesystem location to watch, without trailing slash.

Native Server and Sink
----------------------

TBD.

ZeroMQ Server and Sink
---------------------------

TBD.
