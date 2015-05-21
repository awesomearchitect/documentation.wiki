
## 1.3 快速上手
本教程假设你刚开始学习,没有任何经验,也没有Kafka或Zookeeper的资料。

#### 第一步: 下载源码

[下载](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.8.2.0/kafka_2.10-0.8.2.0.tgz)0.8.2.0发行版并解压。
```
> tar -xzf kafka_2.10-0.8.2.0.tgz
> cd kafka_2.10-0.8.2.0
```
#### 第二步: 启动服务器
Kafka使用了ZooKeeper，因此如果你还没有准备它的话，需要首先启动一个ZooKeeper服务器。你可以使用跟Kafka封装在一起的方便的
脚本来获得一个单节点的ZooKeeper实例。
```
> bin/zookeeper-server-start.sh config/zookeeper.properties
[2013-04-22 15:01:37,495] INFO Reading configuration from: config/zookeeper.properties (org.apache.zookeeper.server.quorum.QuorumPeerConfig)
...
```
现在启动Kafka服务器：
```
> bin/kafka-server-start.sh config/server.properties
[2013-04-22 15:01:47,028] INFO Verifying properties (kafka.utils.VerifiableProperties)
[2013-04-22 15:01:47,051] INFO Property socket.send.buffer.bytes is overridden to 1048576 (kafka.utils.VerifiableProperties)
...
```

#### 第三步: 创建Topic
让我们创建一个名为"test"的单分区和仅仅有一个副本的Topic:
```
> bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```
如果我们运行topic列表命令，我们马上就能看到这个Topic:
```
> bin/kafka-topics.sh --list --zookeeper localhost:2181
test
```
另外，当一个不存在的Topic被发布的时候，你还可以配置你的经纪人（brokers）来自动创建一个不存在的Topic。

#### 第四步：发送一些消息
Kafka用命令行客户端作为输入，从一个文件或标准输入，并发送消息到Kafka集群。默认情况下,每一行将作为一个单独的消息被发送。
运行生产者,然后输入几条消息到控制台发送到服务器。

```
> bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test 
This is a message
This is another message
```

#### 第五步:启动一个Consumer
Kafka也有一个命令行消费者，它将消息转储到标准输出。

```
> bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic test --from-beginning
This is a message
This is another message
```

如果你在一个不同的终端运行上面的命令,那么你现在应该可以输入消息生产者终端和看到他们出现在消费者终端。
所有的命令行工具都有附加选项,不使用任何参数运行命令将显示使用信息记录他们的更多细节。

#### 第六步：配置一个多broker集群
So far we have been running against a single broker, but that's no fun. For Kafka, a single broker is just a cluster of size one, so nothing much changes other than starting a few more broker instances. But just to get feel for it, let's expand our cluster to three nodes (still all on our local machine).
到目前为止我们反对运行一个单一的broker，那没有什么乐趣。对于Kafka，一个单一的broker只是仅有1个节点的集群，与其他有多个broker的集群相比没有什么变化。但为了感受它，让我们扩大我们的集群到三个节点（仍然运行在我们本地机器上）。

首先，我们为每个broker创建一个配置文件：

```
> cp config/server.properties config/server-1.properties 
> cp config/server.properties config/server-2.properties
```

现在按下面的配置信息编辑这些文件：

```
config/server-1.properties:
    broker.id=1
    port=9093
    log.dir=/tmp/kafka-logs-1
 
config/server-2.properties:
    broker.id=2
    port=9094
    log.dir=/tmp/kafka-logs-2
```
broker.id属性在集群中各节点是唯一的和永久的标识。
We have to override the port and log directory only because we are running these all on the same machine and we want to keep the brokers from all trying to register on the same port or overwrite each others data.
我们必须重写端口和日志目录，只是因为我们在相同的机器上运行它们，我们想要保持所有试图通过相同的端口注册或者覆盖彼此数据的这些brokers。

我们之前已经启动了Zookeeper和我们的单节点，因此我们之需要启动这两个新节点：
```
> bin/kafka-server-start.sh config/server-1.properties &
...
> bin/kafka-server-start.sh config/server-2.properties &
...
```
现在创建一个有三个副本的新的Topic：
```
> bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic my-replicated-topic
```
好，现在我们有一个集群，我们怎么能知道哪个broker在做什么？可以运行“describe topics”命令看一下：
```
> bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic
Topic:my-replicated-topic	PartitionCount:1	ReplicationFactor:3	Configs:
	Topic: my-replicated-topic	Partition: 0	Leader: 1	Replicas: 1,2,0	Isr: 1,2,0
```
这是一个Topic说明的输出。第一行给出所有分区的一个概要，每一行提供了有关一个分区的信息。既然我们对这个Topic只有一个分区那么就只有一行。
```
"leader" is the node responsible for all reads and writes for the given partition. Each node will be the leader for a randomly selected portion of the partitions.
"replicas" is the list of nodes that replicate the log for this partition regardless of whether they are the leader or even if they are currently alive.
"isr" is the set of "in-sync" replicas. This is the subset of the replicas list that is currently alive and caught-up to the leader.
```

请注意，在我的例子中，节点1为Topic的唯一分区的leader。
我们可以在原来创建的Topic上运行相同的命令：
```
> bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic test
Topic:test	PartitionCount:1	ReplicationFactor:1	Configs:
	Topic: test	Partition: 0	Leader: 0	Replicas: 0	Isr: 0
```
因此那没有什么惊喜-原来的Topic没有副本，在服务器0上，当我们创建它时，它仅仅是我们集群中的服务器。
让我们发布一些消息到我们的新的Topic：
```
> bin/kafka-console-producer.sh --broker-list localhost:9092 --topic my-replicated-topic
...
my test message 1
my test message 2
^C
```
现在让我们消费这些消息：
```
> bin/kafka-console-consumer.sh --zookeeper localhost:2181 --from-beginning --topic my-replicated-topic
...
my test message 1
my test message 2
^C
```
现在让我们测试容错。Broker 1担当leader的角色，让我们杀了它：
```
> ps | grep server-1.properties
7564 ttys002    0:15.91 /System/Library/Frameworks/JavaVM.framework/Versions/1.6/Home/bin/java...
> kill -9 7564
```
领导者被换成了从节点中的一个，并且节点1不再同步副本集：
```
> bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic
Topic:my-replicated-topic	PartitionCount:1	ReplicationFactor:3	Configs:
	Topic: my-replicated-topic	Partition: 0	Leader: 2	Replicas: 1,2,0	Isr: 2,0
```
但消息仍然可以被消费的，即使原来写入的leader已经宕掉：
```
> bin/kafka-console-consumer.sh --zookeeper localhost:2181 --from-beginning --topic my-replicated-topic
...
my test message 1
my test message 2
^C
```

## 1.4 生态系统
有太多的工具，它们整合了Kafka以外的主要分布。生态系统的页面列出了很多，包括数据流处理系统，Hadoop的集成，监控，和部署工具。

## 1.5 升级
The upgrade can be done one broker at a time by simply bringing it down, updating the code, and restarting it.
* **从0.8.1升级到 0.8.2.0**

0.8.2.0完全兼容0.8.1，升级能够通过简单的替换操作（bringing it down）依次完成一个broker，更新代码，并重新启动它。
* **从0.8.0升级到 0.8.1**

0.8.1版本完全兼容0.8。升级能够通过简单的替换操作（bringing it down）依次完成一个broker，更新代码，并重新启动它。
* **从0.7升级**

在0.8版本中添加了副本，也是我们第一个向后兼容的版本：API做了重大的改变，ZooKeeper的数据结构，协议，和配置。从0.7升级到0.8.x 需要迁移的专用工具。这种迁移可以做到不停机。