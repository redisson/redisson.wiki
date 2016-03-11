Redis command|Redisson method
--- | ---
AUTH|Config.setPassword();
BITCOUNT|RBitSet.cardinality(), RBitSet.cardinalityAsync(), RBitSetReactive.cardinality()
BITOP|RBitSet.or(), RBitSet.orAsync(), RBitSetReactive.or();<br/>RBitSet.and(), RBitSet.andAsync(), RBitSetReactive.and();<br/>RBitSet.not();<br/>RBitSet.xor(), RBitSet.xorAsync(), RBitSetReactive.xor()
BITPOS|RBitSet.length(), RBitSet.lengthAsync(), RBitSetReactive.length()
BLPOP|RBlockingQueue.take(), RBlockingQueue.takeAsync(), RBlockingQueueReactive.take();<br/>RBlockingQueue.poll(), RBlockingQueue.pollAsync(), RBlockingQueueReactive.poll();<br/>RBlockingQueue.pollFromAny(), RBlockingQueue.pollFromAnyAsync(), RBlockingQueueReactive.pollFromAny();
BRPOP|RBlockingDeque.takeLast(), RBlockingDeque.takeLastAsync(), RBlockingDequeReactive.takeLast();
BRPOPLPUSH|RBlockingQueue.pollLastAndOfferFirstTo(), RBlockingQueue.pollLastAndOfferFirstToAsync(), RBlockingQueueReactive.pollLastAndOfferFirstTo();
CLIENT SETNAME|Config.setClientName();
CLUSTER INFO|ClusterNode.info();
CLUSTER KEYSLOT|RKeys.getSlot(), RKeys.getSlotAsync(), RKeysReactive.getSlot();
CLUSTER NODES|Used in ClusterConnectionManager
DBSIZE|RKeys.count(), RKeys.countAsync(), RKeysReactive.count();
DECR|RAtomicLong.decrementAndGet(), RAtomicLong.decrementAndGetAsync(), RAtomicLongReactive.decrementAndGetAsync();
DEL|RObject.delete(), RObject.deleteAsync(), RObjectReactive.delete();<br/>RKeys.delete(), RKeys.deleteAsync();
EVAL|RScript.eval(), RScript.evalAsync(), RScriptReactive.eval();
EVALSHA|RScript.evalSha(), RScript.evalShaAsync(), RScriptReactive.evalSha();
EXISTS|RObject.isExists(), RObject.isExistsAsync(), RObjectReactive.isExists();
FLUSHALL|RKeys.flushall(), RKeys.flushallAsync(), RKeysReactive.flushall();
FLUSHDB|RKeys.flushdb(), RKeys.flushdbAsync(), RKeysReactive.flushdb();
GET|RBucket.get(), RBucket.getAsync(), RBucketReactive.get();
GETBIT|RBitSet.get(), RBitSet.getAsync(), RBitSetReactive.get();
GETSET|RBucket.getAndSet(), RBucket.getAndSetAsync(), RBucketReactive.getAndSet();<br/>RAtomicLong.getAndSet(), RAtomicLong.getAndSetAsync(), RAtomicLongReactive.getAndSet();<br/>RAtomicDouble.getAndSet(), RAtomicDouble.getAndSetAsync(), RAtomicDoubleReactive.getAndSet();
HDEL|RMap.fastRemove(), RMap.fastRemoveAsync(), RMapReactive.fastRemove();
HEXISTS|RMap.containsKey(), RMap.containsKeyAsync(), RMapReactive.containsKey();
HGET|RMap.get(), RMap.getAsync(), RMapReactive.get();
HGETALL|RMap.readAllEntrySet(), RMap.readAllEntrySetAsync(), RMapReactive.readAllEntrySet();
HINCRBY|RMap.addAndGet(), RMap.addAndGetAsync(), RMapReactive.addAndGet();
HINCRBYFLOAT|RMap.addAndGet(), RMap.addAndGetAsync(), RMapReactive.addAndGet();
HKEYS|RMap.readAllKeySet(), RMap.readAllKeySetAsync(), RMapReactive.readAllKeySet();
HLEN|RMap.size(), RMap.sizeAsync(), RMapReactive.size();
HMGET|RMap.getAll(), RMap.getAllAsync(), RMapReactive.getAll();
HMSET|RMap.putAll(), RMap.putAllAsync(), RMapReactive.putAll();
HSET|RMap.put(), RMap.putAsync(), RMapReactive.put();
HSETNX|RMap.fastPutIfAbsent(), RMap.fastPutIfAbsentAsync, RMapReactive.fastPutIfAbsent();
HVALS|RMap.readAllValues(), RMap.readAllValuesAsync(), RMapReactive.readAllValues();
INCR|RAtomicLong.incrementAndGet(), RAtomicLong.incrementAndGetAsync(), RAtomicLongReactive.incrementAndGet();
INCRBY|RAtomicLong.addAndGet(), RAtomicLong.addAndGetAsync(), RAtomicLongReactive.addAndGet();
KEYS|RKeys.findKeysByPattern(), RKeys.findKeysByPatternAsync(), RKeysReactive.findKeysByPattern();<br/>RedissonClient.findBuckets();
LINDEX|RList.get(), RList.getAsync(), RListReactive.get();
LLEN|RList.size(), RList.sizeAsync(), RListReactive.Size();
LPOP|RQueue.poll(), RQueue.pollAsync(), RQueueReactive.poll();
LPUSH|RDeque.addFirst(), RDeque.addFirstAsync();<br/> RDequeReactive.addFirst(), RDeque.offerFirst(), RDeque.offerFirstAsync(), RDequeReactive.offerFirst();
LRANGE|RList.readAll(), RList.readAllAsync(), RListReactive.readAll();
LREM|RList.remove(), RList.removeAsync(), RListReactive.remove();<br/>RDeque.removeFirstOccurrence(), RDeque.removeFirstOccurrenceAsync(), RDequeReactive.removeFirstOccurrence();<br/>RDeque.removeLastOccurrence(), RDeque.removeLastOccurrenceAsync(), RDequeReactive.removeLastOccurrence();
LSET|RList.fastSet(), RList.fastSetAsync(), RListReactive.fastSet();
LTRIM|RList.trim(), RList.trimAsync(), RListReactive.trim();
MGET|RedissonClient.loadBucketValues();
MIGRATE|RObject.migrate(), RObject.migrateAsync();
MOVE|RObject.move(), RObject.moveAsync();
MSET|RedissonClient.saveBuckets();
PERSIST|RExpirable.clearExpire(), RExpirable.clearExpireAsync(), RExpirableReactive.clearExpire();
PEXPIRE|RExpirable.expire(), RExpirable.expireAsync(), RExpirableReactive.expire();
PEXPIREAT|RExpirable.expireAt(), RExpirable.expireAtAsync(), RExpirableReactive.expireAt();
PFADD|RHyperLogLog.add(), RHyperLogLog.addAsync(), RHyperLogLogReactive.add();<br/>RHyperLogLog.addAll(), RHyperLogLog.addAllAsync(), RHyperLogLogReactive.addAll();
PFCOUNT|RHyperLogLog.count(), RHyperLogLog.countAsync(), RHyperLogLogReactive.count();<br/>RHyperLogLog.countWith(), RHyperLogLog.countWithAsync(), RHyperLogLogReactive.countWith();
PFMERGE|RHyperLogLog.mergeWith(), RHyperLogLog.mergeWithAsync(), RHyperLogLogReactive.mergeWith();
PING|Node.ping(); NodesGroup.pingAll();
PSUBSCRIBE|RPatternTopic.addListener();
PTTL|RExpirable.remainTimeToLive(), RExpirable.remainTimeToLiveAsync(), RExpirableReactive.remainTimeToLive();
PUBLISH|RTopic.publish
PUNSUBSCRIBE|RPatternTopic.removeListener();

Work in progress...