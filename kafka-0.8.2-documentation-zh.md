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
