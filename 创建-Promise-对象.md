hprose 中提供了多种方法来创建 `Promise` 对象。除了可以使用构造器创建之外，还可以通过一些 `Promise` 类上的静态方法来创建。

# 使用 Promise 构造器

## 创建一个待定（pending）状态 promise 对象

```java
Promise<T> promise = new Promise<T>();
```

无参构造函数创建一个结果待定的 `Promise` 对象，其泛型参数表示其能够接受的结果类型，其泛型参数可以省略。可以将来通过 `resolve` 方法来设定其成功值，或通过 `reject` 方法来设定其失败原因。

## 创建一个成功（fulfilled）状态的 promise 对象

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

## 创建一个失败（rejected）状态的 promise 对象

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

## 通过 executor 回调来创建 promise 对象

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

#使用 Promise 上的工厂方法

`Promise` 上提供了 4 个工厂方法，它们分别是：

* `value`
* `error`
* `sync`
* `delayed`

## 创建一个成功（fulfilled）状态的 promise 对象

```Java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Promise;

public class Exam4 {
    public static void main(String[] args) {
        Promise<String> promise = (Promise<String>)Promise.value("hprose");
        promise.then(new Action<String>() {
            public void call(String value) throws Throwable {
                System.out.println(value);
            }
        });
    }
}
```

使用 `value` 来创建一个成功（fulfilled）状态的 `promise` 对象效果跟前面用 `Promise` 构造器创建的效果一样，但是写起来更加简单，不再需要把结果放入一个函数中作为返回值返回了。

该代码在 Java 8 下，可以简写为：

```java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam4 {
    public static void main(String[] args) {
        Promise<String> promise = (Promise<String>)Promise.value("hprose");
        promise.then((String value) -> {
            System.out.println(value);
        });
    }
}
```

## 创建一个失败（rejected）状态的 promise 对象

```Java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Promise;

public class Exam5 {
    public static void main(String[] args) {
        Promise<?> promise = Promise.error(new Exception("hprose"));
        promise.catchError(new Action<Throwable>() {
            public void call(Throwable value) throws Throwable {
                System.out.println(value);
            }
        });
    }
}
```

使用 `error`来创建一个失败（rejected）状态的 `promise` 对象效果跟前面用 `Promise` 构造器创建的效果也一样，但是写起来也更加简单，不再需要把失败原因放入一个函数中作为异常抛出了。

该代码在 Java 8 下，可以简写为：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam5 {
    public static void main(String[] args) {
        Promise<?> promise = Promise.error(new Exception("hprose"));
        promise.catchError((Throwable value) -> {
            System.out.println(value);
        });
    }
}
```

## 同步创建一个 promise 对象

`Promise` 上提供了一个：

```Java
Promise.sync(computation)
```

方法可以让我们同步的创建一个 `promise` 对象。

这里“同步”的意思是指 `computation` 的执行是同步执行的。而通过 `Promise` 构造器创建 `promise` 对象时，`computation` 是异步执行的。为了可以更好地理解这一点，我们来看一个具体的例子：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Action;
import hprose.util.concurrent.Promise;
import java.util.concurrent.Callable;

public class Exam6 {
    public static void async() {
        System.out.println("before Promise constructor");
        Promise<String> promise = new Promise<String>(new Callable<String>() {
            public String call() throws Exception {
                Thread.sleep(100);
                System.out.println("running Promise constructor");
                return "promise from Promise constructor";
            }
        });
        promise.then(new Action<String>() {
            public void call(String value) throws Throwable {
                System.out.println(value);
            }
        });
        System.out.println("after Promise constructor");
    }
    public static void sync() {
        System.out.println("before Promise.sync");
        Promise<String> promise = (Promise<String>)Promise.sync(new Callable<String>() {
            public String call() throws Exception {
                Thread.sleep(100);
                System.out.println("running Promise.sync");
                return "promise from Promise.sync";
            }
        });
        promise.then(new Action<String>() {
            public void call(String value) throws Throwable {
                System.out.println(value);
            }
        });
        System.out.println("after Promise.sync");
    }
    public static void main(String[] args) {
        async();
        sync();
    }
}
```

运行结果如下：

>
```
before Promise constructor
after Promise constructor
before Promise.sync
running Promise constructor
promise from Promise constructor
running Promise.sync
promise from Promise.sync
after Promise.sync
```
>

该代码在 Java 8 下，可以简写为：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam6 {
    public static void async() {
        System.out.println("before Promise constructor");
        Promise<String> promise = new Promise<>(() -> {
            Thread.sleep(100);
            System.out.println("running Promise constructor");
            return "promise from Promise constructor";
        });
        promise.then((String value) -> {
            System.out.println(value);
        });
        System.out.println("after Promise constructor");
    }
    public static void sync() {
        System.out.println("before Promise.sync");
        Promise<String> promise = (Promise<String>)Promise.sync(() -> {
            Thread.sleep(100);
            System.out.println("running Promise.sync");
            return "promise from Promise.sync";
        });
        promise.then((String value) -> {
            System.out.println(value);
        });
        System.out.println("after Promise.sync");
    }
    public static void main(String[] args) {
        async();
        sync();
    }
}
```

从结果我们可以看出，`Promise.sync` 方法中的 `computation` 是同步执行的，而 `Promise` 构造器中的 `computation` 是异步执行的。另外，我们还可以看出这里的 `then` 跟 JavaScript 的不一样，JavaScript 的 `then` 是异步的，而 Java 版本的 `then` 是同步的。

## 创建一个延迟 promise 对象

虽然通过 Promise 构造器来创建一个 promise 对象跟使用 Promise.sync 方法来比是异步的，但只是在执行顺序上能看出差别来，但是它并不会让你感到有明显的延时。如果你需要创建一个 promise 对象并且延迟一段时间后再执行 computation 函数，那么你可以使用

```Java
Promise.delayed(long duration, TimeUnit timeunit, final Object value)
Promise.delayed(long duration, final Object value)
```

方法。

`delayed` 方法的第一个参数 `duration` 是一个延时时长，第二个参数 `timeunit` 是延时单位，如果省略默认为毫秒。最后一个参数 `value` 既可以是一个 `Callable` 的回调，也可以是一个其它类型的值（包括 `promise` 对象）。当 `value` 不是函数时，在延时之后，直接将 `value` 设置为 `promise` 对象的值。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam7 {
    public static void normal() {
        System.out.println(System.currentTimeMillis() + ": before Promise constructor");
        Promise<String> promise = new Promise<>(() -> {
            System.out.println(System.currentTimeMillis() + ": running Promise constructor");
            return "promise from Promise constructor";
        });
        promise.then((String value) -> {
            System.out.println(System.currentTimeMillis() + ": " + value);
        });
        System.out.println(System.currentTimeMillis() + ": after Promise constructor");
    }
    public static void delayed() {
        System.out.println(System.currentTimeMillis() + ": before Promise.delayed");
        Promise<String> promise = (Promise<String>)Promise.delayed(300, () -> {
            System.out.println(System.currentTimeMillis() + ": running Promise.delayed");
            return "promise from Promise.delayed";
        });
        promise.then((String value) -> {
            System.out.println(System.currentTimeMillis() + ": " + value);
        });
        System.out.println(System.currentTimeMillis() + ": after Promise.delayed");
    }
    public static void main(String[] args) throws InterruptedException {
        delayed();
        normal();
        Thread.sleep(400);
    }
}
```

该程序运行结果为：

>
```
1466322667552: before Promise.delayed
1466322667589: after Promise.delayed
1466322667589: before Promise constructor
1466322667590: running Promise constructor
1466322667590: promise from Promise constructor
1466322667590: after Promise constructor
1466322667890: running Promise.delayed
1466322667890: promise from Promise.delayed
```
>

注意，该程序最后加了 400 毫秒延时是为了能够显示最后的结果，否则还等不到输出：

>
```
1466322667890: running Promise.delayed
1466322667890: promise from Promise.delayed
```
>

程序就结束了。