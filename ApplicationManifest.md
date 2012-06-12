Application Manifest
====================

I'll take a simple app manifest and describe each part of it in detail. Here's the manifest:

```python
manifest = {
    "type": "python",
    "engine": {
        "heartbeat-timeout": 60,
        "pool-limit": 20,
        "queue-limit": 5
    },
    "drivers": {
        "ultimate-aggregator": {
            "emit": "aggregate",
            "type": "recurring-timer",
            "interval": 60000
        },
        "event": {
            "emit": "event",
            "type" : "zeromq-server",
            "endpoint" : "tcp://lo:9100"
        },
        "spool": {
            "emit": "on_spool_changed",
            "type": "filesystem-monitor",
            "path": "/var/spool/my-app-data"
        }
    }
}
```

This JSON is kinda self-descriptive, I think. There are four parts:

* General stuff. Application __type__, which specifies the sandbox plugin used to execute your application code.

* Engine policy. Different timeouts, namely __heartbeat__ timeout, which controls the default interval the engine will wait for response chunks from its slaves and __suicide__ timeout, which controls the amount of time a slave will stay idle before termination (when using __native-server__ driver, these timeouts and a couple of other options can be configured __per-request__) and limits, namely __pool__ limit, which controls the maximum number of slaves and __queue__ limit, which controls the maximum number of jobs waiting in the queue for processing.

* Drivers. Drivers are, basically, event sources for the engine. They are described by emitted __event__, which is some kind of callable name specific to the application; driver __type__ which determines the _driver_ used to schedule that callable and driver-specific __arguments__.