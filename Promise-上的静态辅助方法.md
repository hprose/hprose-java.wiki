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

```java
Promise.any(array[, type])
```

该方法是 `race` 方法的改进版。

对于 `race` 方法，如果输入的数组为空，返回的 `promise` 对象将永远保持为待定（pending）状态。

而对于 `any` 方法，如果输入的数组为空，返回的 `promise` 对象将被设置为失败状态，失败原因是一个 `IllegalArgumentException` 对象。

对于 `race` 方法，数组参数中的任意一个 `promise` 被设置为成功（fulfilled）或失败（rejected）后，返回的 `promise` 对象就会被设定为成功（fulfilled）或失败（rejected）状态。

而对于 `any` 方法，只有当数组参数中的所有 `promise` 被设置为失败状态时，返回的 `promise` 对象才会被设定为失败状态。否则，返回的 `promise` 对象被设置为第一个被设置为成功（fulfilled）状态的成功值。

## run 方法

```java
Promise.run(handler[, arg1[, arg2[, arg3...]]]);
```

`run` 方法的作用是异步执行 `handler` 函数并返回一个包含执行结果的 `promise` 对象，`handler` 的参数分别为 `arg1`, `arg2`, `arg3` ...。参数可以是普通值，也可以是 `promise` 对象，如果是 `promise` 对象，则等待其变为成功（fulfilled）状态时再将其成功值代入 `handler` 函数。如果变为失败（rejected）状态，`run` 返回的 `promise` 对象被设置为该失败原因。如果参数中，有多个 `promise` 对象变为失败（rejected）状态，则第一个变为失败状态的 `promise` 对象的失败原因被设置为 `run` 返回的 `promise` 对象的失败原因。当参数中的 `promise` 对象都变为成功（fulfilled）状态时，`handler` 函数才会执行，如果在 `handler` 执行的过程中，抛出了异常，则该异常作为 `run` 返回的 `promise` 对象的失败原因。如果没有异常，则 `handler` 函数的返回值，作为 `run` 返回的 `promise` 对象的成功值。

例如：

```java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam10 {
    public static void main(String[] args) throws InterruptedException {
        Promise<Integer> promise = Promise.value(100);
        Promise.run((Object[] values) -> {
            return (Integer)values[0] + (Integer)values[1];
        }, promise, 200).then((value) -> {
            System.out.print(value);
        });
    }
}
```

输出结果为：

>
```
300
```
>

## forEach 方法

```java
Promise.forEach(callback[, arg1[, arg2[, arg3...]]])
Promise.forEach(array, callback);
```

该方法有两种形式，功能是遍历数组（或参数）中的每一个元素并执行回调 `callback`。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

例如：

```java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam11 {
    public static void main(String[] args) throws InterruptedException {
        Promise.forEach((Integer element) -> {
            System.out.println(element);
        }, 1, Promise.value(2), 3);
        Promise.forEach(new Object[] {1, Promise.value(2), 3},
                (Integer element, int index) -> {
                    System.out.println("a[" + index + "] = " + element);
                    return null;
                }
        );
    }
}
```

输出结果为：

>
```
1
2
3
a[0] = 1
a[1] = 2
a[2] = 3
```
>

## every 方法

```java
Promise.every(callback[, arg1[, arg2[, arg3...]]])
Promise.every(array, callback);
```

该方法有两种形式，功能是遍历数组（或参数）中的每一个元素并执行回调 `callback`，当所有 `callback` 的返回值都为 `true` 时，结果为 `true`，否则为 `false`。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam12 {
    public static void main(String[] args) throws InterruptedException {
        Promise.every((Integer element) -> element > 10,
                12, Promise.value(5), 8, Promise.value(130), 44)
                .then((Boolean value) -> System.out.println(value));
        Promise.every(new Object[] {12, Promise.value(54), 18, Promise.value(130), 44},
                (Integer element, int index) -> element > 10)
                .then((Boolean value) -> System.out.println(value));
    }
}
```

运行结果为：

>
```
false
true
```
>

## some 方法

```java
Promise.some(callback[, arg1[, arg2[, arg3...]]])
Promise.some(array, callback);
```

该方法有两种形式，功能是遍历数组（或参数）中的每一个元素并执行回调 `callback`，当任意一个 `callback` 的返回值为 `true` 时，结果为 `true`，否则为 `false`。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam13 {
    public static void main(String[] args) throws InterruptedException {
        Promise.some((Integer element) -> element > 10,
                12, Promise.value(5), 8, Promise.value(130), 44)
                .then((Boolean value) -> System.out.println(value));
        Promise.some(new Object[] {12, Promise.value(54), 18, Promise.value(130), 44},
                (Integer element, int index) -> element > 10)
                .then((Boolean value) -> System.out.println(value));
        Promise.some(new Object[] {1, Promise.value(5), 8, Promise.value(3), 4},
                (Integer element, int index) -> element > 10)
                .then((Boolean value) -> System.out.println(value));
    }
}
```

运行结果为：

>
```
true
true
false
```
>

## filter 方法

```java
Promise.filter(callback[, arg1[, arg2[, arg3...]]])
Promise.filter(array, callback[, type]);
```

该方法有两种形式，功能是遍历数组（或参数）中的每一个元素并执行回调 `callback`，`callback` 的返回值为 `true` 的元素所组成的数组将作为 `filter` 返回结果的 `promise` 对象所包含的值。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;
import java.util.Arrays;

public class Exam14 {
    public static void main(String[] args) throws InterruptedException {
        Promise.filter((Integer element) -> element > 10,
                12, Promise.value(5), 8, Promise.value(130), 44)
                .then((Object[] value) -> System.out.println(Arrays.toString(value)));
        Promise.filter(new Object[] {12, Promise.value(54), 18, Promise.value(130), 44},
                (Integer element, int index) -> element > 10, Integer.class)
                .then((Integer[] value) -> System.out.println(Arrays.toString(value)));
        Promise.filter(new Object[] {1, Promise.value(5), 8, Promise.value(3), 4},
                (Integer element, int index) -> element > 10)
                .then((Object[] value) -> System.out.println(Arrays.toString(value)));
    }
}
```

结果为：

>
```
[12, 130, 44]
[12, 54, 18, 130, 44]
[]
```
>

## map 方法

```javascript
Promise.map(callback[, arg1[, arg2[, arg3...]]])
Promise.map(array, callback[, type]);
```

该方法有两种形式，功能是遍历数组（或参数）中的每一个元素并执行回调 `callback`，`callback` 的返回值所组成的数组将作为 `map` 返回结果的 `promise` 对象所包含的值。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;
import java.util.Arrays;

public class Exam15 {
    public static void main(String[] args) throws InterruptedException {
        Promise.map(Math::sqrt, 1.0, Promise.value(4.0), Promise.value(9.0), 16.0)
                .then((Object[] value) -> System.out.println(Arrays.toString(value)));
        Promise.map(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer element, int index) -> element * 2, Integer.class)
                .then((Integer[] value) -> System.out.println(Arrays.toString(value)));
        Promise.map(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer element, int index) -> element * element)
                .then((Object[] value) -> System.out.println(Arrays.toString(value)));
    }
}
```

执行结果为：

>
```
[1.0, 2.0, 3.0, 4.0]
[2, 4, 6, 8, 10]
[1, 4, 9, 16, 25]
```
>

## reduce 方法

```javascript
Promise.reduce(array, callback[, initialValue])
```

该方法的功能是遍历数组（或参数）中的每一个元素，并把前一次执行 `callback` 的结果（第一次是初始值）和此元素作为参数传入 `callback` 执行，最后一次执行 `callback` 的返回值作为 `reduce` 的返回结果的 `promise` 对象所包含的值。其中参数 `array` 可以是一个包含了 `promise` 元素的数组，也可以是一个包含了数组的 `promise` 对象。返回值是一个 `promise` 对象。如果参数数组中的 `promise` 对象为失败（rejected）状态，则该方法返回的 `promise` 对象被设置为失败（rejected）状态，且设为相同失败原因。如果在 `callback` 回调中抛出了异常，则该方法返回的 `promise` 对象也被设置为失败（rejected）状态，失败原因被设置为抛出的异常值。

`initialValue` 的值也可以是一个 `promise` 对象。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam16 {
    public static void main(String[] args) throws InterruptedException {
        Promise.reduce(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer prev, Integer element, int index) -> prev + element)
                .then((Integer value) -> System.out.println(value));
        Promise.reduce(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer prev, Integer element, int index) -> prev * element, 10)
                .then((Integer value) -> System.out.println(value));
    }
}
```

该程序运行结果为：

>
```
15
1200
```
>

## reduceRight 方法

```javascript
Promise.reduceRight(array, callback[, initialValue])
```

该方法的功能跟 `reduce` 方法类似，只是遍历顺序不同，`reduceRight` 是从右向左遍历数组的。

`initialValue` 的值也可以是一个 `promise` 对象。

例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;

public class Exam17 {
    public static void main(String[] args) throws InterruptedException {
        Promise.reduce(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer prev, Integer element, int index) -> prev - element)
                .then((Integer value) -> System.out.println(value));
        Promise.reduceRight(new Object[] {1, Promise.value(2), 3, Promise.value(4), 5},
                (Integer prev, Integer element, int index) -> prev - element)
                .then((Integer value) -> System.out.println(value));
    }
}
```

该程序执行结果为：

>
```
-13
-5
```
>