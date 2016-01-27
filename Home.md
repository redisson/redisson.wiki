Redisson supports follow Redis configurations:

1. [Cluster](http://redis.io/topics/cluster-tutorial)
2. [Sentinel servers](http://redis.io/topics/sentinel)
3. [Master/Slave servers](http://redis.io/topics/replication)
4. [Single server](http://redis.io/topics/config)
5. [AWS ElastiCache](https://aws.amazon.com/elasticache)

[Settings](https://github.com/mrniko/redisson/wiki/Settings)  
[Configuration examples](https://github.com/mrniko/redisson/wiki/Config-examples)  
[Usage examples](https://github.com/mrniko/redisson/wiki/Usage-examples)


Table of Contents (in active development)
=================
* [Overview](#overview)
* [Configuration](#configuration)
  * [Cluster mode](#cluster-mode)
  * [Elasticache mode](#elasticache-mode)
  * [Single instance mode](#single-instance-mode)
  * [Sentinel mode](#sentinel-mode)
  * [Master slave mode](#master-slave-mode)
* [Operations execution](#operations-execution)
  * [Sync way](#sync-way)
  * [Async way](#async-way)
  * [Reactive way](#reactive-way)
* [Data serialization](#data-serialization)
* [Distributed objects](#distributed-objects)
  * [Object](#object)
  * [BitSet](#bitset)
  * [Lock](#lock)
  * [ReadWriteLock](#readwritelock)
  * [Semaphore](#semaphore)
  * [AtomicLong](#atomiclong)
  * [AtomicDouble](#atomicdouble)
  * [CountDownLatch](#countdownlatch)
  * [Topic](#topic)
    * [Pattern](#topic-pattern)
  * [Bloom filter](#bloom-filter)
* [Distributed collections](#distributed-collections)
  * [Map](#map)
    * [Eviction](#map-eviction)
  * [Set](#set)
    * [Eviction](#set-eviction)
  * [SortedSet](#sortedset)
  * [ScoredSortedSet](#scoredsortedset)
  * [LexSortedSet](#lexsortedset)
  * [List](#list)
  * [Queue](#queue)
  * [Deque](#deque)
  * [Blocking Queue](#blocking-queue)
  * [Blocking Deque](#blocking-deque)
* [Additional features](#additional-features)
  * [Execution batches of commands](#execution-batches-of-commands)
  * [Scripting](#scripting)
  * [Operations with Keys](#operations-with-keys)
  * [Operations with nodes](#operations-with-nodes)

##Overview
Redisson is bigger than java Redis client it's a framework for handling familiar java objects backed by in-memory  Redis server. Each Redis server instance can handle up to 1TB RAM.  
Based on [Netty](http://netty.io/) framework. [Redis](http://redis.io) 2.8+ and JDK 1.6+ compatible.
##Configuration
Redisson supports five connection modes with Redis server. Follow settings are common for all modes:

#####codec
Default value: `org.redisson.codec.JsonJacksonCodec`  

Redis data codec. Used during read and write Redis data. Several implementations are available:  

Codec class name| Description
--- | --- | ---
`org.redisson.codec.JsonJacksonCodec`| [Jackson JSON](https://github.com/FasterXML/jackson) codec
`org.redisson.codec.CborJacksonCodec`| [CBOR](http://cbor.io/) binary json codec  
`org.redisson.codec.MsgPackJacksonCodec`| [MsgPack](http://msgpack.org/) binary json codec  
`org.redisson.codec.KryoCodec`| [Kryo](https://github.com/EsotericSoftware/kryo) binary codec  
`org.redisson.codec.SerializationCodec`| JDK Serialization codec  
`org.redisson.codec.FstCodec`| [FST](https://github.com/RuedigerMoeller/fast-serialization) up to 10 times faster and 100% JDK Serialization compatible codec  
`org.redisson.codec.LZ4Codec`| [LZ4](https://github.com/jpountz/lz4-java) compression codec  
`org.redisson.codec.SnappyCodec`| [Snappy](https://github.com/xerial/snappy-java) compression codec  
`org.redisson.client.codec.StringCodec`| simple String codec  
`org.redisson.client.codec.LongCodec`| simple Long codec  

#####threads
Default value: `current_processors_amount * 2`

Threads amount shared between all redis node clients.

#####eventLoopGroup

Use external EventLoopGroup. EventLoopGroup processes all Netty connection tied with Redis servers by own threads. Each Redisson client creates own EventLoopGroup by default. So if there are multiple Redisson instances in same JVM it would be useful to share one EventLoopGroup among them.  

Only `io.netty.channel.epoll.EpollEventLoopGroup` or `io.netty.channel.nio.NioEventLoopGroup` allowed for usage.

#####useLinuxNativeEpoll
Default value: `false`

Activates an unix socket if servers binded to loopback interface. Also used for epoll transport activation.
<b>netty-transport-native-epoll</b> library should be included in classpath.

####Cluster mode
Minimal cluster configuration requires to contain at least three master nodes. Redis cluster configuration documentation is available [here](http://redis.io/topics/cluster-tutorial).



####Elasticache mode
####Single instance mode
####Sentinel mode
####Master slave mode
##Operations execution
####Sync way
####Async way
####Reactive way
##Data serialization
##Distributed objects
####Object
####BitSet
####Lock
####ReadWriteLock
####Semaphore
####AtomicLong
####AtomicDouble
####CountDownLatch
####Topic
#####Topic pattern
####Bloom filter
##Distributed collections
####Map
#####Map eviction
####Set
#####Set eviction
####SortedSet
####ScoredSortedSet
####LexSortedSet
####List
####Queue
####Deque
####Blocking Queue
####Blocking Deque
##Additional features
####Execution batches of commands
####Scripting
####Operations with Keys
####Operations with nodes
