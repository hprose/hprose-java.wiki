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

