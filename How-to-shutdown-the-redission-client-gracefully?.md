when I run junit test in springboot application , There are errors throw out when I do junit testcase on redissionclient, it seems the junit have shut down the process forciblly after testcase finished, but without shut down redissoncient gracefully, how to avoid the error in the scenario?

let me show some ERROR information as blow:

> //Error log after run testcase
> 2018-07-27 05:04:08.576 ERROR 106556 — [isson-netty-1-5] o.redisson.client.handler.CommandsQueue : Exception occured. Channel: [id: 0x0d395d5a, L:/127.0.0.1:56499 - R:127.0.0.1/127.0.0.1:6379]
> java.io.IOException: The remote host forced an existing connection to be closed.
> at sun.nio.ch.SocketDispatcher.read0(Native Method) ~[na:1.8.0_91]
> at sun.nio.ch.SocketDispatcher.read(SocketDispatcher.java:43) ~[na:1.8.0_91]
> at sun.nio.ch.IOUtil.readIntoNativeBuffer(IOUtil.java:223) ~[na:1.8.0_91]
> at sun.nio.ch.IOUtil.read(IOUtil.java:192) ~[na:1.8.0_91]
> at sun.nio.ch.SocketChannelImpl.read(SocketChannelImpl.java:380) ~[na:1.8.0_91]
> at io.netty.buffer.PooledUnsafeDirectByteBuf.setBytes(PooledUnsafeDirectByteBuf.java:288) ~[netty-buffer-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.buffer.AbstractByteBuf.writeBytes(AbstractByteBuf.java:1108) ~[netty-buffer-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.socket.nio.NioSocketChannel.doReadBytes(NioSocketChannel.java:345) ~[netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:148) ~[netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:645) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:580) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:497) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:459) [netty-transport-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:886) [netty-common-4.1.23.Final.jar:4.1.23.Final]
> at io.netty.util.concurrent.FastThreadLocalRunnable.run(FastThreadLocalRunnable.java:30) [netty-common-4.1.23.Final.jar:4.1.23.Final]
> at java.lang.Thread.run(Thread.java:745) [na:1.8.0_91]
> 2018-07-27 05:04:08.576 ERROR 106556 — [isson-netty-1-6] o.redisson.client.handler.CommandsQueue : Exception occured. Channel: [id: 0xb9efe810, L:/127.0.0.1:56487 - R:127.0.0.1/127.0.0.1:6379]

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




// the junit test case on redislock


@Slf4j
@RunWith(SpringRunner.class)
@SpringBootTest(classes = ApplicationTests.class)
// @EnableAutoConfiguration
public class RedisLockTest {

  Integer count = 0;

  @Autowired
  RedisLock redisLock;

  Boolean lockFlag = true;

  Boolean shareLockNameFlag = false;

  @Test
  public void concurrentWithoutLock() throws InterruptedException {
    lockFlag = false;
    int concurrentSize = 500;
    lockTest(concurrentSize);
    Assert.isTrue(count.equals(concurrentSize), "count should equal concurrentSize without lock");
  }
private void lockTest(int size) throws InterruptedException {
    // int size = 500;
    CountDownLatch cdl = new CountDownLatch(1);
    for (int i = 0; i < size; i++) {
      String threadname = "thread" + i;
      Thread thread = new Thread(new Runnable() {

        @Override
        public void run() {
          try {
            cdl.await();
          } catch (InterruptedException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
          }
          if (lockFlag) {
            addCountInMultipleThreadWithLock(threadname);
          } else {
            addCountInMultipleThreadWithOutLock();
          }
        }
      }, threadname);
      thread.start();
    }
    cdl.countDown();
    Thread.sleep(2000);
    log.info("after sleep 2 seconds count is " + count);
  }

 private Integer addCountInMultipleThreadWithLock(String threadname) {
    if (shareLockNameFlag) {
      redisLock.lock();
      // the count will be progressive increase with lock
      log.info("current count is " + count);
      this.count++;
      redisLock.unlock();
    } else {
      // create the lock by thread name; different thread name will use different lock here
      redisLock.getLock(threadname).lock();
      // the count will be progressive increase with lock
      log.info("current count is " + count);
      this.count++;
      redisLock.getLock(threadname).unlock();
    }
    return count;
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