###Basic settings

####codec
Redis data codec. There are few implementations:  

`org.redisson.codec.JsonJacksonCodec` - [Jackson JSON](https://github.com/FasterXML/jackson) codec used by default  
`org.redisson.codec.CborJacksonCodec` - [CBOR](http://cbor.io/) binary json codec  
`org.redisson.codec.MsgPackJacksonCodec` - [MsgPack](http://msgpack.org/) binary json codec  
`org.redisson.codec.KryoCodec` - [Kryo](https://github.com/EsotericSoftware/kryo) binary codec  
`org.redisson.codec.SerializationCodec` - JDK Serialization codec  
`org.redisson.codec.FstCodec` - [FST](https://github.com/RuedigerMoeller/fast-serialization) up to 10 times faster and 100% JDK Serialization compatible codec  
`org.redisson.codec.LZ4Codec` - [LZ4](https://github.com/jpountz/lz4-java) compression codec  
`org.redisson.codec.SnappyCodec` - [Snappy](https://github.com/xerial/snappy-java) compression codec  

`org.redisson.client.codec.StringCodec` - simple String codec  
`org.redisson.client.codec.LongCodec` - simple Long codec  

####threads
Threads amount shared between all redis node clients

####useLinuxNativeEpoll

###Connection modes

####useClusterServers

####useElasticacheServers

####useSingleServer

####useSentinelConnection

####useMasterSlaveConnection