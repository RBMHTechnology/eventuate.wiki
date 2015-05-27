## Eventuate 0.2

Eventuate 0.2 is work in progress. All tickets of this release are listed [here](https://github.com/RBMHTechnology/eventuate/issues?q=milestone%3A0.2+is%3Aclosed).

### New features

...

### Breaking changes 

- Configuration key changes
  - `log.write-batch-size-max` renamed to `eventuate.log.write.batch-size-max`
  - `log.replication.transfer-batch-size-max` renamed to `eventuate.log.replication.batch-size-max`
  - `log.replication.transfer-retry-interval` renamed to `eventuate.log.replication.retry-interval`
  - `log.replication.connect-retry-interval` removed
  - `log.leveldb.*` renamed to `eventuate.log.leveldb.*`

- [Akka Remoting](http://doc.akka.io/docs/akka/2.3.9/scala/remoting.html) must now be fully configured by applications. 

        akka.actor.provider = "akka.remote.RemoteActorRefProvider"
        akka.remote.enabled-transports = ["akka.remote.netty.tcp"]

        akka.remote.netty.tcp.hostname = ...
        akka.remote.netty.tcp.port = ...

  Before, Eventuate's `reference.conf` predefined `akka.actor.provider` and `akka.remote.enabled-transports` which is no longer the case. Akka Remoting settings are only necessary if [replicated event logs](http://rbmhtechnology.github.io/eventuate/reference/event-log.html#replicated-event-log) are used.

- The recovery completion hook of `EventsourcedActor` and `EventsourcedView` has been renamed from `recovered()` to `onRecovered()`. 

## Eventuate 0.1

All tickets of this release are listed [here](https://github.com/RBMHTechnology/eventuate/issues?q=milestone%3A0.1+is%3Aclosed).