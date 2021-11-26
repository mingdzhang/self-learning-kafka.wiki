Welcome to the self-learning-kafka wiki!

Kafka version: 2.11-2.4.0

一种高吞吐量的分布式发布订阅消息系统

编码语言: Java 73.6%, Scala 23.1%

Kafka构建在Zookeeper同步服务之上, 消息保留在磁盘上, 并在集群内复制以防止数据丢失.

主要应用场景:

指标分析 / 日志聚合解决方法 / 流式处理

定义:

Broker: 集群中包含一个或多个服务实例, 这种服务实例被称为Broker

Producer: 消息生产者, 负责发布消息到Kafka的Broker中

Consumer: 消息消费者, 从Kafka的Broker中读取消息的客户端

Consumer Group: 消费组, 每个Consumer属于特定的Consumer Group

Topic: 每条发布到Kafka集群的消息都有一个类别, 这个类别就叫做Topic

Partition: 物理概念的分区, 每个Topic包含一个或多个Partition, 可以提高并发能力

Offset: 消费者消费的位置信息, 监控数据消费到什么位置, 当消费者挂掉再重新恢复的时候, 可以从消费位置继续消费

Replica: 副本, 为实现备份的功能, 保证集群中的某个节点发生故障时, 该节点上的partition数据不丢失, 且Kafka仍然能够继续工作, Kafka提供了副本机制

Leader: 每个分区多个副本的"主"副本, 生产者发送数据的对象, 以及消费者消费数据的对象都是leader

Follower: 每个分区多个副本的"从"副本, 实时从leader中同步数据, 保持和leader数据的同步. leader发生故障时, 某个follower会成为新的leader


