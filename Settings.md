###Basic settings

####codec
Redis key/value codec. There are few implementations:  

`org.redisson.codec.JsonJacksonCodec` used by default  
`org.redisson.codec.KryoCodec`  
`org.redisson.codec.SerializationCodec`  
`org.redisson.client.codec.StringCodec`  
`org.redisson.client.codec.LongCodec`  

####threads
Threads amount shared between all redis node clients

####useLinuxNativeEpoll

###Connection modes

####useClusterServers

####useElasticacheServers

####useSingleServer

####useSentinelConnection

####useMasterSlaveConnection