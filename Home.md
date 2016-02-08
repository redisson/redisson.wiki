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
  * [Programmatically configuration](#programmatically-configuration)
  * [Declaratively configuration](#declaratively-configuration)
  * [Common settings](#common-settings)
  * [Cluster mode](#cluster-mode)
    * [Settings](#cluster-settings)
    * [JSON and YAML config format](#cluster-json-and-yaml-config-format)
  * [Elasticache mode](#elasticache-mode)
    * [Settings](#elasticache-settings)
    * [JSON and YAML config format](#elasticache-json-and-yaml-config-format)
  * [Single instance mode](#single-instance-mode)
    * [Settings](#single-instance-settings)
    * [JSON and YAML config format](#single-instance-json-and-yaml-config-format)
  * [Sentinel mode](#sentinel-mode)
    * [Settings](#sentinel-settings)
    * [JSON and YAML config format](#sentinel-json-and-yaml-config-format)
  * [Master slave mode](#master-slave-mode)
    * [Settings](#master-slave-settings)
    * [JSON and YAML config format](#master-slave-json-and-yaml-config-format)
* [Operations execution](#operations-execution)
  * [Async way](#async-way)
  * [Reactive way](#reactive-way)
* [Data serialization](#data-serialization)
* [Distributed objects](#distributed-objects)
  * [Object](#object)
  * [BitSet](#bitset)
  * [Lock](#lock)
  * [MultiLock](#multilock)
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
  * [Spring cache integration](#spring-cache-integration)
  * [Execution batches of commands](#execution-batches-of-commands)
  * [Scripting](#scripting)
  * [Operations with Keys](#operations-with-keys)
  * [Operations with nodes](#operations-with-nodes)

##Overview
Redisson is bigger than java Redis client it's a framework for handling familiar java objects backed by in-memory  Redis server. The aim of Redisson is to provide more convenient and easiest way to work with Redis.  

Each Redis server instance can handle up to 1TB RAM.  

Based on [Netty](http://netty.io/) framework. [Redis](http://redis.io) 2.8+ and JDK 1.6+ compatible.
##Configuration
##Programmatically configuration
Programmatic configuration performed by `Config` object instance. For example:  
```java
Config config = new Config();
config.setUseLinuxNativeEpoll(true);
config.useClusterServers()
      .addNodeAddress("127.0.0.1:7181");
```
##Declaratively configuration

Redisson configuration could be loaded from JSON or YAML format.  
In order to read configuration from JSON use `Config.fromJSON` method by pointing config source:  
```java
Config config = Config.fromJSON(new File("config-file.json"));  
RedissonClient redisson = Redisson.create(config);
```
In order to write configuration to JSON use `Config.toJSON` method:
```java
Config config = new Config();
// ... many settings are set here
String jsonFormat = config.toJSON();
```
In order to read configuration from YAML use `config.fromYAML` method by pointing config source:  
```java
Config config = Config.fromJSON(new File("config-file.yaml"));  
RedissonClient redisson = Redisson.create(config);
```
In order to write configuration to YAML use `config.toYAML` method:
```java
Config config = new Config();
// ... many settings are set here
String jsonFormat = config.toYAML();
```
##Common settings

Follow settings are belong to `org.redisson.Config` object and common for all modes:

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
####Cluster settings
Documentation covers Redis server cluster configuration is [here](http://redis.io/topics/cluster-tutorial). Minimal cluster configuration requires to contain at least three master nodes. Cluster connection mode activated by follow line:  
`ClusterServersConfig clusterConfig = config.useClusterServers();`  

`ClusterServersConfig` object has follow settings:

#####addNodeAddress
Add Redis cluster node address in `host:port` format. Multiple nodes at once could be added.

#####scanInterval
Default value: `1000`

Redis cluster scan interval in milliseconds.

#####readFromSlaves
Default value: `true`

Whether to use cluster slave nodes for read-operations. `true` if so.

#####loadBalancer
Default value: `org.redisson.connection.balancer.RoundRobinLoadBalancer`

Сonnection load balancer for multiple Redis slave servers.
#####slaveSubscriptionConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle subscription (pub/sub) connection amount for <b>each</b> slave node
#####slaveSubscriptionConnectionPoolSize
Default value: `25`

Redis 'slave' node maximum subscription (pub/sub) connection pool size for <b>each</b> slave node
#####slaveConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle connection amount for <b>each</b> slave node
#####slaveConnectionPoolSize
Default value: `100`

Redis 'slave' node maximum connection pool size for <b>each</b> slave node
#####masterConnectionMinimumIdleSize
Default value: `5`

Redis 'master' node minimum idle connection amount for <b>each</b> slave node
#####masterConnectionPoolSize
Default value: `100`

Redis 'master' node maximum connection pool size
#####idleConnectionTimeout
Default value: `10000`

If pooled connection not used for a <code>timeout</code> time and current connections amount bigger than minimum idle connections pool size, then it will closed and removed from pool. Value in milliseconds.
#####connectTimeout
Default value: `1000`

Timeout during connecting to any Redis server.
#####timeout
Default value: `1000`

Redis server response timeout. Starts to countdown when Redis command was succesfully sent. Value in milliseconds.
#####retryAttempts
Default value: `3`

Error will be thrown if Redis command can't be sended to Redis server after __retryAttempts__. But if it sent succesfully then __timeout__ will be started.

#####retryInterval
Default value: `1000`

Time interval after which another one attempt to send Redis command will be executed. Value in milliseconds.
#####reconnectionTimeout
Default value: `3000`

Redis server reconnection attempt timeout. On every such timeout event Redisson tries to connect to disconnected Redis server. Value in milliseconds.

#####failedAttempts
Default value: `3`

Redis server will be excluded from the internal list of available slave nodes when sequential unsuccessful execution attempts of any Redis command reaches __failedAttempts__.
#####database
Default value: `0`

Database index used for Redis connection
#####password
Default value: `null`

Password for Redis server authentication.
#####subscriptionsPerConnection
Default value: `5`

Subscriptions per Redis connection limit
#####clientName
Default value: `null`

Name of client connection

####Cluster JSON and YAML config format
Below is cluster configuration example in JSON format. All property names matches with `ClusterServersConfig` and `Config` object property names.
```json
{
   "clusterServersConfig":{
      "idleConnectionTimeout":10000,
      "pingTimeout":1000,
      "connectTimeout":1000,
      "timeout":1000,
      "retryAttempts":3,
      "retryInterval":1000,
      "reconnectionTimeout":3000,
      "failedAttempts":3,
      "password":null,
      "subscriptionsPerConnection":5,
      "clientName":null,
      "loadBalancer":{
         "class":"org.redisson.connection.balancer.RoundRobinLoadBalancer"
      },
      "slaveSubscriptionConnectionMinimumIdleSize":1,
      "slaveSubscriptionConnectionPoolSize":25,
      "slaveConnectionMinimumIdleSize":5,
      "slaveConnectionPoolSize":100,
      "masterConnectionMinimumIdleSize":5,
      "masterConnectionPoolSize":100,
      "readMode":"SLAVE",
      "nodeAddresses":[
         "//127.0.0.1:7004",
         "//127.0.0.1:7001",
         "//127.0.0.1:7000"
      ],
      "scanInterval":1000
   },
   "threads":0,
   "codec":null,
   "useLinuxNativeEpoll":false,
   "eventLoopGroup":null
}
```

Below is cluster configuration example in YAML format. All property names matches with `ClusterServersConfig` and `Config` object property names.
```yaml
---
clusterServersConfig:
  idleConnectionTimeout: 10000
  pingTimeout: 1000
  connectTimeout: 1000
  timeout: 1000
  retryAttempts: 3
  retryInterval: 1000
  reconnectionTimeout: 3000
  failedAttempts: 3
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  loadBalancer: !<org.redisson.connection.balancer.RoundRobinLoadBalancer> {}
  slaveSubscriptionConnectionMinimumIdleSize: 1
  slaveSubscriptionConnectionPoolSize: 25
  slaveConnectionMinimumIdleSize: 5
  slaveConnectionPoolSize: 100
  masterConnectionMinimumIdleSize: 5
  masterConnectionPoolSize: 100
  readMode: "SLAVE"
  nodeAddresses:
  - "//127.0.0.1:7004"
  - "//127.0.0.1:7001"
  - "//127.0.0.1:7000"
  scanInterval: 1000
threads: 0
codec: null
useLinuxNativeEpoll: false
eventLoopGroup: null
```

####Elasticache mode
####Elasticache settings
Documentation covers AWS Elasticache Redis server configuration is [here](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/GettingStarted.html). Elasticache connection mode activated by follow line: `ElasticacheServersConfig clusterConfig = config.useElasticacheServers();`  

`ElasticacheServersConfig` has follow settings:

#####addNodeAddress
Add Redis cluster node address in `host:port` format. Multiple nodes at once could be added.

#####scanInterval
Default value: `1000`

Elasticache node scan interval in milliseconds.

#####loadBalancer
Default value: `org.redisson.connection.balancer.RoundRobinLoadBalancer`

Сonnection load balancer for multiple Redis slave servers.
#####slaveSubscriptionConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle subscription (pub/sub) connection amount for <b>each</b> slave node
#####slaveSubscriptionConnectionPoolSize
Default value: `25`

Redis 'slave' node maximum subscription (pub/sub) connection pool size for <b>each</b> slave node
#####slaveConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle connection amount for <b>each</b> slave node
#####slaveConnectionPoolSize
Default value: `100`

Redis 'slave' node maximum connection pool size for <b>each</b> slave node
#####masterConnectionMinimumIdleSize
Default value: `5`

Redis 'master' node minimum idle connection amount for <b>each</b> slave node
#####masterConnectionPoolSize
Default value: `100`

Redis 'master' node maximum connection pool size
#####idleConnectionTimeout
Default value: `10000`

If pooled connection not used for a <code>timeout</code> time and current connections amount bigger than minimum idle connections pool size, then it will closed and removed from pool. Value in milliseconds.
#####connectTimeout
Default value: `1000`

Timeout during connecting to any Redis server.
#####timeout
Default value: `1000`

Redis server response timeout. Starts to countdown when Redis command was succesfully sent. Value in milliseconds.
#####retryAttempts
Default value: `3`

Error will be thrown if Redis command can't be sended to Redis server after __retryAttempts__. But if it sent succesfully then __timeout__ will be started.

#####retryInterval
Default value: `1000`

Time interval after which another one attempt to send Redis command will be executed. Value in milliseconds.
#####reconnectionTimeout
Default value: `3000`

Redis server reconnection attempt timeout. On every such timeout event Redisson tries to connect to disconnected Redis server. Value in milliseconds.

#####failedAttempts
Default value: `3`

Redis server will be excluded from the internal list of available slave nodes when sequential unsuccessful execution attempts of any Redis command reaches __failedAttempts__.
#####database
Default value: `0`

Database index used for Redis connection
#####password
Default value: `null`

Password for Redis server authentication.
#####subscriptionsPerConnection
Default value: `5`

Subscriptions per Redis connection limit
#####clientName
Default value: `null`

Name of client connection

####Elasticache JSON and YAML config format
Below is elasticache configuration example in JSON format. All property names matches with `ElasticacheServersConfig` and `Config` object property names.
```json
{
   "elasticacheServersConfig":{
      "idleConnectionTimeout":10000,
      "pingTimeout":1000,
      "connectTimeout":1000,
      "timeout":1000,
      "retryAttempts":3,
      "retryInterval":1000,
      "reconnectionTimeout":3000,
      "failedAttempts":3,
      "password":null,
      "subscriptionsPerConnection":5,
      "clientName":null,
      "loadBalancer":{
         "class":"org.redisson.connection.balancer.RoundRobinLoadBalancer"
      },
      "slaveSubscriptionConnectionMinimumIdleSize":1,
      "slaveSubscriptionConnectionPoolSize":25,
      "slaveConnectionMinimumIdleSize":5,
      "slaveConnectionPoolSize":100,
      "masterConnectionMinimumIdleSize":5,
      "masterConnectionPoolSize":100,
      "readMode":"SLAVE",
      "nodeAddresses":[
         "//127.0.0.1:2812",
         "//127.0.0.1:2815",
         "//127.0.0.1:2813"
      ],
      "scanInterval":1000,
      "database":0
   },
   "threads":0,
   "codec":null,
   "useLinuxNativeEpoll":false,
   "eventLoopGroup":null
}
```

Below is elasticache configuration example in YAML format. All property names matches with `ElasticacheServersConfig` and `Config` object property names.
```yaml
---
elasticacheServersConfig:
  idleConnectionTimeout: 10000
  pingTimeout: 1000
  connectTimeout: 1000
  timeout: 1000
  retryAttempts: 3
  retryInterval: 1000
  reconnectionTimeout: 3000
  failedAttempts: 3
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  loadBalancer: !<org.redisson.connection.balancer.RoundRobinLoadBalancer> {}
  slaveSubscriptionConnectionMinimumIdleSize: 1
  slaveSubscriptionConnectionPoolSize: 25
  slaveConnectionMinimumIdleSize: 5
  slaveConnectionPoolSize: 100
  masterConnectionMinimumIdleSize: 5
  masterConnectionPoolSize: 100
  readMode: "SLAVE"
  nodeAddresses:
  - "//127.0.0.1:2812"
  - "//127.0.0.1:2815"
  - "//127.0.0.1:2813"
  scanInterval: 1000
  database: 0
threads: 0
codec: null
useLinuxNativeEpoll: false
eventLoopGroup: null
```

####Single instance mode
####Single instance settings
Documentation covers Redis single server configuration is [here](http://redis.io/topics/config). Single server connection mode activated by follow line:  
`SingleServerConfig clusterConfig = config.useSingleServer();`  

`SingleServerConfig` has follow settings:

#####address
Redis server address in `host:port` format.

#####subscriptionConnectionMinimumIdleSize
Default value: `1`

Minimum idle Redis subscription connection amount.

#####subscriptionConnectionPoolSize
Default value: `25`

Redis subscription connection maximum pool size.

#####connectionMinimumIdleSize
Default value: `5`

Minimum idle Redis connection amount.

#####connectionPoolSize
Default value: `100`

Redis connection maximum pool size.

#####dnsMonitoring
Default value: `false`

If `true` server address will be monitored for changes in DNS.

#####dnsMonitoringInterval
Default value: `5000`

DNS change monitoring interval.

#####idleConnectionTimeout
Default value: `10000`

If pooled connection not used for a <code>timeout</code> time and current connections amount bigger than minimum idle connections pool size, then it will closed and removed from pool. Value in milliseconds.
#####connectTimeout
Default value: `1000`

Timeout during connecting to any Redis server.
#####timeout
Default value: `1000`

Redis server response timeout. Starts to countdown when Redis command was succesfully sent. Value in milliseconds.
#####retryAttempts
Default value: `3`

Error will be thrown if Redis command can't be sended to Redis server after __retryAttempts__. But if it sent succesfully then __timeout__ will be started.

#####retryInterval
Default value: `1000`

Time interval after which another one attempt to send Redis command will be executed. Value in milliseconds.
#####reconnectionTimeout
Default value: `3000`

Redis server reconnection attempt timeout. On every such timeout event Redisson tries to connect to disconnected Redis server. Value in milliseconds.

#####failedAttempts
Default value: `3`

Redis server will be excluded from the internal list of available slave nodes when sequential unsuccessful execution attempts of any Redis command reaches __failedAttempts__.
#####database
Default value: `0`

Database index used for Redis connection
#####password
Default value: `null`

Password for Redis server authentication.
#####subscriptionsPerConnection
Default value: `5`

Subscriptions per Redis connection limit
#####clientName
Default value: `null`

Name of client connection

####Single instance JSON and YAML config format
Below is single instance configuration example in JSON format. All property names matches with `SingleServerConfig` and `Config` object property names.
```json
{
   "singleServerConfig":{
      "idleConnectionTimeout":10000,
      "pingTimeout":1000,
      "connectTimeout":1000,
      "timeout":1000,
      "retryAttempts":3,
      "retryInterval":1000,
      "reconnectionTimeout":3000,
      "failedAttempts":3,
      "password":null,
      "subscriptionsPerConnection":5,
      "clientName":null,
      "address":[
         "//127.0.0.1:6379"
      ],
      "subscriptionConnectionMinimumIdleSize":1,
      "subscriptionConnectionPoolSize":25,
      "connectionMinimumIdleSize":5,
      "connectionPoolSize":100,
      "database":0,
      "dnsMonitoring":false,
      "dnsMonitoringInterval":5000
   },
   "threads":0,
   "codec":null,
   "useLinuxNativeEpoll":false,
   "eventLoopGroup":null
}
```

Below is single instance configuration example in YAML format. All property names matches with `SingleServerConfig` and `Config` object property names.
```yaml
---
singleServerConfig:
  idleConnectionTimeout: 10000
  pingTimeout: 1000
  connectTimeout: 1000
  timeout: 1000
  retryAttempts: 3
  retryInterval: 1000
  reconnectionTimeout: 3000
  failedAttempts: 3
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  address:
  - "//127.0.0.1:6379"
  subscriptionConnectionMinimumIdleSize: 1
  subscriptionConnectionPoolSize: 25
  connectionMinimumIdleSize: 5
  connectionPoolSize: 100
  database: 0
  dnsMonitoring: false
  dnsMonitoringInterval: 5000
threads: 0
codec: null
useLinuxNativeEpoll: false
eventLoopGroup: null
```
####Sentinel mode
####Sentinel settings

Documentation covers Redis server sentinel configuration is [here](http://redis.io/topics/sentinel). Cluster connection mode activated by follow line:  
`SentinelServersConfig clusterConfig = config.useSentinelServers();`  

`SentinelServersConfig` has follow settings:

#####masterName

Master server name used by Redis Sentinel servers and master change monitoring task.

#####addSentinelAddress
Add Redis Sentinel node address in `host:port` format. Multiple nodes at once could be added.


#####loadBalancer
Default value: `org.redisson.connection.balancer.RoundRobinLoadBalancer`

Сonnection load balancer for multiple Redis slave servers.
#####slaveSubscriptionConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle subscription (pub/sub) connection amount for <b>each</b> slave node
#####slaveSubscriptionConnectionPoolSize
Default value: `25`

Redis 'slave' node maximum subscription (pub/sub) connection pool size for <b>each</b> slave node
#####slaveConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle connection amount for <b>each</b> slave node
#####slaveConnectionPoolSize
Default value: `100`

Redis 'slave' node maximum connection pool size for <b>each</b> slave node
#####masterConnectionMinimumIdleSize
Default value: `5`

Redis 'master' node minimum idle connection amount for <b>each</b> slave node
#####masterConnectionPoolSize
Default value: `100`

Redis 'master' node maximum connection pool size
#####idleConnectionTimeout
Default value: `10000`

If pooled connection not used for a <code>timeout</code> time and current connections amount bigger than minimum idle connections pool size, then it will closed and removed from pool. Value in milliseconds.
#####connectTimeout
Default value: `1000`

Timeout during connecting to any Redis server.
#####timeout
Default value: `1000`

Redis server response timeout. Starts to countdown when Redis command was succesfully sent. Value in milliseconds.
#####retryAttempts
Default value: `3`

Error will be thrown if Redis command can't be sended to Redis server after __retryAttempts__. But if it sent succesfully then __timeout__ will be started.

#####retryInterval
Default value: `1000`

Time interval after which another one attempt to send Redis command will be executed. Value in milliseconds.
#####reconnectionTimeout
Default value: `3000`

Redis server reconnection attempt timeout. On every such timeout event Redisson tries to connect to disconnected Redis server. Value in milliseconds.

#####failedAttempts
Default value: `3`

Redis server will be excluded from the internal list of available slave nodes when sequential unsuccessful execution attempts of any Redis command reaches __failedAttempts__.
#####database
Default value: `0`

Database index used for Redis connection
#####password
Default value: `null`

Password for Redis server authentication.
#####subscriptionsPerConnection
Default value: `5`

Subscriptions per Redis connection limit
#####clientName
Default value: `null`

Name of client connection
####Sentinel JSON and YAML config format
Below is sentinel configuration example in JSON format. All property names matches with `SentinelServersConfig` and `Config` object property names.
```json
{
   "sentinelServersConfig":{
      "idleConnectionTimeout":10000,
      "pingTimeout":1000,
      "connectTimeout":1000,
      "timeout":1000,
      "retryAttempts":3,
      "retryInterval":1000,
      "reconnectionTimeout":3000,
      "failedAttempts":3,
      "password":null,
      "subscriptionsPerConnection":5,
      "clientName":null,
      "loadBalancer":{
         "class":"org.redisson.connection.balancer.RoundRobinLoadBalancer"
      },
      "slaveSubscriptionConnectionMinimumIdleSize":1,
      "slaveSubscriptionConnectionPoolSize":25,
      "slaveConnectionMinimumIdleSize":5,
      "slaveConnectionPoolSize":100,
      "masterConnectionMinimumIdleSize":5,
      "masterConnectionPoolSize":100,
      "readMode":"SLAVE",
      "sentinelAddresses":[
         "//127.0.0.1:26379",
         "//127.0.0.1:26389"
      ],
      "masterName":"mymaster",
      "database":0
   },
   "threads":0,
   "codec":null,
   "useLinuxNativeEpoll":false,
   "eventLoopGroup":null
}
```

Below is sentinel configuration example in YAML format. All property names matches with `SentinelServersConfig` and `Config` object property names.
```yaml
---
sentinelServersConfig:
  idleConnectionTimeout: 10000
  pingTimeout: 1000
  connectTimeout: 1000
  timeout: 1000
  retryAttempts: 3
  retryInterval: 1000
  reconnectionTimeout: 3000
  failedAttempts: 3
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  loadBalancer: !<org.redisson.connection.balancer.RoundRobinLoadBalancer> {}
  slaveSubscriptionConnectionMinimumIdleSize: 1
  slaveSubscriptionConnectionPoolSize: 25
  slaveConnectionMinimumIdleSize: 5
  slaveConnectionPoolSize: 100
  masterConnectionMinimumIdleSize: 5
  masterConnectionPoolSize: 100
  readMode: "SLAVE"
  sentinelAddresses:
  - "//127.0.0.1:26379"
  - "//127.0.0.1:26389"
  masterName: "mymaster"
  database: 0
threads: 0
codec: null
useLinuxNativeEpoll: false
eventLoopGroup: null
```

####Master slave mode
####Master slave settings

Documentation covers Redis server master/slave configuration is [here](http://redis.io/topics/replication). Master slave connection mode activated by follow line:  
`MasterSlaveServersConfig clusterConfig = config.useMasterSlaveServers();`  

`MasterSlaveServersConfig` has follow settings:

#####masterAddress

Redis master node address in `host:port` format.

#####addSlaveAddress
Add Redis slave node address in `host:port` format. Multiple nodes at once could be added.


#####loadBalancer
Default value: `org.redisson.connection.balancer.RoundRobinLoadBalancer`

Сonnection load balancer for multiple Redis slave servers.
#####slaveSubscriptionConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle subscription (pub/sub) connection amount for <b>each</b> slave node
#####slaveSubscriptionConnectionPoolSize
Default value: `25`

Redis 'slave' node maximum subscription (pub/sub) connection pool size for <b>each</b> slave node
#####slaveConnectionMinimumIdleSize
Default value: `1`

Redis 'slave' node minimum idle connection amount for <b>each</b> slave node
#####slaveConnectionPoolSize
Default value: `100`

Redis 'slave' node maximum connection pool size for <b>each</b> slave node
#####masterConnectionMinimumIdleSize
Default value: `5`

Redis 'master' node minimum idle connection amount for <b>each</b> slave node
#####masterConnectionPoolSize
Default value: `100`

Redis 'master' node maximum connection pool size
#####idleConnectionTimeout
Default value: `10000`

If pooled connection not used for a <code>timeout</code> time and current connections amount bigger than minimum idle connections pool size, then it will closed and removed from pool. Value in milliseconds.
#####connectTimeout
Default value: `1000`

Timeout during connecting to any Redis server.
#####timeout
Default value: `1000`

Redis server response timeout. Starts to countdown when Redis command was succesfully sent. Value in milliseconds.
#####retryAttempts
Default value: `3`

Error will be thrown if Redis command can't be sended to Redis server after __retryAttempts__. But if it sent succesfully then __timeout__ will be started.

#####retryInterval
Default value: `1000`

Time interval after which another one attempt to send Redis command will be executed. Value in milliseconds.
#####reconnectionTimeout
Default value: `3000`

Redis server reconnection attempt timeout. On every such timeout event Redisson tries to connect to disconnected Redis server. Value in milliseconds.

#####failedAttempts
Default value: `3`

Redis server will be excluded from the internal list of available slave nodes when sequential unsuccessful execution attempts of any Redis command reaches __failedAttempts__.
#####database
Default value: `0`

Database index used for Redis connection
#####password
Default value: `null`

Password for Redis server authentication.
#####subscriptionsPerConnection
Default value: `5`

Subscriptions per Redis connection limit
#####clientName
Default value: `null`

Name of client connection

####Master slave JSON and YAML config format
Below is master slave configuration example in JSON format. All property names matches with `MasterSlaveServersConfig` and `Config` object property names.
```json
{
   "masterSlaveServersConfig":{
      "idleConnectionTimeout":10000,
      "pingTimeout":1000,
      "connectTimeout":1000,
      "timeout":1000,
      "retryAttempts":3,
      "retryInterval":1000,
      "reconnectionTimeout":3000,
      "failedAttempts":3,
      "password":null,
      "subscriptionsPerConnection":5,
      "clientName":null,
      "loadBalancer":{
         "class":"org.redisson.connection.balancer.RoundRobinLoadBalancer"
      },
      "slaveSubscriptionConnectionMinimumIdleSize":1,
      "slaveSubscriptionConnectionPoolSize":25,
      "slaveConnectionMinimumIdleSize":5,
      "slaveConnectionPoolSize":100,
      "masterConnectionMinimumIdleSize":5,
      "masterConnectionPoolSize":100,
      "readMode":"SLAVE",
      "slaveAddresses":[
         "//127.0.0.1:6381",
         "//127.0.0.1:6380"
      ],
      "masterAddress":[
         "//127.0.0.1:6379"
      ],
      "database":0
   },
   "threads":0,
   "codec":null,
   "useLinuxNativeEpoll":false,
   "eventLoopGroup":null
}
```

Below is master slave configuration example in YAML format. All property names matches with `MasterSlaveServersConfig` and `Config` object property names.
```yaml
---
masterSlaveServersConfig:
  idleConnectionTimeout: 10000
  pingTimeout: 1000
  connectTimeout: 1000
  timeout: 1000
  retryAttempts: 3
  retryInterval: 1000
  reconnectionTimeout: 3000
  failedAttempts: 3
  password: null
  subscriptionsPerConnection: 5
  clientName: null
  loadBalancer: !<org.redisson.connection.balancer.RoundRobinLoadBalancer> {}
  slaveSubscriptionConnectionMinimumIdleSize: 1
  slaveSubscriptionConnectionPoolSize: 25
  slaveConnectionMinimumIdleSize: 5
  slaveConnectionPoolSize: 100
  masterConnectionMinimumIdleSize: 5
  masterConnectionPoolSize: 100
  readMode: "SLAVE"
  slaveAddresses:
  - "//127.0.0.1:6381"
  - "//127.0.0.1:6380"
  masterAddress:
  - "//127.0.0.1:6379"
  database: 0
threads: 0
codec: null
useLinuxNativeEpoll: false
eventLoopGroup: null
```
##Operations execution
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
