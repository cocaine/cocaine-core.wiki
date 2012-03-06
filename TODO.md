Future Plans
============

* [DONE] Configurable [multi-destination logging](https://github.com/Kobolog/cocaine/issues?milestone=1), to allow the ```cocaine-core``` to be actually usable as a library.
* [DONE] Merge RPC messages and FSM events, as they are very similar and look like a waste of code and a source of entropy.
* [DONE] Drop the ```uriparser``` dependency. It's only used in plugins to parse the ```args``` string, so it should be rather simple to rewrite it without the library.
* [DONE] Do something useful with the ```cocaine-common/downloader```, make it usable or drop it altogether.
* Built-in announce sink, to enable job exchange. Sink is not really enough for this functionality, but this will at least allow the servers to build a realtime cloud maps to know what's going on in the cluster. Doesn't make much sense without multicast support, so this feature will be limited by the router configuration.
* Enhance storages with blob support and implement the persistent outbox. It might be a good idea to couple outboxes and cloud maps to allow result retrieval from any node.