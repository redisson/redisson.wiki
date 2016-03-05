Redis command|Redisson method
--- | ---
AUTH|Redisson authenticates each connection automatically 
BITCOUNT|RBitSet.cardinality(), RBitSet.cardinalityAsync(), RBitSetReactive.cardinality()
BITOP|RBitSet.or(), RBitSet.orAsync(), RBitSetReactive.or();<br/>RBitSet.and(), RBitSet.andAsync(), RBitSetReactive.and();<br/>RBitSet.not();<br/>RBitSet.xor(), RBitSet.xorAsync(), RBitSetReactive.xor()
BITPOS|RBitSet.length(), RBitSet.lengthAsync(), RBitSetReactive.length()
BLPOP|RBlockingQueue.take(), RBlockingQueue.takeAsync(), RBlockingQueueReactive.take();<br/>RBlockingQueue.poll(), RBlockingQueue.pollAsync(), RBlockingQueueReactive.poll();<br/>RBlockingQueue.pollFromAny(), RBlockingQueue.pollFromAnyAsync(), RBlockingQueueReactive.pollFromAny();
BRPOP|RBlockingQueue.takeLast(), RBlockingQueue.takeLastAsync(), RBlockingQueueReactive.takeLast();