Welcome to the self-learning-kafka wiki!

Kafka version: 2.11-2.4.0

一种高吞吐量的分布式发布订阅消息系统

编码语言: Java 73.6%, Scala 23.1%

Kafka构建在Zookeeper同步服务之上, 消息保留在磁盘上, 并在集群内复制以防止数据丢失.

主要应用场景:

指标分析 / 日志聚合解决方法 / 流式处理

架构图:

![](https://img-blog.csdnimg.cn/2020080814305097.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzQxMTA2ODQ0,size_16,color_FFFFFF,t_70)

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


***

> kafka consumer, producer, broker 分别怎么保证数据不丢失?

**_producer端:_**

**1 ack的配置策略**

_acks = 0_

生产者发送消息后不需要等待服务端消息, 不管消息是否发送成功, 只是把消息发送到了SocketBuffer中, 而SocketBuffer什么时候被提交到broker端并不关心, 它不担保broker是否收到消息, 这样的配置retry也不起作用, 因为producer不知道是否发生了错误. 该配置可以用于收集允许一定丢失的某一项日志.

_acks = 1_

生产者发送消息后, 只要分区的leader副本成功写入消息, 那么它就会收到来自服务端的成功响应. 其实就是消息只发给了leader, leader收到消息后就返回ack到producer端. 如果消息无法写入leader时(选举或宕机等情况), 生产者会收到一个错误的响应, 为了避免消息丢失, 生产者可以选择重发消息. 如果消息写入成功, 在被其他副本同步数据时leader崩溃, 那么此条消息还是会丢失, 因为新选举的leader没有收到这条消息, ack设置为1是消息可靠性和吞吐量折中的方案.

_acks = all / acks = -1_

生产者在发送消息之后, 需要等待ISR(In-Sync Replicas)中所有副本都成功写入消息之后才能够收到来自服务端的成功响应, 在配置环境相同的情况下, 这种配置可以打到最强的可靠性. 即leader向follower同步完数据之后, 也就是所有broker全部保存完这条数据后, 才会发送成功响应.

**2 retries的配置策略**

kafka错误分为两种, 一种是可恢复的, 另一种是不可恢复的.

可恢复的错误: 如果遇到leader的选举 网络的抖动等异常, 配置retries > 0, 可以进行重试操作, 等到leader选举完后 网络稳定后, 异常就会消失, 错误就可以恢复, 数据再次重发时就会正常发送到broker端, 需要注意retries之间的时间间隔, 确保重试时可恢复行错误都已经恢复.

不可恢复的错误: 错过了发送消息的最大值(max.request.size)时, 这种错误是不可恢复的, 如果不做处理, 数据就会丢失, 在发生异常时应将消息写入DB或者缓存文件中, 等错误修复后, 再将这些数据发送到broker端.

**_consumer端:_**

**enable.auto.commit配置策略**

默认开启, 表示开启指定时间间隔auto.commit.interval.ms(默认5s)自动提交消费位移的功能.

_enable.auto.commit = true_

consumer端自动提交offset, 当pull 30条数据, 而在处理20条数据时自动提交offset, 但在处理21条时出现了异常, 再次pull数据时, 由于之前提交的offset是30, 那21-30条的数据发生了丢失.

_enable.auto.commit = false_

consumer端手动提交offset, 可以处理一条提交一条, 也可以批处理, 将offset提交操作放在finally里执行, 确保offset的准确性.

**_broker端:_**

_replication-factor 3_ 在创建topic的时候可以指定创建副本的个数, 提高kafka的可用性, 允许n-1台broker挂掉.

_min_insunc.replicas 2_ 分区ISR队列集合中有多少个副本, 默认是1.

_unclean.leader.election.enable_ 是否允许ISR队列中选举leader副本, 默认值为false, 如果是true可能造成数据丢失.












