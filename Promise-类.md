## 简介

该类是一个泛型类，其泛型参数表示其接受的结果类型。它是 [Promise/A+](https://promisesaplus.com/)([中文版](http://www.ituring.com.cn/article/66566)) 规范的一个实现，不过也有略微不同之处：

在 [Promise/A+](https://promisesaplus.com/) 规范中，`then` 方法的 `onFulfilled` 和 `onRejected` 回调方法是异步执行的，且在 `then` 方法被调用的那一轮事件循环之后的新执行栈中执行。而在 Hprose for Java 的实现中，为了减少线程切换引起的不必要的性能损失，这部分并未严格遵守该规范。当执行 `then` 方法时，如果任务尚未完成，`onFulfilled` 和 `onRejected` 回调方法会在结束任务的线程中执行，如果任务已完成，则在执行 `then` 方法时，立即执行。

除了规范中的 `then` 方法以外，`Promise` 类还提供了许多方法，下面将详细介绍。

* [[创建 Promise 对象]]
  * [[使用 Promise 构造器|创建 Promise 对象#使用 promise 构造器]]
  * [[使用 Promise 上的工厂方法|创建 Promise 对象#使用 Promise 上的工厂方法]]