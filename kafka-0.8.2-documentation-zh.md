# Kafka 0.8.2官方文档中文版

## 1 入门

### 1.1 引言
Kafka是一个分布式的、带分片（partitioned）和副本（replicated）机制的提交日志（commit log）服务。它提供的是消息系统（messaging system）的功能，但设计是独特的。

这都意味着什么呢？

首先让我们回顾一些消息机制（messaging）的基本术语：

* Kafka将消息流（feeds of messages）按类别（category）进行组织，这些类别被称作**topic**
* 往Kafka的topic发布消息的进程，我们称之为**producer**
* 订阅了topic并处理被发布的消息流的进程，我们称之为**consumer**
* Kafka以集群方式运行，由一个或多个服务器组成，每个服务器被称为**broker**

所以，从高层来看，producer通过网络发送消息给Kafka集群，而Kafka集群则将消息提供给consumer，如下图所示：

![producer and consumer](http://kafka.apache.org/images/producer_consumer.png)

客户端和服务器之间的通信，使用一种简单的、高性能的、语言中立的TCP协议。我们（译者注：指官方）提供了Kafka的Java客户端，不过存在许多语言的客户端（译者注：详见[这里](https://cwiki.apache.org/confluence/display/KAFKA/Clients)）。

#### Topic和日志
让我们首先深入到Kafka提供的高层抽象 - topic。

一个topic是所发布消息的类别或者消息流名称。对于每个topic，Kafka集群维护一个经过分片的日志，就像这样：

![log anatomy](http://kafka.apache.org/images/log_anatomy.png)

每个分片是一个有序的、不可变的消息序列，并且不断追加（append）消息，所以本质上也就是一个提交日志（commit log）。

### 1.2 用例

### 1.3 快速上手

### 1.4 生态系统

### 1.5 升级

## 2. API

### 2.1 Producer API

### 2.2 高层Consumer API

### 2.3 简单Consumer API

### 2.4 Kafka Hadoop Comsumer API

## 3.配置

### 3.1 Broker配置

### 3.2 Consumer配置

### 3.3 Producer配置

### 3.4 新Producer配置

## 4. 设计

### 4.1 动机

### 4.2 持久化

### 4.3 效率

### 4.4 Producer

### 4.5 Consumer

### 4.6 消息传递语义（Message Delivery Semantics）

### 4.7 副本（Replication）

### 4.8 日志压紧（Compaction）

## 5. 实现

### 5.1 API设计

### 5.2 网络层

### 5.3 消息

### 5.4 消息格式

### 5.5 日志

### 5.6 分布

## 6. 运营

### 6.1 Kafka的基本运营

### 6.2 数据中心

### 6.3 重要的配置

### 6.4 Java版本

### 6.5 硬件和操作系统

### 6.6 监控

### 6.7 ZooKeeper
