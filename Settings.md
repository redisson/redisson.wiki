1. [Common settings](#common-settings)
2. [Cluster servers settings](#cluster-servers-settings)
3. [Elasticache servers settings](#elasticache-servers-settings)
4. [Single server settings](#single-server-settings)
5. [Sentinel servers settings](#sentinel-servers-settings)
6. [Master slave servers settings](#master-slave-servers-settings)

##Common settings
Settings for all connection modes.

###codec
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

###threads
Default value: `current_processors_amount * 2`

Threads amount shared between all redis node clients.

###useLinuxNativeEpoll
Default value: `false`

Activates an unix socket if servers binded to loopback interface. Also used for epoll transport activation.
<b>netty-transport-native-epoll</b> library should be included in classpath.

##Cluster servers settings
Cluster servers connection mode settings.

####useClusterServers

returns `ClusterServersConfig` object

Configuration for Redis cluster. Read more about how to configure Redis cluster [here](http://redis.io/topics/cluster-tutorial). 

####`ClusterServersConfig` settings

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

#####subscriptionsPerConnection

#####clientName


##Elasticache servers settings
Elasticache servers connection mode settings.

#### useElasticacheServers
returns `ElasticacheServersConfig` object

Configuration for an [AWS ElastiCache](https://aws.amazon.com/ru/elasticache/) replication group. A replication group is composed of a single master endpoint and multiple read slaves.

####`ElasticacheServersConfig` settings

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

##Single server settings
Single server connection mode settings.

####useSingleServer
returns `SingleServerConfig` object

Configuration for single Redis server.

####`SingleServerConfig` settings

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

##Sentinel servers settings
Sentinel servers connection mode settings.

####useSentinelServers
returns `SentinelServersConfig` object

Configuration for Redis Sentinel servers. Read more about how to configure Redis Sentinel servers [here](http://redis.io/topics/sentinel). 

####`SingleServerConfig` settings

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

##Master slave servers settings
Master slave servers connection mode settings.

####useMasterSlaveServers

returns `MasterSlaveServersConfig` object

Configuration for Redis master/slave servers. Read more about how to configure Redis master/slave servers [here](http://redis.io/topics/replication). 

####`MasterSlaveServersConfig` settings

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
