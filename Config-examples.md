Single server connection:
```java
// connects to default Redis server 127.0.0.1:6379
Redisson redisson = Redisson.create();
```

```java
// connects to single Redis server via Config
Config config = new Config();
config.useSingleServer().setAddress("127.0.0.1:6379");

//or with database select num = 1
config.useSingleServer().setAddress("127.0.0.1:6379").setDatabase(1);

Redisson redisson = Redisson.create(config);
```

Master/Slave servers connection:
```java
Config config = new Config();
config.useMasterSlaveServers()
    .setMasterAddress("127.0.0.1:6379")
    .setLoadBalancer(new RandomLoadBalancer()) // RoundRobinLoadBalancer used by default
    .addSlaveAddress("127.0.0.1:6389", "127.0.0.1:6332", "127.0.0.1:6419")
    .addSlaveAddress("127.0.0.1:6399");

Redisson redisson = Redisson.create(config);
```

Sentinel servers connection:
```java
Config config = new Config();
config.useSentinelServers()
    .setMasterName("mymaster")
    .addSentinelAddress("127.0.0.1:26389", "127.0.0.1:26379")
    .addSentinelAddress("127.0.0.1:26319");

Redisson redisson = Redisson.create(config);
```

Cluster nodes connections:
```java
Config config = new Config();
config.useClusterServers()
    .setScanInterval(2000) // sets cluster state scan interval
    .addNodeAddress("127.0.0.1:7000", "127.0.0.1:7001")
    .addNodeAddress("127.0.0.1:7002");

Redisson redisson = Redisson.create(config);
```


AWS ElastiCache nodes connections:
```java
Config config = new Config();
config.useElasticacheServers()
    .setScanInterval(2000) // set master node change scan interval
    .addNodeAddress("127.0.0.1:7000", "127.0.0.1:7001")
    .addNodeAddress("127.0.0.1:7002");

Redisson redisson = Redisson.create(config);
```