- [Future object with listeners](#future-object-with-listeners)
- [Reactive Streams](#reactive-streams)
- [Operations with keys](#operations-with-keys)
- [Object storage](#object-storage)
- [Bloom filter](#bloom-filter)
- [BitSet](#bitset)
- [Map](#map)
- [Map with TTL](#map-with-ttl)
- [SortedSet](#sortedset)
- [ScoredSortedSet](#scoredsortedset)
- [LexSortedSet](#lexsortedset)
- [Set](#set)
- [Set with TTL](#set-with-ttl)
- [List](#list)
- [Queue](#queue)
- [Deque](#deque)
- [Blocking Queue](#blocking-queue)
- [Blocking Deque](#blocking-deque)
- [Lock](#lock)
- [ReadWriteLock](#readwritelock)
- [Semaphore](#semaphore)
- [AtomicLong](#atomiclong)
- [CountDownLatch](#countdownlatch)
- [Publish subscribe](#publish-subscribe)
- [Publish subscribe by pattern](#publish-subscribe-by-pattern)
- [Multiple commands batch (commands pipelining)](#multiple-commands-batch-commands-pipelining)
- [Scripting](#scripting)
- [Low level Redis client](#low-level-redis-client)

#### Future object with listeners
Almost each Redisson object has an Async interface. Every async-method returns extended Future object with ability to add listeners. Thanks to this feature you can execute commands in fully non-blocking way.
```java
RMap<SomeKey, MyObject> bucket = redisson.getBucket("myMap");
Future<MyObject> future = bucket.getAsync(new SomeKey());
future.addListener(new FutureListener<MyObject>() {
    @Override
    public void operationComplete(Future<MyObject> future) throws Exception {
         if (future.isSuccess()) {
             // all is OK
         } else {
            // got error
            future.cause()
         }
    }
});

```

#### Reactive Streams
To use reactive streams you need to get `RedissonReactiveClient` instance. This interface exposes almost the same Redisson objects as `RedissonClient` do, but with Reactive interfaces.
```java
RedissonReactiveClient redisson = Redisson.createReactive();
RMapReactive map = redisson.getMap('mymap');
RSetReactive set = redisson.getSet('set');
RQueueReactive queue = redisson.getQueue('queue');
...
// and so on
```
#### Operations with keys
Each Redisson object bound to Redis key. All operations with keys are extracted to RKeys interface.
``` java
RKeys keys = redisson.getKeys();

Iterable<String> allKeys = keys.getKeys();
Iterable<String> foundedKeys = keys.getKeysByPattern('key*');
keys.delete("obj1", "obj2", "obj3");
keys.deleteByPattern("test?");
keys.randomKey();

```
#### Object storage
Implements [RBucket](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RBucket.java) and [RBucketAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RBucketAsync.java) interfaces
```java
Redisson redisson = Redisson.create();

RBucket<AnyObject> bucket = redisson.getBucket("anyObject");
bucket.set(new AnyObject());
bucket.setAsync(new AnyObject());
AnyObject obj = bucket.get();

redisson.shutdown();
```
#### Bloom filter
```java
RBloomFilter<SomeObject> bloomFilter = redisson.getBloomFilter("sample");
// initialize bloom filter with 
// expectedInsertions = 55000000
// falseProbability = 0.03
bloomFilter.tryInit(55000000L, 0.03);
bloomFilter.add(new SomeObject("field1Value", "field2Value"));
bloomFilter.add(new SomeObject("field5Value", "field8Value"));
bloomFilter.contains(new SomeObject("field1Value", "field8Value"));
```
#### BitSet
```java
RBitSet set = redisson.getBitSet("simpleBitset");
set.set(0, true);
set.set(1812, false);
set.clear(0);
set.addAsync("e");
set.xor("anotherBitset");
```
#### Map
Implements [RMap](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RMap.java), [RMapAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RMapAsync.java) and [ConcurrentMap](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ConcurrentMap.html) interfaces
```java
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
```
#### Map with TTL
```java
RMapCache<String, SomeObject> map = redisson.getMapCache("anyMap");
map.put("key1", new SomeObject(), 10, TimeUnit.MINUTES);
map.putIfAbsent("key2", new SomeObject(), 3, TimeUnit.SECONDS);

map.putAsync("key3", new SomeObject(), 60, TimeUnit.MINUTES);
map.putIfAbsentAsync("key4", new SomeObject(), 15, TimeUnit.SECONDS);
```
#### SortedSet
Set collection. Uses comparator to sort elements and keep uniqueness.
```java
RSortedSet<Integer> set = redisson.getSortedSet("anySet");
set.trySetComparator(new MyComparator()); // set object comparator
set.add(3);
set.add(1);
set.add(2);

set.removeAsync(0);
set.addAsync(5);
```
#### ScoredSortedSet
Set collection. Sorts elements by score defined during element insertion. Keeps elements uniqueness via element state comparison.

```java
RScoredSortedSet<SomeObject> set = redisson.getScoredSortedSet("simple");

set.add(0.13, new SomeObject(a, b));
set.addAsync(0.251, new SomeObject(c, d));
set.add(0.302, new SomeObject(g, d));

set.pollFirst();
set.pollLast();

int index = set.rank(new SomeObject(g, d)); // get element index
Double score = set.getScore(new SomeObject(g, d)); // get element score

```
#### LexSortedSet
Set collection for String objects only with lexicographical ordering.

```java
RLexSortedSet set = redisson.getLexSortedSet("simple");
set.add("d");
set.addAsync("e");
set.add("f");

set.lexRangeTail("d", false);
set.lexCountHead("e");
set.lexRange("d", true, "z", false);
```
#### Set
Implements [RSet](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RSet.java), [RSetAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RSetAsync.java) and [Set](http://docs.oracle.com/javase/7/docs/api/java/util/Set.html) interfaces
```java
RSet<SomeObject> set = redisson.getSet("anySet");
set.add(new SomeObject());
set.remove(new SomeObject());

set.addAsync(new SomeObject());
```
#### Set with TTL
```java
RSetCache<SomeObject> set = redisson.getSetCache("anySet");
set.add(new SomeObject(), 10, TimeUnit.SECONDS);
set.addAsync(new SomeObject(), 23, TimeUnit.SECONDS);
```
#### List
Implements [RList](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RList.java), [RListAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RListAsync.java) and [List](http://docs.oracle.com/javase/7/docs/api/java/util/List.html) interfaces
```java
Redisson redisson = Redisson.create();

RList<SomeObject> list = redisson.getList("anyList");
list.add(new SomeObject());
list.get(0);
list.remove(new SomeObject());

redisson.shutdown();
```
#### Queue
Implements [RQueue](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RQueue.java), [RQueueAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RQueueAsync.java) and [Queue](http://docs.oracle.com/javase/7/docs/api/java/util/Queue.html) interfaces
```java
Redisson redisson = Redisson.create();

RQueue<SomeObject> queue = redisson.getQueue("anyQueue");
queue.add(new SomeObject());
SomeObject obj = queue.peek();
SomeObject someObj = queue.poll();

redisson.shutdown();
```
#### Deque
Implements [RDeque](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RDeque.java), [RDequeAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RDequeAsync.java) and [Deque](http://docs.oracle.com/javase/7/docs/api/java/util/Deque.html) interfaces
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
#### Blocking Deque
```java
Redisson redisson = Redisson.create();

RBlockingDeque<Integer> deque = redisson.getBlockingDeque("anyDeque");
deque.putFirst(1);
deque.putLast(2);
Integer firstValue = queue.takeFirst();
Integer lastValue = queue.takeLast();

redisson.shutdown();
```

#### Lock
Reentrant Lock with ttl support.
```java
Redisson redisson = Redisson.create();

RLock lock = redisson.getLock("anyLock");
// Most familiar locking method
lock.lock();

// Lock time-to-live support
// releases lock automatically after 10 seconds
// if unlock method not invoked
lock.lock(10, TimeUnit.SECONDS);

// Wait for 100 seconds and automatically unlock it after 10 seconds
boolean res = lock.tryLock(100, 10, TimeUnit.SECONDS);
...
lock.unlock();
```

#### ReadWriteLock
Reentrant ReadWriteLock with ttl support. Many ReadLock owners and only one WriteLock owner are allowed.
```java
RReadWriteLock rwlock = redisson.getLock("anyRWLock");
// Most familiar locking method
rwlock.readLock().lock();
// or
rwlock.writeLock().lock();

// Lock time-to-live support
// releases lock automatically after 10 seconds
// if unlock method not invoked
rwlock.readLock().lock(10, TimeUnit.SECONDS);
// or
rwlock.writeLock().lock(10, TimeUnit.SECONDS);

// Wait for 100 seconds and automatically unlock it after 10 seconds
boolean res = rwlock.readLock().tryLock(100, 10, TimeUnit.SECONDS);
// or
boolean res = rwlock.writeLock().tryLock(100, 10, TimeUnit.SECONDS);
...
lock.unlock();
```
#### Semaphore
```java
RSemaphore semaphore = redisson.getSemaphore("semaphore");
semaphore.acquire();
semaphore.acquire(23);
semaphore.tryAcquire();
semaphore.tryAcquire(23, TimeUnit.SECONDS);
semaphore.release(10);
semaphore.release();
```
#### AtomicLong
Implements [RAtomicLong](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RAtomicLong.java) and [RAtomicLongAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RAtomicLongAsync.java) interfaces
```java
RAtomicLong atomicLong = redisson.getAtomicLong("anyAtomicLong");
atomicLong.set(3);
atomicLong.incrementAndGet();
atomicLong.get();
```
#### CountDownLatch
Implements [RCountDownLatch](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RCountDownLatch.java) interface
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
Implements [RTopic](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RTopic.java) and [RTopicAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RTopicAsync.java) interfaces
```java
Redisson redisson = Redisson.create();

RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
topic.addListener(new MessageListener<SomeObject>() {

    public void onMessage(String channel, SomeObject message) {
        ...
    }
});

// in other thread or other JVM
RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
long clientsReceivedMessage = topic.publish(new SomeObject());

redisson.shutdown();
```
#### Publish subscribe by pattern
Implements [RPatternTopic](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RPatternTopic.java) and [RPatternTopicAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RPatternTopicAsync.java) interfaces
```java
// subscribe to all topics by `topic1.*` pattern
RPatternTopicAsync<Message> topic1 = redisson.getTopicPattern("topic1.*");
int listenerId = topic1.addListener(new PatternMessageListener<Message>() {
    @Override
    public void onMessage(String pattern, String channel, Message msg) {
         Assert.fail();
    }
});
```
#### Multiple commands batch (commands pipelining)
Send multiple commands to the server without waiting for the replies at all, and finally read the replies in a single step. Implements [RBatch](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RBatch.java) interface
```java
RBatch batch = redisson.createBatch();
batch.getMap("test").fastPutAsync("1", "2");
batch.getMap("test").fastPutAsync("2", "3");
batch.getMap("test").putAsync("2", "5");
batch.getAtomicLongAsync("counter").incrementAndGetAsync();
batch.getAtomicLongAsync("counter").incrementAndGetAsync();

List<?> res = batch.execute();
```
#### Scripting
Lua scripts could be executed. More [details](http://redis.io/commands/eval).  
Implements [RScript](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RScript.java) and [RScriptAsync](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/core/RScriptAsync.java) interfaces
```java
redisson.getBucket("foo").set("bar");
String r = redisson.getScript().eval(Mode.READ_ONLY, 
   "return redis.call('get', 'foo')", RScript.ReturnType.VALUE);

// do the same using cache
RScript s = redisson.getScript();
// load script into cache to all redis master instances
String res = s.scriptLoad("return redis.call('get', 'foo')");
// res == 282297a0228f48cd3fc6a55de6316f31422f5d17

// call script by sha digest
Future<Object> r1 = redisson.getScript().evalShaAsync(Mode.READ_ONLY, 
   "282297a0228f48cd3fc6a55de6316f31422f5d17", 
   RScript.ReturnType.VALUE, Collections.emptyList());
```
#### Low level Redis client
Redisson uses high-perfomance async and lock-free Redis client. You may use it if you want to do something not yet implemented by Redisson. It support both async and sync modes. Here is [all commands](https://github.com/mrniko/redisson/blob/master/src/main/java/org/redisson/client/protocol/RedisCommands.java) for client. But you may create any other command with `RedisCommand` object.
``` java
RedisClient client = new RedisClient("localhost", 6379);
RedisConnection conn = client.connect();
//or 
Future<RedisConnection> connFuture = client.connectAsync();

conn.sync(StringCodec.INSTANCE, RedisCommands.SET, "test", 0);
conn.async(StringCodec.INSTANCE, RedisCommands.GET, "test");

conn.sync(RedisCommands.PING);

conn.close()
// or
conn.closeAsync()

client.shutdown();
// or
client.shutdownAsync();
```