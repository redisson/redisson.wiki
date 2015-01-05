Single server connection:
```java
// connects to default Redis server 127.0.0.1:6379
Redisson redisson = Redisson.create();
```

```java
// connects to single Redis server via Config
Config config = new Config();
    config.useSingleServer()
          .setAddress("127.0.0.1:6379");

Redisson redisson = Redisson.create(config);
```

Master/Slave servers connection:
```java
Config config = new Config();
config.useMasterSlaveConnection()
    .setMasterAddress("127.0.0.1:6379")
    .setLoadBalancer(new RandomLoadBalancer()) // RoundRobinLoadBalancer used by default
    .addSlaveAddress("127.0.0.1:6389", "127.0.0.1:6332", "127.0.0.1:6419")
    .addSlaveAddress("127.0.0.1:6399");

Redisson redisson = Redisson.create(config);
```

Sentinel servers connection:
```java
Config config = new Config();
config.useSentinelConnection()
    .setMasterName("mymaster")
    .setLoadBalancer(new RandomLoadBalancer()) // RoundRobinLoadBalancer used by default
    .addSentinelAddress("127.0.0.1:26389", "127.0.0.1:26379")
    .addSentinelAddress("127.0.0.1:26319");

Redisson redisson = Redisson.create(config);
```