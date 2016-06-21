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

## getState 方法

```java
promise.getState();
```

返回 `promsie` 对象的状态值。

## getValue 方法

```java
promise.getValue();
```

返回 `promise` 对象的值，只有 `promise` 的状态为 `FULFILLED` 时，`getValue` 才有有效值，但是该值也可能是一个 `promise` 对象。因此，最好不要使用该方法，要同步获取结果，使用 `toFuture` 方法更好。

## getReason 方法

```java
promise.getReason();
```

返回 `promise` 对象的失败原因，只有 `promise` 的状态为 `REJECTED` 时，`getReason` 才有有效值。

## all 方法

```java
promise.all([type]);
```

该方法与静态方法 `all` 功能一致，`promise` 对象本身即为要操作的数组。

## race 方法

```java
promise.race([type]);
```

该方法与静态方法 `race` 功能一致，`promise` 对象本身即为要操作的数组。

## any 方法

```java
promise.any([type]);
```

该方法与静态方法 `any` 功能一致，`promise` 对象本身即为要操作的数组。


## forEach 方法

```java
promise.forEach(callback);
```

该方法与静态方法 `forEach` 功能一致，`promise` 对象本身即为要操作的数组。

## every 方法

```java
promise.every(callback);
```

该方法与静态方法 `every` 功能一致，`promise` 对象本身即为要操作的数组。

## some 方法

```java
promise.some(callback);
```

该方法与静态方法 `some` 功能一致，`promise` 对象本身即为要操作的数组。

## filter 方法

```java
promise.filter(callback[, type]);
```

该方法与静态方法 `filter` 功能一致，`promise` 对象本身即为要操作的数组。

## map 方法

```java
promise.map(callback[, type]);
```

该方法与静态方法 `map` 功能一致，`promise` 对象本身即为要操作的数组。

## reduce 方法

```java
promise.reduce(callback[, initialValue]);
```

该方法与静态方法 `reduce` 功能一致，`promise` 对象本身即为要操作的数组。

## reduceRight 方法

```java
promise.reduceRight(callback[, initialValue]);
```

该方法与静态方法 `reduceRight` 功能一致，`promise` 对象本身即为要操作的数组。

