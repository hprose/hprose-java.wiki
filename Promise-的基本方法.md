## then 方法

`then` 方法是 `Promise` 的核心和精髓所在。它有两个参数：`onfulfill`, `onreject`。这两个参数皆为 `Callback` 类型（`Action` 或 `Func` 都是 `Callback` 的子接口）。当它们为 `null` 时，它们将会被忽略。当 `promise` 对象状态为待定（pending）时，这两个回调方法都不会执行，直到 `promise` 对象的状态变为成功（fulfilled）或失败（rejected）。当 `promise` 对象状态为成功（fulfilled）时，`onfulfill` 会被回调，参数值为成功值。当 `promise` 对象状态为失败（rejected）时，`onreject` 会被回调，参数值为失败原因。

`then` 方法的返回值是一个新的 `promise` 对象，它的值由 `onfulfill` 或 `onreject` 的返回值或抛出的异常来决定。如果 `onfulfill` 或 `onreject` 在执行过程中没有抛出异常，那么新的 `promise` 对象的状态为成功（fulfilled），其值为 `onfulfill` 或 `onreject` 的返回值。如果这两个回调中抛出了异常，那么新的 `promise` 对象的状态将被设置为失败（rejected），抛出的异常作为新的 `promise` 对象的失败原因。

同一个 `promise` 对象的 `then` 方法可以被多次调用，其值不会因为调用 `then` 方法而改变。当 `then` 方法被多次调用时，所有的 `onfulfill`, `onreject` 将按照原始的调用顺序被执行。

因为 `then` 方法的返回值还是一个 `promise` 对象，因此可以使用链式调用的方式实现异步编程串行化。

当 `promise` 的成功值被设置为另一个 `promise` 对象（为了区分，将其命名为 `promise2`)时，`then` 方法中的两个回调函数得到的参数是 `promise2` 对象的最终展开值，而不是 `promise2` 对象本身。当 `promise2` 的最终展开值为成功值时，`onfulfill` 会被调用，当 `promise2` 的最终展开值为失败原因时，`onreject` 会被调用。

