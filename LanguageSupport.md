Language Support
================

In order to run your application, your code should be compatible with the corresponding language support plugin interface. Usually, this takes no time, as these interfaces are pretty much straightforward and everything is already compatible.

Python
------

The Python plugin can run arbitrary callable objects, with or without parameters. Consequently, your code will need little to none changes in order to run under the Cocaine.

The rules are:

* Your callable can either accept no arguments, or a single argument, which will be a byte buffer.
* Your callable should return an iterable, be a generator or return nothing at all. Every value in the iterable will be sent back to the client as a separate chunk. The objects in the iterable should support the buffer interface. For example, string objects do.

Let's take a look at a simple and useless Python code:

```python
import datetime
import json

def function():
    return str(datetime.datetime.now())

def generator(args):
    yield str(int(args) * 5)
    yield str(int(args) * 10)
    yield str(int(args) * 15)

class Object(object):
    def __init__(self, args):
        self.args = args

    def __iter__(self):
        yield json.dumps({
            'length': len(self.args)
        })
```

Any of the callables above can be used as the Cocaine methods without changes.

Perl
----

TBD.

Javascript
----------

TBD.