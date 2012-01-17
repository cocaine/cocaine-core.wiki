JSON-RPC Reference
==================

* Dynamically create engines

```python
query = {
    "version": 2,
    "action": "create"
    "apps": { ... }
}
```

* Dynamically destroy engines

```python
query = {
    "version": 2,
    "action": "delete"
    "apps": [ ... ]
}
```

* Dynamically reload engines

```python
query = {
    "version": 2,
    "action": "reload",
    "apps": [ ... ]
}
```

* Fetch the runtime information and statistics

```python
query = {
    "version": 2,
    "action": "info"
}
```

All these requests can be secured by RSA encryption, just bump the __protocol__ version to 3 (this can be forced in the command line parameters), specify the __username__ field, and send the RSA digital signature after the request. The signatures will be verified against the corresponding user public keys in the server storage.