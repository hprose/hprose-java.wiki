# Promise 类

## 简介

该类是一个泛型类，其泛型参数表示其接受的结果类型。它是 [Promise/A+](https://promisesaplus.com/)([中文版](http://www.ituring.com.cn/article/66566)) 规范的一个实现，不过也有略微不同之处：

在 [Promise/A+](https://promisesaplus.com/) 规范中，`then` 方法的 `onFulfilled` 和 `onRejected` 回调方法是异步执行的，且在 `then` 方法被调用的那一轮事件循环之后的新执行栈中执行。而在 Hprose for Java 的实现中，为了减少线程切换引起的不必要的性能损失，这部分并未严格遵守该规范。当执行 `then` 方法时，如果任务尚未完成，`onFulfilled` 和 `onRejected` 回调方法会在结束任务的线程中执行，如果任务已完成，则在执行 `then` 方法时，立即执行。

除了规范中的 `then` 方法以外，`Promise` 类还提供了许多方法，下面将详细介绍。

## 创建 Promise 对象

hprose 中提供了多种方法来创建 `Promise` 对象。除了可以使用构造器创建之外，还可以通过一些 `Promise` 类上的静态方法来创建。

### 使用 Promise 构造器

#### 创建一个待定（pending）状态 promise 对象

```java
Promise<T> promise = new Promise<T>();
```

无参构造函数创建一个结果待定的 `Promise` 对象，其泛型参数表示其能够接受的结果类型，其泛型参数可以省略。可以将来通过 `resolve` 方法来设定其成功值，或通过 `reject` 方法来设定其失败原因。

#### 创建一个成功（fulfilled）状态的 promise 对象

```java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Promise;
import java.util.concurrent.Callable;

public class Exam1 {
    public static void main(String[] args) {
        Promise<String> promise = new Promise<String>(new Callable<String>() {
            public String call() throws Exception {
                return "hprose";
            }
        });
        promise.then(new Action<String>() {
            public void call(String value) throws Throwable {
                System.out.println(value);
            }
        });
    }
}
```

该 `promise` 对象中已经包含了成功值，可以使用 `then` 方法来得到它。运行结果为：

>
```
hprose
```
>

该代码在 Java 8 下，可以简写为：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam1 {
    public static void main(String[] args) {
        Promise<String> promise = new Promise<>(() -> "hprose");
        promise.then((String value) -> System.out.println(value));
    }
}
```

#### 创建一个失败（rejected）状态的 promise 对象

```Java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Promise;
import java.util.concurrent.Callable;

public class Exam2 {
    public static void main(String[] args) {
        Promise<?> promise = new Promise(new Callable() {
            public Object call() throws Exception {
                throw new Exception("hprose");
            }
        });
        promise.catchError(new Action<Throwable>() {
            public void call(Throwable value) throws Throwable {
                System.out.println(value);
            }
        });
    }
}
```

该 `promise` 对象中已经包含了失败值，可以使用 `catchError` 方法来得到它。该程序运行结果为：

>
```
java.lang.Exception: hprose
```
>

该代码在 Java 8 下，可以简写为：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam2 {
    public static void main(String[] args) {
        Promise<?> promise = new Promise(() -> {
            throw new Exception("hprose");
        });
        promise.catchError((Throwable value) -> {
            System.out.println(value);
        });
    }
}
```

#### 通过 executor 回调来创建 promise 对象

```java
new Promise(executor);
new Promise((Resolver resolver, Rejector rejector) -> { ... });
```

`executor` 是一个 `Executor` 接口的实现，它只有一个 `exec` 方法，该方法有两个参数：

* `Resolver resolver`: 当接受结果时，调用该对象上的 resolve 方法。
* `Rejector rejector`: 当拒绝结果时，调用该对象上的 rejector 方法。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Executor;
import hprose.util.concurrent.Promise;
import hprose.util.concurrent.Rejector;
import hprose.util.concurrent.Resolver;

public class Exam3 {
    public static void main(String[] args) {
        Promise<Integer> promise = new Promise<Integer>(new Executor() {
            @Override
            public void exec(Resolver resolver, Rejector rejector) {
                resolver.resolve(100);
            }
        });
        promise.then(new Action<Integer>() {
            public void call(Integer value) throws Throwable {
                System.out.println(value);
            }
        });
    }
}
```

该程序运行结果为：

>
```
100
```
>

该代码在 Java 8 下，可以简写为：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;
import hprose.util.concurrent.Rejector;
import hprose.util.concurrent.Resolver;

public class Exam3 {
    public static void main(String[] args) {
        Promise<Integer> promise = new Promise<>((Resolver resolver, Rejector rejector) -> {
            resolver.resolve(100);
        });
        promise.then((Integer value) -> {
            System.out.println(value);
        });
    }
}
```