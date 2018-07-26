when I run junit test in springboot application , There are errors throw out when I do junit testcase on redissionclient, it seems the junit have shut down the process forciblly after testcase finished, but without shut down redissoncient gracefully, how to avoid the error in the scenario?

let me show some ERROR information as blow:

> //Error log after run testcase

> 2018-07-27 06:06:13.476 ERROR 108640 --- [isson-netty-1-7] o.redisson.client.handler.CommandsQueue  : Exception occured. Channel: [id: 0xd90b79b3, L:/127.0.0.1:64788 - R:127.0.0.1/127.0.0.1:6379]

> java.io.IOException: The remote host forced an existing connection to be closed.
> 	at sun.nio.ch.SocketDispatcher.read0(Native Method) ~[na:1.8.0_91]
> 	at sun.nio.ch.SocketDispatcher.read(SocketDispatcher.java:43) ~[na:1.8.0_91]
> 	at sun.nio.ch.IOUtil.readIntoNativeBuffer(IOUtil.java:223) ~[na:1.8.0_91]
> 	at sun.nio.ch.IOUtil.read(IOUtil.java:192) ~[na:1.8.0_91]
> 	at sun.nio.ch.SocketChannelImpl.read(SocketChannelImpl.java:380) ~[na:1.8.0_91]
> 	at io.netty.buffer.PooledUnsafeDirectByteBuf.setBytes(PooledUnsafeDirectByteBuf.java:288) ~[netty-buffer-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.buffer.AbstractByteBuf.writeBytes(AbstractByteBuf.java:1108) ~[netty-buffer-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.socket.nio.NioSocketChannel.doReadBytes(NioSocketChannel.java:345) ~[netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:148) ~[netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:645) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:580) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:497) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:459) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.util.concurrent.SingleThreadEventExecutor.run(SingleThreadEventExecutor.java:886) [netty-common-4.1.23.Final.jar:4.1.23.Final]
> 	at io.netty.util.concurrent.FastThreadLocalRunnable.run(FastThreadLocalRunnable.java:30) [netty-common-4.1.23.Final.jar:4.1.23.Final]
> 	at java.lang.Thread.run(Thread.java:745) [na:1.8.0_91]

<pre><code>
//redissonconfig
@Configuration
@ConfigurationProperties(prefix = "spring.redis")
public class RedissonConfig {

  public static final String REDIS_PLAIN = "redis://";
  public static final String REDIS_SSL = "redisson://";

  private String host = "localhost";

  private Integer port = 6379;

  @Bean(destroyMethod = "shutdown")
  @Qualifier("redisson")
  public RedissonClient redisson() {
    Config config = new Config();
    config.useSingleServer().setAddress(
        new StringBuilder().append(REDIS_PLAIN).append(host).append(":").append(port).toString()); 
    RedissonClient redisson = Redisson.create();
    return redisson;
  }
}

// the RMap junit test case on redisson
@RunWith(SpringRunner.class)
@SpringBootTest(classes = ApplicationTests.class)
public class RedissonTest {

  @Autowired
  RedissonClient redisson;

  @Test
  public void mapTest() throws InterruptedException {
    RMap<String, String> testMap = redisson.getMap("test");
    testMap.put("testkey", "value");
  }
}

//the springboot entrance ApplicationTests 

@SpringBootApplication
public class ApplicationTests {

  public static void main(String[] args) {
    SpringApplication.run(ApplicationTests.class, args);
  }
}

</code></pre>



please kindly have a check and advice, if have any question about the scenario, let me know;

Thanks