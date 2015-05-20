
## 1.3 快速上手
本教程假设你刚开始学习,没有任何经验,也没有Kafka或Zookeeper的资料。

* 第一步: 下载源码

  [下载](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.8.2.0/kafka_2.10-0.8.2.0.tgz)0.8.2.0发行版并解压。
```
> tar -xzf kafka_2.10-0.8.2.0.tgz
> cd kafka_2.10-0.8.2.0
```
* 第二步: 启动服务器
Kafka使用了ZooKeeper，因此如果你还没有准备它的话，需要首先启动一个ZooKeeper服务器。你可以使用Kafka封装的便捷脚本来获得一个单节点的ZooKeeper实例。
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

* 第三步: 创建Topic
让我们创建一个名为"test"的单分区和仅仅有一个副本的Topic:
```
> bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```
如果我们运行topic列表命令，我们马上就能看到这个Topic:
```
> bin/kafka-topics.sh --list --zookeeper localhost:2181
test
```
另外，代替手动创建主题，你还可以配置你的经纪人（broker）来自动创建一个不存在的Topic，这时一个不存在的Topic就被发布了。
Alternatively, instead of manually creating topics you can also configure your brokers to auto-create topics when a non-existent topic is published to.


## 1.4 生态系统

## 1.5 升级