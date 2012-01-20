Application manifest
====================

I'll take a simple app manifest and describe each part of it in detail. Here's the manifest:

```python
manifest = {
    "type": "python",
    "args": "local:///path/to/application/__init__.py",
    "version": 1,
    "engine": {
        "backend": "process",
        "heartbeat-timeout": 60,
        "pool-limit": 20,
        "queue-limit": 5
    },
    "pubsub": {
        "endpoint": "tcp://lo:9200"
    },
    "tasks": {
        "aggregate": {
            "interval": 60000,
            "type": "recurring-timer"
        },
        "event": {
            "endpoint" : "tcp://lo:9100",
            "type" : "native-server"
        },
        "spool": {
            "path": "/var/spool/my-app-data",
            "type": "filesystem-monitor"
        }
    }
}
```

This JSON is kinda self-descriptive, I think. There are four parts:

* General stuff. Application __type__, which controls the plugin used to interpret the __args__ (in this example, the Python plugin will load the code from the location specified in the arguments) and the application __version__, used to distinguish different application releases in the cloud.

* Engine policy. __Backend__ type, which can be either _thread_ or _process_, different timeouts, namely __heartbeat__ timeout, which controls the default interval the engine will wait for response chunks from its slaves and __suicide__ timeout, which controls the amount of time a slave will stay idle before termination (when using __native-server__ driver, these timeouts and a couple of other options can be configured __per-request__) and limits, namely __pool__ limit, which controls the maximum number of slaves and __queue__ limit, which controls the maximum number of jobs waiting in the queue for processing.

* Publish-Subscribe. This part consists solely of one option, which is the __endpoint__ for engine publications.
 
* Tasks. Tasks are, basically, event sources for the engine. They are described by task __method__, which is some kind of callable name specific to the application plugin; task __type__ which determines the _driver_ used to schedule that callable and driver-specific __arguments__.
