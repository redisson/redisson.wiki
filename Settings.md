##Basic settings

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




##Five modes of Redis configuration:

###useClusterServers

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

#####slaveSubscriptionConnectionMinimumIdleSize

#####slaveSubscriptionConnectionPoolSize

#####slaveConnectionMinimumIdleSize

#####slaveConnectionPoolSize

#####masterConnectionMinimumIdleSize

#####masterConnectionPoolSize

#####idleConnectionTimeout

#####connectTimeout

#####timeout

#####retryAttempts

#####retryInterval

#####reconnectionTimeout

#####failedAttempts

#####database

#####password

#####subscriptionsPerConnection

#####clientName


###useElasticacheServers
returns `ElasticacheServersConfig` object

Configuration for an [AWS ElastiCache](https://aws.amazon.com/ru/elasticache/) replication group. A replication group is composed of a single master endpoint and multiple read slaves.

####`ElasticacheServersConfig` settings

#####addNodeAddress
Add Redis cluster node address in `host:port` format. Multiple nodes at once could be added.

#####scanInterval
Default value: `1000`

Elasticache node scan interval in milliseconds.


#####loadBalancer

#####slaveSubscriptionConnectionMinimumIdleSize

#####slaveSubscriptionConnectionPoolSize

#####slaveConnectionMinimumIdleSize

#####slaveConnectionPoolSize

#####masterConnectionMinimumIdleSize

#####masterConnectionPoolSize

#####idleConnectionTimeout

#####connectTimeout

#####timeout

#####retryAttempts

#####retryInterval

#####reconnectionTimeout

#####failedAttempts

#####database

#####password

#####subscriptionsPerConnection

#####clientName


###useSingleServer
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

#####slaveSubscriptionConnectionMinimumIdleSize

#####slaveSubscriptionConnectionPoolSize

#####slaveConnectionMinimumIdleSize

#####slaveConnectionPoolSize

#####masterConnectionMinimumIdleSize

#####masterConnectionPoolSize

#####idleConnectionTimeout

#####connectTimeout

#####timeout

#####retryAttempts

#####retryInterval

#####reconnectionTimeout

#####failedAttempts

#####database

#####password

#####subscriptionsPerConnection

#####clientName

###useSentinelConnection
returns `SentinelServersConfig` object

Configuration for Redis Sentinel servers. Read more about how to configure Redis Sentinel servers [here](http://redis.io/topics/sentinel). 

####`SingleServerConfig` settings

#####masterName

Master server name used by Redis Sentinel servers and master change monitoring task.

#####addSentinelAddress
Add Redis Sentinel node address in `host:port` format. Multiple nodes at once could be added.


#####loadBalancer

#####slaveSubscriptionConnectionMinimumIdleSize

#####slaveSubscriptionConnectionPoolSize

#####slaveConnectionMinimumIdleSize

#####slaveConnectionPoolSize

#####masterConnectionMinimumIdleSize

#####masterConnectionPoolSize

#####idleConnectionTimeout

#####connectTimeout

#####timeout

#####retryAttempts

#####retryInterval

#####reconnectionTimeout

#####failedAttempts

#####database

#####password

#####subscriptionsPerConnection

#####clientName


###useMasterSlaveConnection

returns `MasterSlaveServersConfig` object

Configuration for Redis master/slave servers. Read more about how to configure Redis master/slave servers [here](http://redis.io/topics/replication). 

####`MasterSlaveServersConfig` settings

#####masterAddress

Redis master node address in `host:port` format.

#####addSlaveAddress
Add Redis slave node address in `host:port` format. Multiple nodes at once could be added.


#####loadBalancer

#####slaveSubscriptionConnectionMinimumIdleSize

#####slaveSubscriptionConnectionPoolSize

#####slaveConnectionMinimumIdleSize

#####slaveConnectionPoolSize

#####masterConnectionMinimumIdleSize

#####masterConnectionPoolSize

#####idleConnectionTimeout

#####connectTimeout

#####timeout

#####retryAttempts

#####retryInterval

#####reconnectionTimeout

#####failedAttempts

#####database

#####password

#####subscriptionsPerConnection

#####clientName
