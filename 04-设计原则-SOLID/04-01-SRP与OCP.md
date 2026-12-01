# 04-01 单一职责与开闭

## 本篇目标

准确理解单一职责和开闭：它们各自防止哪种变化带来的痛苦，反例长什么样，正例怎么改，以及什么时候不必拆、不必预留插件点。

## 核心模型

**单一职责：一个模块应该只有一个被改动的理由。**  
这里的「职责」不是「只做一件物理动作」，而是「对同一类变化负责」。一个类可以有多个方法，只要这些方法因为同一类需求而一起变化。相反，下单规则、短信通道、报表导出若会因为不同的人、不同的原因、不同的节奏而修改，却挤在同一个类里，就会互相拖累。

**开闭：对扩展开放，对修改关闭。**  
当新的变化到来时，你应尽可能通过增加新代码来支持，而不是反复打开已经稳定、已经测过的旧代码改来改去。它通常依赖某种稳定的抽象：策略、接口、事件。但「对修改关闭」不是禁止修 bug，也不是要求你为想象中的未来预埋二十个扩展点。

## 详解与例子

### 单一职责：反例

```java
public class OrderService {
    public Order placeOrder(PlaceOrderCommand command) { /* 规则 + 库存 + 持久化 */ }
    public void sendSms(Order order) { /* 直连某家短信网关的协议细节 */ }
    public byte[] exportMonthlyCsv(YearMonth month) { /* 报表字段拼接 */ }
}
```

这个类至少有三个改动理由：下单规则变化、短信供应商更换、财务报表格式调整。三个需求由不同同事提出、在不同时间到达，却都要编辑同一文件，冲突和回归风险都会上升。这和上一章的「特大类」是同一类问题，SRP 给了它一个判断标准。

家庭设备里的对应物：一个 `HomeController` 既解析 MQTT 报文，又决定「温度高于 28 度开空调」的规则，还把数据点写进某家云平台的专有格式。协议变、规则变、云平台变，会同时撞车。

### 单一职责：正例

把不同的变化轴分开：

- `OrderService` / `PlaceOrderUseCase`：负责下单用例的步骤编排。
- `OrderNotifier`：负责通知。
- `MonthlyOrderExporter`：负责导出。

下单测试不必为了改 CSV 表头而重跑。短信供应商更换时，下单规则的代码不用打开。

注意：拆完之后，用例类仍然需要**调用**通知和持久化。单一职责不是「一个类不能和别人协作」，而是「不要把别人的变化理由也揽下来」。

### 何时不要为了 SRP 继续拆

一个二十行的类，里面三行日志、三行校验，只被一处调用，而且这些代码一直一起改——再拆成四个类，阅读时要跳来跳去，收益很小。原则用于管理真实的变化，不是用于把每个方法都升格为类型。

问自己：过去几次需求，是否因为不同原因改了同一处？若是，考虑拆；若从来都是一起改，保持原样或只提取方法即可。

### 开闭：反例

```java
public BigDecimal shippingFee(String region) {
    if ("EAST".equals(region)) {
        return new BigDecimal("10");
    } else if ("WEST".equals(region)) {
        return new BigDecimal("18");
    } else if ("REMOTE".equals(region)) {
        return new BigDecimal("40");
    }
    throw new IllegalArgumentException(region);
}
```

每增加一个地区或一种计费方式，都要打开这段已经测过的代码，插入新的 `else if`。更糟的是，类似判断可能复制到价格、时效、是否可达三处，漏改一处就是缺陷。

### 开闭：正例

当事情已经出现**第二种、第三种**同类变化，再引入抽象：

```java
public interface ShippingPolicy {
    boolean supports(ShippingQuery query);
    BigDecimal fee(ShippingQuery query);
}

public class ShippingCalculator {
    private final List<ShippingPolicy> policies;

    public ShippingCalculator(List<ShippingPolicy> policies) {
        this.policies = List.copyOf(policies);
    }

    public BigDecimal fee(ShippingQuery query) {
        return policies.stream()
                .filter(p -> p.supports(query))
                .findFirst()
                .orElseThrow(() -> new IllegalArgumentException(query.region()))
                .fee(query);
    }
}
```

新增「岛屿地区」时，增加一个 `IslandShippingPolicy` 并在装配时注册，计算器本身可以不动。这就是对扩展开放、对修改关闭。

家庭设备例子：不要在中心控制器里写死 `if (deviceType == LIGHT)` / `if (deviceType == AC)`。定义 `Actuator` 或 `Device` 接口，新设备提供新实现。规则引擎依赖接口，而不是依赖每一个具体型号。

### 何时不要为了 OCP 预埋抽象

只有一种计费方式、并且短期内看不到第二种时，一个清晰的函数胜过策略接口、注册表和配置文件。过早开闭会让简单问题变重。真正的开闭往往是**在第二次或第三次同类变化出现时**再重构出来的，而不是第一次就「设计成可扩展」。

另外，「关闭修改」不适用于：修复错误、安全补丁、契约本身就要改的需求。不要用原则拒绝必要的修改。

## 常见误区

- **把 SRP 理解成「一个类只能有一个方法」。** 职责按变化理由算。
- **按图层机械切分之后，仍把三种变化塞进同一应用服务。** 分层不等于单一职责。
- **第一次写代码就为未知需求预留插件体系。** 那是猜测，不是开闭。
- **用开闭拒绝修 bug。** 原则管的是需求方向上的扩展方式。

## 练习

1. 在你熟悉的一个服务类里，列出过去三次修改的原因。有几条不同的变化轴？若大于一，画出你建议的拆分。
2. 把「地区运费」的 if-else 改成策略。然后增加一种「满额包邮」策略。观察你是否需要修改计算器本身。
3. 举一个「不该使用开闭预留」的例子，说明过早抽象会增加什么成本。

## 小结

单一职责让不同的变化落在不同的模块上；开闭让已经稳定的模块在同类新变化到来时少被打开。两者都要等到变化真实出现再认真对待，而不是在空白项目里先摆好一座「原则神殿」。

下一篇：[里氏替换、接口隔离与依赖倒置](04-02-LSP-ISP-DIP.md)。
