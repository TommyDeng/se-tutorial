# 04 设计原则（SOLID）

SOLID 是五条面向对象设计原则的首字母组合，由罗伯特·C·马丁（Robert C. Martin）等人普及。它们不是法律，而是针对「怎样让软件在需求变化时还能改得动」的经验总结。

本教程强调两件事：第一，要能用自己的例子讲清每条原则在防止哪种痛苦；第二，要知道何时不要机械套用。原则用过头，会造成大量无谓的接口和间接层，阅读成本反而上升。

五条原则是：

- S：单一职责原则（Single Responsibility Principle，SRP）
- O：开闭原则（Open-Closed Principle，OCP）
- L：里氏替换原则（Liskov Substitution Principle，LSP）
- I：接口隔离原则（Interface Segregation Principle，ISP）
- D：依赖倒置原则（Dependency Inversion Principle，DIP）

例子会用 Java，场景取自订单类业务和家庭设备（例如「打开灯」「读取温度」）。小规模软件即服务同样适用。

## 本章目录

1. [单一职责与开闭](04-01-SRP与OCP.md)
2. [里氏替换、接口隔离与依赖倒置](04-02-LSP-ISP-DIP.md)
3. [如何不机械套用](04-03-如何不机械套用.md)
