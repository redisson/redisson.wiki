Each Redisson object with synchronous/asynchronous methods could be reached via `RedissonClient` interface. Reactive methods could be reached via `RedissonReactiveClient` interface.  
Here is an example for `RAtomicLong` object:
```java
RedissonClient client = Redisson.create(config);
RAtomicLong longObject = client.getAtomicLong('myLong');
```
Onwards you can call a corresponding synchronous method as usual.
```java
longObject.compareAndSet(3, 401);
```
####Async way
Almost every Redisson object extends an Asynchronous interface with asynchronous methods which are mirrors synchronous methods. Like this:
```java
// RAtomicLong extends RAtomicLongAsync
RAtomicLongAsync longObject = client.getAtomicLong("myLong");
Future<Boolean> future = longObject.compareAndSetAsync(1, 401);
```
Asynchronous method returns extended `Future` object with ability to add listeners to it. Thus you can get results in fully non-blocking way.
```java
future.addListener(new FutureListener<Boolean>() {
    @Override
    public void operationComplete(Future<Boolean> future) throws Exception {
         if (future.isSuccess()) {
            // get result
            Boolean result = future.getNow();
            // ...
         } else {
            // an error has occurred
            Throwable cause = future.cause();
         }
    }
});
```
####Reactive way
Redisson supports Reactive approach via new [Reactive Streams](http://reactive-streams.org) Standard implementation based on famous [Reactor](http://projectreactor.io) project. Reactive objects are available via separate api through `RedissonReactiveClient` interface:
```java
RedissonReactiveClient client = Redisson.createReactive(config);
RAtomicLongReactive longObject = client.getAtomicLong("myLong");

Publisher<Boolean> csPublisher = longObject.compareAndSet(10, 91);

Publisher<Long> getPublisher = longObject.get();
```
