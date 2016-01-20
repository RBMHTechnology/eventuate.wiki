### Closed tickets

All tickets closed in [this release](https://github.com/RBMHTechnology/eventuate/tree/v-0.5) are listed [here](https://github.com/RBMHTechnology/eventuate/issues?q=milestone%3A0.5+is%3Aclosed)

### New features

- [New event sourcing abstractions](http://rbmhtechnology.github.io/eventuate/architecture.html#event-sourcing)
    - [Event-sourced writers](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#ref-event-sourced-writers) (#141)
    - [Event-sourced processors](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#ref-event-sourced-processors) (#100)
- Event-sourced actors can persist new events during event handling (#126) 
    - This requires the [`PersistOnEvent`](http://rbmhtechnology.github.io/eventuate/latest/api/index.html#com.rbmhtechnology.eventuate.PersistOnEvent) mixin
    - It is especially useful for [event collaboration](http://rbmhtechnology.github.io/eventuate/user-guide.html#event-collaboration) use cases
- [Event log storage provider interface](http://rbmhtechnology.github.io/eventuate/latest/api/index.html#com.rbmhtechnology.eventuate.log.EventLogSPI) (#95) for [custom storage backends](http://rbmhtechnology.github.io/eventuate/reference/event-log.html#custom-storage-backends) defined and internally implemented by
    - [LevelDB storage backend](http://rbmhtechnology.github.io/eventuate/reference/event-log.html#leveldb-storage-backend)
    - [Cassandra storage backend](http://rbmhtechnology.github.io/eventuate/reference/event-log.html#cassandra-storage-backend)
- [`onEvent` automatically called after successful `persist`](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#command-handler) (#93)
- [Logical and physical deletion of events](http://rbmhtechnology.github.io/eventuate/reference/event-log.html#deleting-events) (#91)
- [Handler-specific behavior stacks](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#behavior-changes) (#90)
- Recovery completion handler as described in [state recovery](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#state-recovery) (#108)

### Enhancements

- Detailed [failure handling](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#failure-handling) section added to the [reference documentation](http://rbmhtechnology.github.io/eventuate/reference.html)
- Improve failure handling in Cassandra event log (#138 and #139)
- Stop event-sourced actors if their event log is stopped (#191)
- Batching of replication and processor writes (#136)
- Protobuf compilation during build (#72)
- Command handlers can now be defined as 
    - `def onCommand = { ... }` instead of 
    - `val onCommand: Receive = { ... }`
- Event handlers can now be defined as 
    - `def onEvent = { ... }` instead of 
    - `val onEvent: Receive = { ... }`
- Snapshot handlers can now be defined as 
    - `def onSnapshot = { ... }` instead of 
    - `val onSnapshot: Receive = { ... }`

### Bug fixes

- `CassandraEventLog` fails in [eventuate-chaos](https://github.com/RBMHTechnology/eventuate-chaos/) test scenarios (#174)
- Disaster recovery of endpoints terminates too early (#152)
- [Command stashing](http://rbmhtechnology.github.io/eventuate/reference/event-sourcing.html#command-stashing) does not work properly (#182)

### Dependency upgrades

- Akka 2.4.1

### Breaking changes 

- `onEvent` is now automatically called after successful `persist` (#93). Therefore, applications must remove explicit `onEvent` calls from their `persist` handlers i.e.

    ```scala
    persist(event) {
      case Success(evt) =>
        onEvent(evt)
        // ...
      case Failure(cause) =>
        // ...
    }
    ```

    must be changed to

    ```scala
    persist(event) {
      case Success(evt) =>
        // ...
      case Failure(cause) =>
        // ...
    }
    ```

- `ConditionalCommand` renamed to `ConditionalRequest` (#92)
- `ConditionalCommands` renamed to `ConditionalRequests` (#92)
- Event-sourced actors, views, writers and processors only accept conditional requests if they additionally extend the `ConditionalRequests` trait (#137) e.g.

    ```scala
    class ExampleActor extends EventsourcedActor with ConditionalRequests {
      // ...
    }
    ```

    An actor that does not extend `ConditionalRequests` throws a `ConditionalRequestException` if it receives a `ConditionalRequest`. In earlier versions, conditional requests have been accepted by event-sourced actors and views by default. For further details, see section [Conditional requests](http://rbmhtechnology.github.io/eventuate/user-guide.html#conditional-requests) in the user guide.

- Method `onRecovered(): Unit` of `EventsourcedView` changed to `onRecovery: Handler[Unit]` (#108)
- `BatchingEventLog` renamed to `BatchingLayer`
- `ReplicationProtocol.GetTimeTracker` renamed to `ReplicationProtocol.GetEventLogClock`
- `ReplicationProtocol.GetTimeTrackerSuccess` renamed to `ReplicationProtocol.GetEventLogClockSuccess`
- A `ReplicationEndpoint` must not be explicitly activated after recovery (`activate()` is called internally by `recover()`) (#152)
- Configuration parameter changes
    - `eventuate.log.replication.retry-interval` renamed to `eventuate.log.replication.retry-delay`
    - `eventuate.log.replication.read-timeout` renamed to `eventuate.log.replication.remote-read-timeout`
    - `eventuate.log.replication.write-timeout` replaced by `eventuate.log.write-timeout`
    - `eventuate.log.replication.batch-size-max` replaced by `eventuate.log.write-batch-size`
    - `eventuate.log.batching.batch-size-limit` replaced by `eventuate.log.write-batch-size`
    - `eventuate.log.cassandra.init-retry-backoff` renamed to `eventuate.log.cassandra.init-retry-delay`
    - `eventuate.log.cassandra.partition-size-max` renamed to `eventuate.log.cassandra.partition-size`
    - `event.log.leveldb.read-dispatcher` renamed to `event.log.dispatchers.read-dispatcher`
    - `event.log.leveldb.write-dispatcher` renamed to `event.log.dispatchers.write-dispatcher`
    - `event.log.cassandra.read-dispatcher` renamed to `event.log.dispatchers.read-dispatcher`
    - `event.log.cassandra.write-dispatcher` renamed to `event.log.dispatchers.write-dispatcher`
    - `eventuate.disaster-recovery.*` renamed to `eventuate.log.recovery.*`
- Events stored with previous versions cannot be processed with this version.

### Contributors

Many thanks to

- [Gregor Uhlenheuer](https://github.com/kongo2002) for #138 and the chaos testing infrastructure in [eventuate-chaos](https://github.com/RBMHTechnology/eventuate-chaos/)
- [Jens Rieks](https://github.com/jrieks) for #151
