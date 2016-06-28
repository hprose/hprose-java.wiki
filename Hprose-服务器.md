# 概述

Hprose 2.0 for Java 支持多种底层网络协议绑定的服务器，比如：HTTP 服务器，TCP 服务器和 WebSocket 服务器。

HTTP 服务器支持在 HTTP、HTTPS 协议上通讯。

TCP 服务器支持在 TCP 协议上通讯，并且支持全双工和半双工两种模式。

WebSocket 服务器支持在 ws、wss 协议上通讯。

我们下面先从最常用的 HTTP 服务器说起。

# 直接使用 HproseServlet 发布服务

通过 `HproseServlet` 发布服务很简单，直接通过配置方式就可以，如果要发布的类是现成的，您不需要编写一行代码就可以完成发布。

发布的方法可以是静态方法，也可以是实例方法。但必须是 `public` 方法。您还可以同时发布多个类中的方法。

下面我们来看一下 `HproseServlet` 都有哪些可配置项。

## class 配置项

```xml
<init-param>
    <param-name>class</param-name>
    <param-value>类1|类1的祖先类|名称空间1,类2|类2的祖先类|名称空间2,...</param-value>
</init-param>
```

上面选项中 `param-value` 部分比较复杂，我们来详细介绍一下。

通过 `class` 配置项可以发布的对象上的实例方法，对象会根据配置的类自动创建，可以同时发布多个对象，每个对象的配置通过逗号 `,` 分隔。

发布的多个对象可以是同一个类，也可以是不同类的对象，即上面所写的 `类1` 和 `类2` 可以是相同的类，也可以是不同的类。

每个对象的配置分三个部分，这三个部分通过 `|` 来分隔。

第一部分表示创建对象的类，第二部分表示从创建的类到该祖先类上的方法全部发布，所指定的祖先类之上的父类中的方法不会被发布。

例如：

```Java
public class BaseService1 {
   public String foo() { return "foo" }
}

public class Service1 extends BaseService1 {
   public String bar() { return "bar" }
}

public class Service2 extends Service1 {
    public String foobar() { return "foobar" }
}
```

当配置为：

```xml
<init-param>
    <param-name>class</param-name>
    <param-value>Service2</param-value>
</init-param>
```

时，只发布 `foobar` 方法。

当配置为：

```xml
<init-param>
    <param-name>class</param-name>
    <param-value>Service2|Service1</param-value>
</init-param>
```

时，只发布 `foobar` 和 `bar` 方法。

当配置为：

```xml
<init-param>
    <param-name>class</param-name>
    <param-value>Service2|BaseService1</param-value>
</init-param>
```

时，将发布 `foobar`，`bar` 和 `foo` 方法。

之所有这样做，是因为所有的类都是从祖先类 `Object` 继承下来的，如果将继承来的 `public` 方法都发布的话，势必会将从 `Object` 继承来的方法也一起发布，这很可能不是用户所期望的结果。另一个原因，用户定义的类的层次可能比较深，而其定义的基类上的方法可能并不想被一起发布。因此，默认情况下，只发布直接在该类中声明的 `public` 方法，而不会发布继承来的方法。

从上面的几个例子中，我们还会发现，后两部分的配置是可选的。

名称空间的用处是可以将同一个服务的不同对象上的同名方法区分开，例如：

```xml
<init-param>
    <param-name>class</param-name>
    <param-value>Service2|BaseService1|service2,Service1||service1</param-value>
</init-param>
```

将会发布两个对象上的方法，第一个是 `Service2` 类的实例对象，它上面的 `foobar`，`bar` 和 `foo` 方法都会发布。第二个是 `Service1` 类的实例对象，它上面的 `bar` 方法会被发布。因为加了名称空间，所以实际发布的方法名是：

* `service2_foobar`
* `service2_bar`
* `service2_foo`
* `service1_bar`

这样就把两个 `bar` 方法区分开了，在客户端调用时，同样可以指定名称空间（在客户端部分有介绍），或者直接使用全名调用。

从上面的配置中，我们还可以看到，配置的第二部分可以忽略，但是在有第三部分时， `|` 不能忽略。

## staticClass 配置项

```xml
<init-param>
    <param-name>staticClass</param-name>
    <param-value>类1|名称空间1,类2|名称空间2,...</param-value>
</init-param>
```

通过 `staticClass` 配置项可以发布的类上的静态方法，每个类的配置通过逗号 `,` 分隔。类和名称空间之间用 `|` 分隔。

例如：

```Java
public class StaticService {
   public static String foo() { return "foo" }
   public static String bar() { return "bar" }
   public String foobar() { return "foobar" }
}
```

如果通过一下方式来发布：

```xml
<init-param>
    <param-name>staticClass</param-name>
    <param-value>StaticService</param-value>
</init-param>
```

将只发布 `foo` 和 `bar` 方法，因为 `foobar` 方法不是静态方法。

## type 配置项

```xml
<init-param>
    <param-name>type</param-name>
    <param-value>类1|注册名1,类2|注册名2,...</param-value>
</init-param>
```

通过 `type` 配置项可以用来注册自定义类型，相当于通过 `HproseClassManager` 来注册。例如：

```xml
<init-param>
    <param-name>type</param-name>
    <param-value>hprose.example.io.User|User,hprose.example.io.Order|Order</param-value>
</init-param>
```

上面的配置相当于使用一下代码进行注册：

```Java
HproseClassManager.register(hprose.example.io.User.class, "User");
HproseClassManager.register(hprose.example.io.Order.class, "Order");
```

注册之后的类型，在传输时将使用注册名来代替类名与客户端进行交互。

## mode 配置项

取值为有三个：

* FieldMode
* PropertyMode
* MemberMode

配置时，大小写无关。该选项表示采用何种模式序列化自定义对象。默认值为 `MemberMode`，通常不需要配置该选项，采用默认方式就可以了。

配置方式如下：

```xml
<init-param>
    <param-name>mode</param-name>
    <param-value>propertyMode</param-value>
</init-param>
```
