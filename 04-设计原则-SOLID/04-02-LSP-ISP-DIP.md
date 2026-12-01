# 04-02 里氏替换、接口隔离与依赖倒置

## 本篇目标

把剩下三条原则讲透：子类型必须能安全替换父类型；接口应按调用方需要来切，而不是做成胖接口；高层策略不应依赖低层细节，双方都应依赖抽象。每条都有反例、正例和「何时不要机械套用」。

## 核心模型

**里氏替换（LSP）：** 凡是使用父类型（或接口）的地方，换成它的子类型，程序的预期行为仍然成立。子类型可以更专门，但不能偷偷削弱前置条件、破坏父类型已经承诺的不变性和后置条件，也不能把「普通成功」改成「抛出父类型声明里不存在的意外失败」。

**接口隔离（ISP）：** 不应强迫调用方依赖它用不到的方法。胖接口会让实现者和调用者都承担无关变化。把接口按角色切小，调用方只看见自己需要的那面。

**依赖倒置（DIP）：** 高层模块不要直接依赖低层模块的具体实现；双方都依赖抽象，并且抽象由高层的需要塑造，而不是由数据库或某个 SDK 倒过来塑造。实践中常表现为：领域或用例定义接口，基础设施去实现它。

## 详解与例子

### 里氏替换：反例

一个经典形状是「正方形继承矩形」。矩形允许独立修改宽和高；正方形若继承矩形并重写 setter，导致改宽时高也被改掉，那么一段「把宽设为 4、高设为 5，然后断言面积为 20」的代码，在父类型下成立，在子类型下失败。子类型不能安全替换。

业务里更常见的是「只部分实现的子类」：

```java
public interface Device {
    void turnOn();
    void turnOff();
    void setBrightness(int percent);
}

public class TemperatureSensor implements Device {
    @Override public void turnOn() { /* 传感器一直在工作 */ }
    @Override public void turnOff() { throw new UnsupportedOperationException(); }
    @Override public void setBrightness(int percent) {
        throw new UnsupportedOperationException();
    }
}
```

一段针对 `Device` 写的「关闭全部设备」脚本，碰到传感器就会炸。这就是 LSP 被破坏：名义上是同一种设备，实际上不能按契约替换。

另一个隐蔽破坏是：父类型承诺「查询不改变状态」，子类型的查询却在后台扣次或写缓存副作用，且调用方无法忍受。替换后程序语义变了。

### 里氏替换：正例

把能力拆开，只让真正能开关的设备进入开关契约：

```java
public interface Switchable {
    void turnOn();
    void turnOff();
}

public interface Dimmable extends Switchable {
    void setBrightness(int percent);
}

public interface TemperatureReadable {
    double celsius();
}
```

灯光实现 `Dimmable`，传感器实现 `TemperatureReadable`。自动关灯的程序只依赖 `List<Switchable>`，不会拿到传感器。继承或实现关系表达的是「的确是一种可替换的能力」。

在订单里：`PaidOrder` 和 `DraftOrder` 若不能共同满足「可以取消」的契约，就不要共用一个会暗示「都能取消」的父类型方法而不作保证。状态不同，能力不同，用状态机或明确的类型更安全。

### 何时不要机械套用 LSP

不是所有复用都要用子类型。若两个类只是共享几行工具代码，用组合。也不必为了「将来可能替换」而设计很深的继承树。LSP 约束的是：**一旦你声称 B 是 A，B 就必须遵守 A 的契约。** 若你并不需要替换关系，就不要建立这个声称。

### 接口隔离：反例

一个 `Repository` 接口同时包含 `save`、`findById`、`search`、`exportAll`、`rebuildIndex`、`dropTable`。报表任务只想 `search`，却不得不依赖整套接口；测试替身必须实现一堆空方法。存储实现一改重建索引的签名，只做查询的调用方也要重新编译或重新部署。

### 接口隔离：正例

按角色拆分：

```java
public interface OrderWriter {
    void save(Order order);
}

public interface OrderReader {
    Optional<Order> findById(String id);
}

public interface OrderSearch {
    List<Order> search(OrderQuery query);
}
```

一个类可以实现多个接口，这完全合法。调用方只依赖自己需要的那个。测试里也可以只提供 `OrderWriter` 的替身。

家庭网络里：管理界面需要「列出设备、重命名、升级固件」；自动化规则只需要「开/关/读温度」。不要强迫规则引擎看到固件升级方法。

### 何时不要把接口切得过碎

每个方法一个接口，会让装配和阅读都痛苦。隔离的标准是**变化和调用方角色**，不是方法计数。一组总是一起使用、一起变化的方法，放在同一个接口里更自然。

### 依赖倒置：反例

```java
public class OrderService {
    private final MysqlOrderDao dao = new MysqlOrderDao();
    private final AliyunSmsClient sms = new AliyunSmsClient();
}
```

高层的下单策略直接绑死在 MySQL 和某云厂商 SDK 上。要在测试里运行，就得起数据库、连短信。要换 PostgreSQL 或换短信通道，就得改 `OrderService`。低层细节主导了高层。

### 依赖倒置：正例

```java
public class OrderService {
    private final OrderRepository orders;
    private final OrderNotifier notifier;

    public OrderService(OrderRepository orders, OrderNotifier notifier) {
        this.orders = orders;
        this.notifier = notifier;
    }
}

public class SmsOrderNotifier implements OrderNotifier {
    public SmsOrderNotifier(SmsClient client) { /* ... */ }
    @Override public void notifyCreated(Order order) { /* 调用具体 SDK */ }
}
```

`OrderRepository`、`OrderNotifier` 由用例需要来命名和定义，而不是由 `MysqlOrderDao` 倒推。MySQL 实现放在基础设施里，启动时再装配。测试传入假实现。这和第 3 章的可测性是同一件事的设计表述。

依赖倒置不是「所有类都要有接口」。若某个类就是稳定的值对象，或只在基础设施内部使用，不必强行加一层面具。

### 何时不要机械套用 DIP

对每个具体类都先建接口「以备替换」，会得到大量只有一个实现、还完全同名的接口（`OrderServiceImpl` 实现 `OrderService`，却没有第二种实现，也没有测试替身的需求）。等出现第二种实现、或测试真正需要隔离时再提取接口，往往更干净。为第三方 SDK 做适配器是值得的；为你自己刚刚写的、没有分界需求的类做空接口，通常不值得。

## 常见误区

- **用「子类抛出不支持」来凑继承树。** 这几乎总是 LSP 违规的味道。
- **一个巨大接口加很多默认空实现。** 看起来方便，其实在掩盖角色混乱。
- **把 DIP 理解成『必须使用依赖注入框架』。** 框架只是装配方式，原则的核心是依赖方向。
- **抽象的形状跟着数据库表走。** 那是细节在定义策略，方向反了。

## 练习

1. 找一个 `UnsupportedOperationException` 或空实现方法，判断它是否违反 LSP。给出一种不靠「假装实现」的拆分。
2. 为一个同时被「下单」和「运营导出」使用的仓库接口划角色。写出两个较窄的接口，以及一个可以实现它们的类的方法列表。
3. 把一个直接 `new` 数据库访问对象的服务改成构造器注入。画出改前改后的依赖箭头（谁指向谁）。
4. 举一个「现在还不必提取接口」的具体类，说明理由。

## 小结

LSP 管替换契约，ISP 管调用方不该看见多余的方法，DIP 管依赖箭头从细节指向谁。三条原则常常一起出现：切小接口有助于替换，替换和隔离又让依赖能够倒过来。下一篇专门练习「分寸」。

下一篇：[如何不机械套用](04-03-如何不机械套用.md)。
