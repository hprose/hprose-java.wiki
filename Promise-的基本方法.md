## then 方法

`then` 方法是 `Promise` 的核心和精髓所在。它有两个参数：`onfulfill`, `onreject`。这两个参数皆为 `Callback` 类型（`Action` 或 `Func` 都是 `Callback` 的子接口）。当它们为 `null` 时，它们将会被忽略。当 `promise` 对象状态为待定（pending）时，这两个回调方法都不会执行，直到 `promise` 对象的状态变为成功（fulfilled）或失败（rejected）。当 `promise` 对象状态为成功（fulfilled）时，`onfulfill` 会被回调，参数值为成功值。当 `promise` 对象状态为失败（rejected）时，`onreject` 会被回调，参数值为失败原因。

`then` 方法的返回值是一个新的 `promise` 对象，它的值由 `onfulfill` 或 `onreject` 的返回值或抛出的异常来决定。如果 `onfulfill` 或 `onreject` 在执行过程中没有抛出异常，那么新的 `promise` 对象的状态为成功（fulfilled），其值为 `onfulfill` 或 `onreject` 的返回值。如果这两个回调中抛出了异常，那么新的 `promise` 对象的状态将被设置为失败（rejected），抛出的异常作为新的 `promise` 对象的失败原因。

同一个 `promise` 对象的 `then` 方法可以被多次调用，其值不会因为调用 `then` 方法而改变。当 `then` 方法被多次调用时，所有的 `onfulfill`, `onreject` 将按照原始的调用顺序被执行。

因为 `then` 方法的返回值还是一个 `promise` 对象，因此可以使用链式调用的方式实现异步编程串行化。

当 `promise` 的成功值被设置为另一个 `promise` 对象（为了区分，将其命名为 `promise2`)时，`then` 方法中的两个回调函数得到的参数是 `promise2` 对象的最终展开值，而不是 `promise2` 对象本身。当 `promise2` 的最终展开值为成功值时，`onfulfill` 会被调用，当 `promise2` 的最终展开值为失败原因时，`onreject` 会被调用。

## done 方法

跟 `then` 方法类似，但 `done` 方法没有返回值，不支持链式调用，因此在 `done` 方法的回调函数中，通常不会返回值。如果在 `done` 方法的回调中发生异常，会直接抛出，并且无法被捕获。

## catchError 方法

```Java
promise.catchError(final Action<Throwable> onreject);
promise.catchError<T>(final Func<T, Throwable> onreject);
```

该方法是 `then(null, onreject)` 的简化写法。


```Java
promise.catchError(final Action<Throwable> onreject, final Func<Boolean, Throwable> test);
promise.catchError<T>(final Func<U, Throwable> onreject, final Func<Boolean, Throwable> test);
```

两个参数的 `catchError` 是一个参数的 `catchError` 的增强版，第一个参数 `onreject` 跟一个参数版本的 `onreject` 参数相同，第二个参数是一个测试函数。例如：

```Java
package hprose.example.promise;

import hprose.util.concurrent.Promise;
import hprose.util.concurrent.TypeException;
import java.util.concurrent.TimeoutException;

public class Exam8 {
    public static void main(String[] args) {
        Promise<?> promise = new Promise(() -> {
            throw new TypeException("typeException");
        });
        promise.catchError((Throwable reason) -> {
            return "this is a TimeoutException";
        }, (Throwable reason) -> reason instanceof TimeoutException)
                .catchError((Throwable reason) -> {
            return "this is a TypeException";
        }, (Throwable reason) -> reason instanceof TypeException)
                .then((String value) -> System.out.println(value));
    }
}
```

该程序运行结果为：

>
```
this is a TypeException
```
>

## fail 方法

该方法是 `done(null, onreject)` 的简化方法。

## resolve 方法

该方法可以将状态为待定（pending）的 `promise` 对象变为成功（fulfilled）状态。

该方法的参数值可以为任意类型。

该方法已绑定到它所在的 `promise` 对象，因此可以安全的作为回调函数进行传递。

## reject 方法

该方法可以将状态为待定（pending）的 `promise` 对象变为失败（rejected）状态。

该方法的参数值可以为任意类型。

该方法已绑定到它所在的 `promise` 对象，因此可以安全的作为回调函数进行传递。

## whenComplete 方法

有时候，你不但想要在成功（fulfilled）时执行某段代码，而且在失败（rejected）时也想执行这段代码，那你可以使用 `whenComplete` 方法。该方法的参数为一个无参回调函数。该方法执行后会返回一个新的 `promise` 对象，除非在回调函数中抛出异常，否则返回的 `promise` 对象的值跟原 `promise` 对象的值相同。

## complete 方法

该方法的回调函数 `oncomplete` 在不论成功还是失败的情况下都会执行，并且支持链式调用。相当于：`then(oncomplete, oncomplete)` 的简化写法。

## always 方法

该方法的回调函数 `oncomplete` 在不论成功还是失败的情况下都会执行，但不支持链式调用。相当于：`done(oncomplete, oncomplete)` 的简化写法。

## fill 方法

将当前 `promise` 对象的值充填到参数所表示的 `promise` 对象中。

