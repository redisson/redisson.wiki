* [1. Overview](#1-overview)
* [2. Configuration](#2-configuration)
  * [2.1. Programmatically configuration](#21-programmatically-configuration)
  * [2.2. Declaratively configuration](#22-declaratively-configuration)
  * [2.3. Common settings](#23-common-settings)
  * [2.4. Cluster mode](#24-cluster-mode)
    * [2.4.1. Settings](#241-cluster-settings)
    * [2.4.2. JSON and YAML config format](#242-cluster-json-and-yaml-config-format)
  * [2.5. Elasticache mode](#25-elasticache-mode)
    * [2.5.1. Settings](#251-elasticache-settings)
    * [2.5.2. JSON and YAML config format](#252-elasticache-json-and-yaml-config-format)
  * [2.6. Single instance mode](#26-single-instance-mode)
    * [2.6.1. Settings](#261-single-instance-settings)
    * [2.6.2. JSON and YAML config format](#262-single-instance-json-and-yaml-config-format)
  * [2.7. Sentinel mode](#27-sentinel-mode)
    * [2.7.1. Settings](#271-sentinel-settings)
    * [2.7.2. JSON and YAML config format](#272-sentinel-json-and-yaml-config-format)
  * [2.8. Master slave mode](#28-master-slave-mode)
    * [2.8.1. Settings](#281-master-slave-settings)
    * [2.8.2. JSON and YAML config format](#282-master-slave-json-and-yaml-config-format)
* [3. Operations execution](#3-operations-execution)
  * [3.1. Async way](#31-async-way)
  * [3.2. Reactive way](#32-reactive-way)
* [4. Data serialization](#4-data-serialization)
* [5. Distributed objects](#5-distributed-objects)
  * [5.1. Object](#51-object)
  * [5.2. BitSet](#52-bitset)
  * [5.3. Lock](#53-lock)
  * [5.4. MultiLock](#54-multilock)
  * [5.5. ReadWriteLock](#55-readwritelock)
  * [5.6. Semaphore](#56-semaphore)
  * [5.7. AtomicLong](#57-atomiclong)
  * [5.8. AtomicDouble](#58-atomicdouble)
  * [5.9. CountDownLatch](#59-countdownlatch)
  * [5.10. Topic](#510-topic)
    * [5.10.1. Pattern](#5101-topic-pattern)
  * [5.11. Bloom filter](#511-bloom-filter)
* [6. Distributed collections](#6-distributed-collections)
  * [6.1. Map](#61-map)
    * [6.1.1. Eviction](#611-map-eviction)
  * [6.2. Set](#62-set)
    * [6.2.1. Eviction](#621-set-eviction)
  * [6.3. SortedSet](#63-sortedset)
  * [6.4. ScoredSortedSet](#64-scoredsortedset)
  * [6.5. LexSortedSet](#65-lexsortedset)
  * [6.6. List](#66-list)
  * [6.7. Queue](#67-queue)
  * [6.8. Deque](#68-deque)
  * [6.9. Blocking Queue](#69-blocking-queue)
  * [6.10. Blocking Deque](#610-blocking-deque)
* [7. Additional features](#7-additional-features)
  * [7.1. Operations with Keys](#71-operations-with-keys)
  * [7.2. Operations with nodes](#72-operations-with-nodes)
  * [7.3. Execution batches of commands](#73-execution-batches-of-commands)
  * [7.4. Scripting](#74-scripting)
  * [7.5. Spring cache integration](#75-spring-cache-integration)
  * [7.6. Low level Redis client](#76-low-level-redis-client)

##1. Overview
Redisson is bigger than java Redis client it's a framework for handling familiar java objects backed by in-memory  Redis server. The aim of Redisson is to provide more convenient and easiest way to work with Redis.  

Each Redis server instance can handle up to 1TB RAM.  

Based on [Netty](http://netty.io/) framework. [Redis](http://redis.io) 2.8+ and JDK 1.6+ compatible.
##2. Configuration
##2.1. Programmatically configuration
Programmatic configuration performed by `Config` object instance. For example:  
```java
Config config = new Config();
config.setUseLinuxNativeEpoll(true);
config.useClusterServers()
      .addNodeAddress("127.0.0.1:7181");
```
##2.2. Declaratively configuration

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
##2.3. Common settings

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

####2.4. Cluster mode
Programmatic config example:  
```java
Config config = new Config();
config.useClusterServers()
    .setScanInterval(2000) // cluster state scan interval in milliseconds
    .addNodeAddress("127.0.0.1:7000", "127.0.0.1:7001")
    .addNodeAddress("127.0.0.1:7002");

Redisson redisson = Redisson.create(config);
```
####2.4.1. Cluster settings
Documentation covers Redis server cluster configuration is [here](http://redis.io/topics/cluster-tutorial). Minimal cluster configuration requires to contain at least three master nodes. Cluster connection mode activated by follow line:  
`ClusterServersConfig clusterConfig = config.useClusterServers();`  

`ClusterServersConfig` settings listed below:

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

####2.4.2. Cluster JSON and YAML config format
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

####2.5. Elasticache mode
Programmatic config example:
```java
Config config = new Config();
config.useElasticacheServers()
    .setScanInterval(2000) // master node change scan interval
    .addNodeAddress("127.0.0.1:7000", "127.0.0.1:7001")
    .addNodeAddress("127.0.0.1:7002");

Redisson redisson = Redisson.create(config);
```
####2.5.1. Elasticache settings
Documentation covers AWS Elasticache Redis server configuration is [here](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/GettingStarted.html). Elasticache connection mode activated by follow line:  `ElasticacheServersConfig clusterConfig = config.useElasticacheServers();`  

`ElasticacheServersConfig` settings listed below:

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

####2.5.2. Elasticache JSON and YAML config format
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

####2.6. Single instance mode
Programmatic config example:  
```java
// connects to 127.0.0.1:6379 by default
Redisson redisson = Redisson.create();

Config config = new Config();
config.useSingleServer().setAddress("myredisserver:6379");
Redisson redisson = Redisson.create(config);
```
####2.6.1. Single instance settings
Documentation covers Redis single server configuration is [here](http://redis.io/topics/config). Single server connection mode activated by follow line:  
`SingleServerConfig clusterConfig = config.useSingleServer();`  

`SingleServerConfig` settings listed below:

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

####2.6.2. Single instance JSON and YAML config format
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
####2.7. Sentinel mode
Programmatic config example:  
```java
Config config = new Config();
config.useSentinelServers()
    .setMasterName("mymaster")
    .addSentinelAddress("127.0.0.1:26389", "127.0.0.1:26379")
    .addSentinelAddress("127.0.0.1:26319");

Redisson redisson = Redisson.create(config);
```
####2.7.1. Sentinel settings

Documentation covers Redis server sentinel configuration is [here](http://redis.io/topics/sentinel). Cluster connection mode activated by follow line:  
`SentinelServersConfig clusterConfig = config.useSentinelServers();`  

`SentinelServersConfig` settings listed below:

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
####2.7.2. Sentinel JSON and YAML config format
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

####2.8. Master slave mode
Programmatic config example:  
```java
Config config = new Config();
config.useMasterSlaveServers()
    .setMasterAddress("127.0.0.1:6379")
    .addSlaveAddress("127.0.0.1:6389", "127.0.0.1:6332", "127.0.0.1:6419")
    .addSlaveAddress("127.0.0.1:6399");

Redisson redisson = Redisson.create(config);
```
####2.8.1. Master slave settings

Documentation covers Redis server master/slave configuration is [here](http://redis.io/topics/replication). Master slave connection mode activated by follow line:  
`MasterSlaveServersConfig clusterConfig = config.useMasterSlaveServers();`  

`MasterSlaveServersConfig` settings listed below:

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

####2.8.2. Master slave JSON and YAML config format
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
##3. Operations execution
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
####3.1. Async way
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
####3.2. Reactive way
Redisson supports Reactive approach via new [Reactive Streams](http://reactive-streams.org) Standard implementation based on famous [Reactor](http://projectreactor.io) project. Reactive objects are available via separate api through `RedissonReactiveClient` interface:
```java
RedissonReactiveClient client = Redisson.createReactive(config);
RAtomicLongReactive longObject = client.getAtomicLong("myLong");

Publisher<Boolean> csPublisher = longObject.compareAndSet(10, 91);

Publisher<Long> getPublisher = longObject.get();
```
##4. Data serialization
Data serialization is extensively used by Redisson to marshall and unmarshall bytes received or sent over network link with Redis server. Many popular codecs are available for usage:  

Codec class name| Description
--- | --- | ---
`org.redisson.codec.JsonJacksonCodec`| [Jackson JSON](https://github.com/FasterXML/jackson) codec. __Default codec__
`org.redisson.codec.CborJacksonCodec`| [CBOR](http://cbor.io/) binary json codec  
`org.redisson.codec.MsgPackJacksonCodec`| [MsgPack](http://msgpack.org/) binary json codec  
`org.redisson.codec.KryoCodec`| [Kryo](https://github.com/EsotericSoftware/kryo) binary codec  
`org.redisson.codec.SerializationCodec`| JDK Serialization codec  
`org.redisson.codec.FstCodec`| [FST](https://github.com/RuedigerMoeller/fast-serialization) up to 10 times faster and 100% JDK Serialization compatible codec  
`org.redisson.codec.LZ4Codec`| [LZ4](https://github.com/jpountz/lz4-java) compression codec  
`org.redisson.codec.SnappyCodec`| [Snappy](https://github.com/xerial/snappy-java) compression codec  
`org.redisson.client.codec.StringCodec`| String codec  
`org.redisson.client.codec.LongCodec`| Long codec  
##5. Distributed objects
####5.1. Object
`RBucket` object is an universal holder for any type of object.
```java
RBucket<AnyObject> bucket = redisson.getBucket("anyObject");
bucket.set(new AnyObject(1));
AnyObject obj = bucket.get();

bucket.trySet(new AnyObject(3));
bucket.compareAndSet(new AnyObject(4), new AnyObject(5));
bucket.getAndSet(new AnyObject(6));
```
####5.2. BitSet
```java
RBitSet set = redisson.getBitSet("simpleBitset");
set.set(0, true);
set.set(1812, false);
set.clear(0);
set.addAsync("e");
set.xor("anotherBitset");
```
####5.3. Lock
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
####5.4. MultiLock
TODO
####5.5. ReadWriteLock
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
####5.6. Semaphore
```java
RSemaphore semaphore = redisson.getSemaphore("semaphore");
semaphore.acquire();
semaphore.acquire(23);
semaphore.tryAcquire();
semaphore.tryAcquire(23, TimeUnit.SECONDS);
semaphore.release(10);
semaphore.release();
```
####5.7. AtomicLong
```java
RAtomicLong atomicLong = redisson.getAtomicLong("myAtomicLong");
atomicLong.set(3);
atomicLong.incrementAndGet();
atomicLong.get();
```
####5.8. AtomicDouble
```java
RAtomicDouble atomicDouble = redisson.getAtomicDouble("myAtomicDouble");
atomicDouble.set(2.81);
atomicDouble.addAndGet(4.11);
atomicDouble.get();
```
####5.9. CountDownLatch
```java
RCountDownLatch latch = redisson.getCountDownLatch("anyCountDownLatch");
latch.trySetCount(1);
latch.await();

// in other thread or other JVM
RCountDownLatch latch = redisson.getCountDownLatch("anyCountDownLatch");
latch.countDown();
```
####5.10. Topic
Redisson implements Publish / Subscribe functions via `RTopic` objects.
```java
RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
topic.addListener(new MessageListener<SomeObject>() {

    public void onMessage(String channel, SomeObject message) {
        //...
    }
});

// in other thread or other JVM
RTopic<SomeObject> topic = redisson.getTopic("anyTopic");
long clientsReceivedMessage = topic.publish(new SomeObject());
```
#####5.10.1. Topic pattern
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
####5.11. Bloom filter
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
##6. Distributed collections
####6.1. Map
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
#####6.1.1. Map eviction
```java
RMapCache<String, SomeObject> map = redisson.getMapCache("anyMap");
// ttl = 10 minutes, 
map.put("key1", new SomeObject(), 10, TimeUnit.MINUTES);
// ttl = 10 minutes, maxIdleTime = 10 seconds
map.put("key1", new SomeObject(), 10, TimeUnit.MINUTES, 10, TimeUnit.SECONDS);

// ttl = 3 seconds
map.putIfAbsent("key2", new SomeObject(), 3, TimeUnit.SECONDS);
// ttl = 40 seconds, maxIdleTime = 10 seconds
map.putIfAbsent("key2", new SomeObject(), 40, TimeUnit.SECONDS, 10, TimeUnit.SECONDS);
```
####6.2. Set
```java
RSet<SomeObject> set = redisson.getSet("anySet");
set.add(new SomeObject());
set.remove(new SomeObject());
```
#####6.2.1. Set eviction
```java
RSetCache<SomeObject> set = redisson.getSetCache("anySet");
// ttl = 10 seconds
set.add(new SomeObject(), 10, TimeUnit.SECONDS);
```
####6.3. SortedSet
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
####6.4. ScoredSortedSet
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
####6.5. LexSortedSet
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
####6.6. List
```java
RList<SomeObject> list = redisson.getList("anyList");
list.add(new SomeObject());
list.get(0);
list.remove(new SomeObject());
```
####6.7. Queue
```java
RQueue<SomeObject> queue = redisson.getQueue("anyQueue");
queue.add(new SomeObject());
SomeObject obj = queue.peek();
SomeObject someObj = queue.poll();
```
####6.8. Deque
```java
RDeque<SomeObject> queue = redisson.getDeque("anyDeque");
queue.addFirst(new SomeObject());
queue.addLast(new SomeObject());
SomeObject obj = queue.removeFirst();
SomeObject someObj = queue.removeLast();
```
####6.9. Blocking Queue
```java
RBlockingQueue<SomeObject> queue = redisson.getBlockingQueue("anyQueue");
queue.offer(new SomeObject(), 12, TimeUnit.SECONDS);
SomeObject obj = queue.peek();
SomeObject someObj = queue.poll();
```
####6.10. Blocking Deque
```java
RBlockingDeque<Integer> deque = redisson.getBlockingDeque("anyDeque");
deque.putFirst(1);
deque.putLast(2);
Integer firstValue = queue.takeFirst();
Integer lastValue = queue.takeLast();
```
##7. Additional features
####7.1. Operations with Keys
Each Redisson object bound to Redis key. All operations with keys are extracted to RKeys interface.
``` java
RKeys keys = redisson.getKeys();

Iterable<String> allKeys = keys.getKeys();
Iterable<String> foundedKeys = keys.getKeysByPattern('key*');
keys.delete("obj1", "obj2", "obj3");
keys.deleteByPattern("test?");
keys.randomKey();
```
####7.2. Operations with nodes
__TODO__
####7.3. Execution batches of commands
```java
RBatch batch = redisson.createBatch();
batch.getMap("test").fastPutAsync("1", "2");
batch.getMap("test").fastPutAsync("2", "3");
batch.getMap("test").putAsync("2", "5");
batch.getAtomicLongAsync("counter").incrementAndGetAsync();
batch.getAtomicLongAsync("counter").incrementAndGetAsync();

List<?> res = batch.execute();
```
####7.4. Scripting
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
####7.5. Spring cache integration
__TODO__
####7.6. Low level Redis client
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
