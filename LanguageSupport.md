Language Support
================

In order to run your application, your code should be compatible with the corresponding language support plugin interface. Usually, this takes no time, as these interfaces are pretty much straightforward and everything is already compatible.

Python
------

The Python plugin can run arbitrary callable objects. Consequently, your code will need little to none changes in order to run under the Cocaine.

The rules are:

* Your callable should accept one argument, which will be a file-like I/O object.
* If you want to return something, write it to the I/O object. Anything returned from your callable will be discarded.

Let's take a look at a simple and useless Python code:

```python
import datetime
import json

def function(io):
    json.dump({"now": str(datetime.datetime.now())}, io)

def generator(io):
    value = int(io.read())

    io.write(str(value * 10))
    io.write(str(value * 15))
    io.write(str(value * 42))

    return "discard it"

class Object(object):
    def __init__(self, io):
        json.dump({"length": len(io.read())}, io)
```

Any of the callables above can be used as Cocaine methods.

Perl
----

TBD.

Javascript
----------

TBD.