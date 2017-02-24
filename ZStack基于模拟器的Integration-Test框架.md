## 前言

作为产品型的IaaS项目，ZStack非常重视测试，我们要求每个功能、用户场景都有对应的测试用例覆盖。ZStack的测试有多种维度，本文介绍后端Java开发人员使用的基于模拟器的Integration Test框架。

ZStack的运行过程中，实际上是管理节点进程(Java编写)通过HTTP PRC调用控制部署在数据中心各物理设备上的Agent（Python或Golang编写），如下图：

![](https://raw.githubusercontent.com/zxwing/wiki/master/zstack/ZStack%E5%9F%BA%E4%BA%8E%E6%A8%A1%E6%8B%9F%E5%99%A8%E7%9A%84Integration-Test%E6%A1%86%E6%9E%B6/agent.png)

在Integreation Test中，我们用模拟器（通过内嵌的Jetty Server）实现所有Agent HTTP RPC接口，每个用例的JVM进程就是一个自包含的ZStack环境，如图：

![](https://raw.githubusercontent.com/zxwing/wiki/master/zstack/ZStack%E5%9F%BA%E4%BA%8E%E6%A8%A1%E6%8B%9F%E5%99%A8%E7%9A%84Integration-Test%E6%A1%86%E6%9E%B6/simulator.png)



