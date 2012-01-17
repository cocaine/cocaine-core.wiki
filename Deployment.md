Deployment
==========

Building and Installing
=======================

TBD.

Writing and Configuring an application
======================================

TBD.

Adding an application
=====================

In order for this application to come alive, you can either put the JSON manifest to the storage location specified in the command line (by default, it is __/var/lib/cocaine/instance/apps__), or dynamically push it into the server with the following easy steps:

* Connect to the server managment socket (__tcp://*:5000__ by default)

```python
import zmq

context = zmq.Context()
socket = context.socket(zmq.REQ)
```

* Build the JSON-RPC query

```python
query = {
    "version": 2,
    "action": "create",
    "apps": {
        "my-app": <manifest>
    }
}
```

* Send it out and receive the response

```python
socket.send_json(query)
print socket.recv_json()
```

* As a result, if the query is well-formed, all the specified apps __will be saved into the storage__ (which can be shared among multiple servers) to recover them on the next start. The engines for your apps will be started and you'll get the initial runtime information and statistics in the response.