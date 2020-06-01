Lettuce是可伸缩的线程安全Redis客户端，提供[同步](Basic-usage)， [异步](Asynchronous-API)和[反应式](Reactive-API-%284.0%29) API。如果多个线程避免阻塞和事务操作（例如`BLPOP`和 `MULTI`/），则可以共享一个连接`EXEC`。出色的[netty](https://github.com/netty/netty) NIO框架可有效管理多个连接。包括对高级Redis功能的支持，例如Sentinel，Cluster和Redis数据模型。

### [](#so-why-lettuce)那么，为什么要lettuce呢？

Lettuce [最初](https://github.com/wg/lettuce)由Will Glozer编写为可伸缩且线程安全的Java Redis客户端。它是提供最大Redis命令覆盖率的最先进的客户端，但维护工作于2013年中期停止。

它始于我从事的项目。我必须集成Redis以便在集成测试期间收集日志。我尝试了几个可用的客户端。他们每个人都有不稳定的连接问题，库问题（与现有项目依赖项冲突的外部库）或不是最新的。我的环境中出现连接断开的情况；有时流量很大，有时连接空闲了几个小时。

根据我的研究，lettuce是其中最好的选择。Lettuce提供了异步处理功能。它可以重新连接不活动的连接。唯一的问题：它不是最新的，最新版本是一年前。我添加了包括Sentinel和群集支持在内的最新功能，并打开了请求请求，但是对将更改合并回Lettuce并没有真正的兴趣。经过一番争论之后，我决定发布我的lettuce fork。我对Lettuce的愿景是成为最好的Redis客户。