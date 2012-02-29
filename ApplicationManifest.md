Application Manifest
====================

I'll take a simple app manifest and describe each part of it in detail. Here's the manifest:

```python
manifest = {
    "type": "python",
    "args": {
        "source": "/path/to/application"
    },
    "engine": {
        "heartbeat-timeout": 60,
        "pool-limit": 20,
        "queue-limit": 5
    },
    "tasks": {
        "aggregate": {
            "type": "recurring-timer",
            "interval": 60000
        },
        "event": {
            "type" : "zeromq-server",
            "endpoint" : "tcp://lo:9100"
        },
        "spool": {
            "type": "filesystem-monitor",
            "path": "/var/spool/my-app-data"
        }
    }
}
```

This JSON is kinda self-descriptive, I think. There are four parts:

* General stuff. Application __type__, which controls the plugin used to interpret the __args__ (in this example, the Python plugin will load the code from the location specified in the arguments).

* Engine policy. Different timeouts, namely __heartbeat__ timeout, which controls the default interval the engine will wait for response chunks from its slaves and __suicide__ timeout, which controls the amount of time a slave will stay idle before termination (when using __native-server__ driver, these timeouts and a couple of other options can be configured __per-request__) and limits, namely __pool__ limit, which controls the maximum number of slaves and __queue__ limit, which controls the maximum number of jobs waiting in the queue for processing.

* Tasks. Tasks are, basically, event sources for the engine. They are described by task __method__, which is some kind of callable name specific to the application plugin; task __type__ which determines the _driver_ used to schedule that callable and driver-specific __arguments__.