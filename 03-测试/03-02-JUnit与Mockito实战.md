# 03-02 JUnit 与 Mockito 实战

## 本篇目标

写出一套可以真正跑起来的单元测试：用 JUnit 5 组织用例，用 Mockito 隔离依赖，并用依赖注入让生产代码可测。读完后你应能在自己的项目里为「下单」补上成功与失败路径的测试。

## 核心模型

可测的服务类**不自己创建**基础设施依赖，而是通过构造器接收接口：

```text
测试 ──创建假的 Inventory 和 Notifier──► OrderService
生产 ──注入真实的 Dao 和 SmsClient──► OrderService
```

测试里用替身控制「库存还剩多少」「通知有没有被调用」；断言则落在返回值、异常，以及对外发生过的那次通知上。

## 详解与例子

### 依赖坐标

Maven（JUnit 5 和 Mockito 的版本请按你项目的 BOM 或官方推荐更新，下面是常见写法）：

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.2</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Gradle：

```kotlin
testImplementation("org.junit.jupiter:junit-jupiter:5.10.2")
testImplementation("org.mockito:mockito-core:5.11.0")
testImplementation("org.mockito:mockito-junit-jupiter:5.11.0")
```

测试应使用 JUnit Platform 运行。Java 建议 17 或更新版本。

### 被测代码

下面是精简但完整的生产代码，可直接放入 `src/main/java`。

```java
public class InsufficientStockException extends RuntimeException {
    public InsufficientStockException(String sku) {
        super("insufficient stock: " + sku);
    }
}

public class Order {
    private final String id;
    private final String userId;
    private final String sku;
    private final int quantity;

    public Order(String id, String userId, String sku, int quantity) {
        this.id = id;
        this.userId = userId;
        this.sku = sku;
        this.quantity = quantity;
    }

    public String getId() { return id; }
    public String getUserId() { return userId; }
    public String getSku() { return sku; }
    public int getQuantity() { return quantity; }
}

public interface Inventory {
    int getStock(String sku);
    void decrease(String sku, int quantity);
}

public interface OrderRepository {
    void save(Order order);
}

public interface OrderNotifier {
    void notifyCreated(Order order);
}

public class OrderService {
    private final Inventory inventory;
    private final OrderRepository orders;
    private final OrderNotifier notifier;

    public OrderService(Inventory inventory, OrderRepository orders, OrderNotifier notifier) {
        this.inventory = inventory;
        this.orders = orders;
        this.notifier = notifier;
    }

    public Order placeOrder(String userId, String sku, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("quantity must be positive");
        }
        int stock = inventory.getStock(sku);
        if (stock < quantity) {
            throw new InsufficientStockException(sku);
        }
        Order order = new Order("o-" + sku + "-" + userId, userId, sku, quantity);
        orders.save(order);
        inventory.decrease(sku, quantity);
        notifier.notifyCreated(order);
        return order;
    }
}
```

注意：这里为了例子把订单 ID 写得很简单，生产代码通常会用单独的 ID 生成器。若 ID 生成也需要在测试里稳定下来，同样应把它变成可注入依赖。

### 测试代码

放入 `src/test/java`：

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock Inventory inventory;
    @Mock OrderRepository orders;
    @Mock OrderNotifier notifier;

    OrderService service;

    @BeforeEach
    void setUp() {
        service = new OrderService(inventory, orders, notifier);
    }

    @Test
    void placeOrder_decreasesStockAndNotifies_whenStockIsEnough() {
        when(inventory.getStock("sku-1")).thenReturn(5);

        Order order = service.placeOrder("u-1", "sku-1", 2);

        assertEquals("u-1", order.getUserId());
        assertEquals(2, order.getQuantity());
        verify(orders).save(order);
        verify(inventory).decrease("sku-1", 2);
        verify(notifier).notifyCreated(order);
    }

    @Test
    void placeOrder_doesNotSave_whenStockIsInsufficient() {
        when(inventory.getStock("sku-1")).thenReturn(1);

        assertThrows(InsufficientStockException.class,
                () -> service.placeOrder("u-1", "sku-1", 2));

        verify(orders, never()).save(any());
        verify(inventory, never()).decrease(any(), any());
        verify(notifier, never()).notifyCreated(any());
    }

    @Test
    void placeOrder_rejectsNonPositiveQuantity() {
        assertThrows(IllegalArgumentException.class,
                () -> service.placeOrder("u-1", "sku-1", 0));

        verify(inventory, never()).getStock(any());
    }
}
```

运行方式：在 IDE 中运行测试类，或在项目根目录执行 `mvn test` / `gradle test`。三个测试都应通过。

### 这些测试在做什么

- `when(...).thenReturn(...)` 是在**设定**库存查询的返回值。这是可控的前置条件，不是「随便造假让它通过」。
- `assertEquals` / `assertThrows` 验证对外行为。
- `verify(...).save(order)` 验证对依赖发出了约定的命令；`never()` 验证失败路径没有产生副作用。

`verify` 要克制。这里验证 `save` 和 `notifyCreated` 是因为它们是该用例的对外承诺（持久化和通知）。不要再去验证「是否恰好按某种内部顺序调用了十个无关方法」。

### 替身不必处处是 Mockito

如果 `Inventory` 逻辑简单，你也可以手写一个内存实现（fake）：

```java
class InMemoryInventory implements Inventory {
    private final Map<String, Integer> stock = new HashMap<>();

    void put(String sku, int count) { stock.put(sku, count); }

    @Override
    public int getStock(String sku) { return stock.getOrDefault(sku, 0); }

    @Override
    public void decrease(String sku, int quantity) {
        stock.put(sku, getStock(sku) - quantity);
    }
}
```

内存实现能顺便验证「扣减之后库存真的少了」，这比 mock 更接近真实一点，仍不必启动数据库。需要模拟「调用即抛异常」时，Mockito 更省事。按场景选工具，不要把 mock 当成唯一信仰。

### 与 Spring Boot 的关系

在 Spring Boot 项目里，单元测试仍然可以不启动整个容器：直接 `new OrderService(...)`，如上所示。只有当你要测配置装配、HTTP 适配器、JPA 映射时，才使用 `@SpringBootTest`、`@DataJpaTest`、`@WebMvcTest` 这类切片。能不用就不用完整启动，速度会差一个数量级。

## 常见误区

- **在单元测试上使用 `@SpringBootTest` 启动全部基础设施。** 反馈变慢，失败定位变差。
- **mock 被测类自己。** 你应该测它，而不是把它替换掉。
- **为每个 getter 写测试。** 没有业务风险的纯数据载体通常不必单独测。
- **断言细节过多的调用顺序。** 结构一变，测试先碎。

## 练习

1. 把上面的代码放到一个空的 Java 项目里跑通。然后增加一个场景：库存刚好等于购买数量，应当成功。
2. 再增加失败场景：`orders.save` 抛出运行时异常时，是否还应该通知用户？先看当前实现实际会怎样，再决定期望。如果实现与你希望的业务不一致，记下它——这可能是下一章重构或一次行为变更要处理的问题，不要在测试里「将错就错」却不标明。
3. 用手工内存实现替换掉 `Inventory` 的 mock，重写「库存足够则扣减」的测试。比较两种写法的可读性。

## 小结

JUnit 5 负责组织与断言，Mockito 或手工假对象负责隔离依赖，构造器注入把两者接到生产代码上。先把这一套跑通，测试金字塔里的底层才会真的存在，而不是停留在概念上。

下一篇：[TDD 与覆盖率](03-03-TDD与覆盖率.md)。
