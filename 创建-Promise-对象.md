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