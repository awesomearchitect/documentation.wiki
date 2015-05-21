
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

#### 第五步:启动一个消费者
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
到目前为止我们反对运行一个单一的broker，那没有什么乐趣。对于Kafka，一个单一的broker只是仅有1个节点的集群，与其他有多个broker的集群相比没有什么变化。仅仅是为了感受它，让我们扩大我们的集群到三个节点（仍然是我们本地机器）。

首先，我们为每个broker创建一个配置文件：

```
> cp config/server.properties config/server-1.properties 
> cp config/server.properties config/server-2.properties
```

现在编辑这些新建文件并这是下面的配置信息：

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


## 1.4 生态系统

## 1.5 升级