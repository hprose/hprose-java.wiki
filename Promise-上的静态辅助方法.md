## isPromise 方法

```java
Promise.isPromise(obj)
```

用来判断是否是 `Promise` 实例对象。

## toPromise 方法

```java
Promise.toPromise(obj)
```

如果 `obj` 是一个 `Promise` 对象，那么直接返回 `obj`，否则返回 `Promise.value(obj)`。

## all 方法

```java
Promise.all(array[, type])
```

该方法的参数 `array` 为数组或者值为数组的 `promise` 对象，最后的可选参数 `type` 表示返回结果的数组元素类型。该方法返回一个 `promise` 对象，该 `promise` 对象会在数组参数内的所有 `promise` 都被设置为成功（fulfilled）状态时，才被设置为成功（fulfilled）状态，其值为数组参数中所有 `promise` 对象的最终展开值组成的数组，其数组元素与原数组元素一一对应。

## race 方法

```java
Promise.race(array[, type])
```

该方法返回一个 `promise` 对象，这个 `promise` 在数组参数中的任意一个 `promise` 被设置为成功（fulfilled）或失败（rejected）后，立刻以相同的成功值被设置为成功（fulfilled）或以相同的失败原因被设置为失败（rejected）。

## join 方法

```java
Promise.join([arg1[, arg2[, arg3...]]]);
```

该方法的功能同 `all` 方法类似，但它与 `all` 方法的参数不同，我们来举例看一下它们的差别：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam9 {
    public static void main(String[] args) {
        Promise<Integer> promise = Promise.value(100);
        Promise.all(new Object[] { true, promise }).then((Object[] values) -> {
            System.out.print(values[0]);
            System.out.println(values[1]);
        });
        Promise.join(true, promise).then((Object[] values) -> {
            System.out.print(values[0]);
            System.out.println(values[1]);
        });
    }
}
```

输出结果如下：

>
```
true100
true100
```
>

## any 方法

```javascript
Promise.any(array[, type])
```

该方法是 `race` 方法的改进版。

对于 `race` 方法，如果输入的数组为空，返回的 `promise` 对象将永远保持为待定（pending）状态。

而对于 `any` 方法，如果输入的数组为空，返回的 `promise` 对象将被设置为失败状态，失败原因是一个 `IllegalArgumentException` 对象。

对于 `race` 方法，数组参数中的任意一个 `promise` 被设置为成功（fulfilled）或失败（rejected）后，返回的 `promise` 对象就会被设定为成功（fulfilled）或失败（rejected）状态。

而对于 `any` 方法，只有当数组参数中的所有 `promise` 被设置为失败状态时，返回的 `promise` 对象才会被设定为失败状态。否则，返回的 `promise` 对象被设置为第一个被设置为成功（fulfilled）状态的成功值。
