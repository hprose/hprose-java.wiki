## timeout 方法

```java
promise.timeout(duration, timeunit, reason)
promise.timeout(duration, reason)
promise.timeout(duration)
```

创建一个新的 `promise` 对象，当超过设定的时间 `duration`（默认单位 `timeunit` 是毫秒），源 `promise` 对象如果还未被设置为成功（fulfilled）或失败（rejected），则新的 `promise` 对象被设置为一个 `TimeoutException` 或者自定义的 `reason`。否则，其值跟源 `promise` 相同。

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam18 {
    public static void main(String[] args) throws InterruptedException {
        Promise<Integer> p1 = Promise.delayed(200, 2).timeout(300);
        Promise<Integer> p2 = Promise.delayed(500, 5).timeout(300);
        p1.then((Integer i) -> System.out.println(i),
                (Throwable e) -> System.out.println(e));
        p2.then((Integer i) -> System.out.println(i),
                (Throwable e) -> System.out.println(e));
        Thread.sleep(500);
    }
}
```

该程序运行结果为：

>
```
2
java.util.concurrent.TimeoutException: timeout
```
>

## delay 方法

```java
promise.delay(duration[, timeunit])
```

创建一个新的 `promise` 对象，当经过时间 `duration`（默认单位 `timeunit` 是毫秒）后，该 `promise` 对象的值将被设置为跟源 `promise` 对象相同的成功值。如果源 `promise` 对象被设置为失败（rejected）状态，新的 `promise` 对象将立即被设为相同的失败原因，而无等待。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam19 {
    public static void main(String[] args) throws InterruptedException {
        Promise<Integer> p1 = Promise.value(2).delay(200).timeout(300);
        Promise<Integer> p2 = Promise.value(5).delay(500).timeout(300);
        p1.then((Integer i) -> System.out.println(i),
                (Throwable e) -> System.out.println(e));
        p2.then((Integer i) -> System.out.println(i),
                (Throwable e) -> System.out.println(e));
        Thread.sleep(500);
    }
}
```

该程序运行结果为：

>
```
2
java.util.concurrent.TimeoutException: timeout
```
>

## tap 方法

```java
promise.tap(onfulfilledSideEffect)
```

以下两种写法是等价的：

```java
promise.then(new Func<V, V>() {
    public V call(V value) throws Throwable {
        onfulfilledSideEffect.call(value);
        return value;
    }
});

promise.tap(onfulfilledSideEffect);
```

## toFuture 方法

```Java
promise.toFuture();
```

将 `promise` 对象转换为 `Future` 对象，返回的是一个 `PromiseFuture` 实例。