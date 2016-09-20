## 20.09.2016

```
[info] EventsourcedActorThroughputSpecLeveldb:
[info] An EventsourcedActor
[info]   when configured with stateSync = true
438.589676352428 events/sec
[info]   - should have some acceptable write throughput (batching layer has no effect)
[info] An EventsourcedActor
[info]   when configured with stateSync = false
8670.345395954255 events/sec
[info]   - should have some acceptable write throughput (batching layer has some effect)
[info] Several EventsourcedActors
[info]   when configured with stateSync = true
[ERROR] [09/20/2016 09:42:44.355] [test-akka.actor.default-dispatcher-7] [akka://test/user/$k] replay failed, stopping self

akka.pattern.AskTimeoutException: Ask timed out on [Actor[akka://test/user/$e#-1631700046]] after [10000 ms]. Sender[Actor[akka://test/user/$k#1008840159]] sent message of type "com.rbmhtechnology.eventuate.EventsourcingProtocol$Replay".
	at akka.pattern.PromiseActorRef$$anonfun$1.apply$mcV$sp(AskSupport.scala:604)
	at akka.actor.Scheduler$$anon$4.run(Scheduler.scala:122)
	at scala.concurrent.Future$InternalCallbackExecutor$.unbatchedExecute(Future.scala:599)
	at scala.concurrent.BatchingExecutor$class.execute(BatchingExecutor.scala:109)
	at scala.concurrent.Future$InternalCallbackExecutor$.execute(Future.scala:597)
	at akka.actor.LightArrayRevolverScheduler$TaskHolder.executeTask(LightArrayRevolverScheduler.scala:322)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.executeBucket$1(LightArrayRevolverScheduler.scala:274)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.nextTick(LightArrayRevolverScheduler.scala:278)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.run(LightArrayRevolverScheduler.scala:230)
	at java.lang.Thread.run(Thread.java:745)
[ERROR] [09/20/2016 09:42:44.357] [test-akka.actor.default-dispatcher-25] [akka://test/user/$o] replay failed, stopping self

akka.pattern.AskTimeoutException: Ask timed out on [Actor[akka://test/user/$e#-1631700046]] after [10000 ms]. Sender[Actor[akka://test/user/$o#742367396]] sent message of type "com.rbmhtechnology.eventuate.EventsourcingProtocol$Replay".
	at akka.pattern.PromiseActorRef$$anonfun$1.apply$mcV$sp(AskSupport.scala:604)
	at akka.actor.Scheduler$$anon$4.run(Scheduler.scala:122)
	at scala.concurrent.Future$InternalCallbackExecutor$.unbatchedExecute(Future.scala:599)
	at scala.concurrent.BatchingExecutor$class.execute(BatchingExecutor.scala:109)
	at scala.concurrent.Future$InternalCallbackExecutor$.execute(Future.scala:597)
	at akka.actor.LightArrayRevolverScheduler$TaskHolder.executeTask(LightArrayRevolverScheduler.scala:322)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.executeBucket$1(LightArrayRevolverScheduler.scala:274)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.nextTick(LightArrayRevolverScheduler.scala:278)
	at akka.actor.LightArrayRevolverScheduler$$anon$4.run(LightArrayRevolverScheduler.scala:230)
	at java.lang.Thread.run(Thread.java:745)

[info]   - should have some reasonable overall write throughput (batching layer has some effects) *** FAILED ***
[info]     java.lang.AssertionError: assertion failed: timeout (1 minute) during expectMsg while waiting for 10000
[info]     at scala.Predef$.assert(Predef.scala:165)
[info]     at akka.testkit.TestKitBase$class.expectMsg_internal(TestKit.scala:349)
[info]     at akka.testkit.TestKitBase$class.expectMsg(TestKit.scala:335)
[info]     at akka.testkit.TestKit.expectMsg(TestKit.scala:734)
[info]     at com.rbmhtechnology.eventuate.EventsourcedActorThroughputSpec$$anonfun$3$$anonfun$apply$mcV$sp$5$$anonfun$apply$mcV$sp$6.apply$mcV$sp(EventsourcedActorThroughputSpec.scala:145)
[info]     at com.rbmhtechnology.eventuate.EventsourcedActorThroughputSpec$$anonfun$3$$anonfun$apply$mcV$sp$5$$anonfun$apply$mcV$sp$6.apply(EventsourcedActorThroughputSpec.scala:131)
[info]     at com.rbmhtechnology.eventuate.EventsourcedActorThroughputSpec$$anonfun$3$$anonfun$apply$mcV$sp$5$$anonfun$apply$mcV$sp$6.apply(EventsourcedActorThroughputSpec.scala:131)
[info]     at org.scalatest.Transformer$$anonfun$apply$1.apply(Transformer.scala:22)
[info]     at org.scalatest.Transformer$$anonfun$apply$1.apply(Transformer.scala:22)
[info]     at org.scalatest.OutcomeOf$class.outcomeOf(OutcomeOf.scala:85)
[info]     ...
```