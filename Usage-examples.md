- [Object storage](#object-storage)
- [Map](#map)
- [SortedSet](#sortedset)
- [Set](#set)
- [List](#list)
- [Queue](#queue)
- [Deque](#deque)
- [Blocking Queue](#blocking-queue)
- [Lock](#lock)
- [AtomicLong](#atomiclong)
- [CountDownLatch](#countdownlatch)
- [Publish subscribe](#publish-subscribe)
- [Multiple commands batch (commands pipelining)](#multiple-commands-batch-commands-pipelining)

#### Object storage
```java
Redisson redisson = Redisson.create();

RBucket<AnyObject> bucket = redisson.getBucket("anyObject");
bucket.set(new AnyObject());
bucket.setAsync(new AnyObject());
AnyObject obj = bucket.get();

redisson.shutdown();
```
#### Map
```java
Redisson redisson = Redisson.create();

RMap<String, SomeObject> map = redisson.getMap("anyMap");
SomeObject prevObject = map.put("123", new SomeObject());
SomeObject currentObject = map.putIfAbsent("323", new SomeObject());
SomeObject obj = map.remove("123");

map.fastPut("321", new SomeObject());
map.fastRemove("321");

Future<SomeObject> putAsyncFuture = map.putAsync("321");
Future<Void> fastPutAsyncFuture = map.fastPutAsync("321");

map.fastPutAsync("321", new SomeObject());
map.fastRemoveAsync("321");

redisson.shutdown();
```
#### SortedSet
```java
Redisson redisson = Redisson.create();

RSortedSet<Integer> set = redisson.getSortedSet("anySet");
set.add(3);
set.add(1);
set.add(2);

set.addAsync(5);

redisson.shutdown();
```
#### Set
```java
Redisson redisson = Redisson.create();

RSet<SomeObject> set = redisson.getSet("anySet");
set.add(new SomeObject());
set.remove(new SomeObject());

set.addAsync(new SomeObject());

redisson.shutdown();
```
#### List
```java
Redisson redisson = Redisson.create();

RList<SomeObject> list = redisson.getList("anyList");
list.add(new SomeObject());
list.get(0);
list.remove(new SomeObject());

redisson.shutdown();
```
#### Queue
```java
Redisson redisson = Redisson.create();

RQueue<SomeObject> queue = redisson.getQueue("anyQueue");
queue.add(new SomeObject());
SomeObject obj = queue.peek();
SomeObject someObj = queue.poll();

redisson.shutdown();
```
#### Deque
```java
Redisson redisson = Redisson.create();

RDeque<SomeObject> queue = redisson.getDeque("anyDeque");
queue.addFirst(new SomeObject());
queue.addLast(new SomeObject());
SomeObject obj = queue.removeFirst();
SomeObject someObj = queue.removeLast();

redisson.shutdown();
```
#### Blocking Queue
```java
Redisson redisson = Redisson.create();

RBlockingQueue<SomeObject> queue = redisson.getBlockingQueue("anyQueue");
queue.offer(new SomeObject(), 12, TimeUnit.SECONDS);
SomeObject obj = queue.peek();
SomeObject someObj = queue.poll();

redisson.shutdown();
```
#### Lock
```java
Redisson redisson = Redisson.create();

RLock lock = redisson.getLock("anyLock");
lock.lock();
...
lock.unlock();

// Lock time-to-live support
// releases lock automatically after 10 seconds
// if unlock method not invoked
lock.lock(10, TimeUnit.SECONDS);
...
lock.unlock();

redisson.shutdown();
```
#### AtomicLong
```java
Redisson redisson = Redisson.create();

RAtomicLong atomicLong = redisson.getAtomicLong("anyAtomicLong");
atomicLong.set(3);
atomicLong.incrementAndGet();
atomicLong.get();

redisson.shutdown();
```
#### CountDownLatch
```java
Redisson redisson = Redisson.create();

RCountDownLatch latch = redisson.getCountDownLatch("anyCountDownLatch");
latch.trySetCount(1);
latch.await();

// in other thread or other JVM
RCountDownLatch latch = redisson.getCountDownLatch("anyCountDownLatch");
latch.countDown();

redisson.shutdown();
```
#### Publish subscribe
```java
Redisson redisson = Redisson.create();

RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
topic.addListener(new MessageListener<SomeObject>() {

    public void onMessage(SomeObject message) {
        ...
    }
});

// in other thread or other JVM
RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
long clientsReceivedMessage = topic.publish(new SomeObject());

redisson.shutdown();
```
#### Multiple commands batch (commands pipelining)
