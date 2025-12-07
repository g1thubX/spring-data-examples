# UserDefinedTypeIntegrationTest 测试说明书

## 概述

本测试类验证了 Apache Cassandra 中用户定义类型（User-Defined Type, UDT）的支持。它展示了如何在 Spring Data Cassandra 中映射、存储和检索自定义复杂类型数据，包括映射型 UDT 和原始 UDT 两种方式。

## 测试目标

| 目标 | 描述 |
|------|------|
| **映射型 UDT 支持** | 验证 Java 对象与 Cassandra UDT 之间的自动映射能力 |
| **嵌套 UDT 处理** | 验证包含 UDT 字段的实体能正确存储和检索 |
| **集合中的 UDT** | 验证在集合（如 List）中存储 UDT 对象的功能 |
| **原始 UDT 操作** | 验证使用 Cassandra 驱动提供的原始 UDT 值对象进行操作 |

## 测试类组成

### 配置（Config 内部类）

```java
@Configuration
static class Config extends AbstractCassandraConfiguration {
    // Cassandra 连接配置
    - getPort(): 从系统属性读取端口
    - getContactPoints(): 从系统属性读取联系点
    - getKeyspaceName(): 返回 "example"
    - getLocalDataCenter(): 返回 "datacenter1"
    - getEntityBasePackages(): 扫描 Person 类所在包
    - getSchemaAction(): 使用 RECREATE 策略，每次重建 schema
}
```

### 资源注入
- **CassandraOperations**：低级别的 Cassandra 操作模板，用于手动数据操作
- **CassandraAdminOperations**：管理操作模板，用于获取元数据信息

### 前置操作（@BeforeEach）
在每个测试前清空 person 表，确保测试隔离

### 核心测试用例

#### 1. `insertMappedUdt()` - 映射型 UDT 插入和检索
- **目标**：验证 Java 对象中的 UDT 字段能正确映射到 Cassandra 的 UDT 类型
- **测试步骤**：
  1. 创建 Person 对象并设置基本属性：
     - id: 42
     - firstname: "Walter"
     - lastname: "White"
  2. 创建 Address UDT 对象：
     - street: "308 Negra Arroyo Lane"
     - zip: "87104"
     - city: "Albuquerque"
  3. 将 Address 赋值给 Person 的 current 字段
  4. 在 previous 字段的 List 中存储一个历史地址

- **操作流程**：
  ```
  operations.insert(person)          // 保存带有 UDT 的对象
    ↓
  SELECT * FROM person WHERE id=42   // 查询保存的数据
    ↓
  loaded = operations.selectOne(...)  // 加载到 Person 对象
  ```

- **验证**：
  - `loaded.getCurrent()` 与原 `person.getCurrent()` 相等
  - `loaded.getPrevious()` 包含原对象的所有历史地址

**工作原理**：
Spring Data Cassandra 通过 `@Tuple` 或 `@UserDefinedType` 注解自动识别 UDT 映射，在序列化时将 Java 对象转换为 UDT 值，在反序列化时还原为 Java 对象。

#### 2. `insertRawUdt()` - 原始 UDT 值处理
- **目标**：验证使用 Cassandra 驱动提供的原始 UDT 值对象进行数据操作的能力
- **测试步骤**：
  1. 获取 keyspace 元数据
  2. 从元数据中获取 "address" UDT 的定义
  3. 创建原始 UDT 值对象：
     ```java
     var address = keyspaceMetadata.getUserDefinedType("address").get();
     var udtValue = address.newValue();
     udtValue.setString("street", "308 Negra Arroyo Lane");
     udtValue.setString("zip", "87104");
     udtValue.setString("city", "Albuquerque");
     ```
  4. 将原始 UDT 值分配给 Person 对象的 alternative 字段
  5. 保存并查询验证

- **操作流程**：
  ```
  adminOperations.getKeyspaceMetadata()    // 获取 schema 信息
    ↓
  getUserDefinedType("address").get()      // 获取 UDT 定义
    ↓
  address.newValue()                       // 创建新的 UDT 值实例
    ↓
  operations.insert(person)                // 保存
  ```

- **验证**：
  - 查询出的 UDT 对象的 "zip" 字段值为 "87104"
  - 与 Cassandra 直接交互时的数据完整性得到验证

**工作原理**：
此方式使用 Cassandra 驱动的底层 API，允许开发者直接操作原始的 UDT 值对象，不需要 Java 对象映射。这在处理动态或复杂的 UDT 结构时很有用。

## 技术架构

### 核心概念

| 概念 | 说明 |
|------|------|
| **UDT（User-Defined Type）** | Cassandra 提供的自定义数据类型，类似于 SQL 中的复合类型，可以包含多个字段 |
| **映射型 UDT** | 通过 Spring Data 注解将 Java 类映射到 Cassandra UDT |
| **原始 UDT** | 使用 Cassandra 驱动 API 直接操作的低级 UDT 表示 |
| **KeyspaceMetadata** | Cassandra 元数据对象，包含 keyspace 的所有 schema 信息 |

### 涉及的依赖
- **Spring Data for Apache Cassandra**：提供了 ORM 映射
- **Cassandra Java Driver**：底层驱动程序，提供原始 API 访问
- **Cassandra Schema**：需要预先定义 UDT 和表结构

### 测试数据

#### 实体结构：
```java
Person {
  int id;                          // 主键
  String firstname;
  String lastname;
  Address current;                 // UDT 字段
  List<Address> previous;          // UDT 集合
  UdtValue alternative;            // 原始 UDT
}

Address UDT {
  String street;
  String zip;
  String city;
}
```

#### 测试用例数据：
```
Person(id=42):
  - firstname: "Walter"
  - lastname: "White"
  - current: Address(street="308 Negra Arroyo Lane", zip="87104", city="Albuquerque")
  - previous: [Address(street="12000 – 12100 Coors Rd SW", zip="87045", city="Albuquerque")]
```

## Spring Data 特性使用

1. **自动 Schema 创建**：`SchemaAction.RECREATE` 自动根据实体注解创建表和 UDT
2. **实体包扫描**：`getEntityBasePackages()` 指定扫描的包范围
3. **UDT 映射注解**：`@Tuple` 或 `@UserDefinedType` 标记 UDT 类
4. **元数据 API**：`CassandraAdminOperations.getKeyspaceMetadata()` 获取 schema 信息

## 执行环境

- **测试框架**：JUnit Jupiter（JUnit 5）
- **Spring Boot 环境**：`@SpringBootTest` 启动完整上下文
- **Cassandra 环境**：通过系统属性配置，通常由 Testcontainers 或本地 Cassandra 实例提供

## 关键操作说明

### 数据插入和查询

```java
// 映射型 UDT：自动转换
operations.insert(person);  // 自动将 Address 对象序列化为 UDT
var loaded = operations.selectOne("SELECT * FROM person WHERE id = 42", Person.class);

// 原始 UDT：手动管理
var udtValue = address.newValue();
udtValue.setString("zip", "87104");
person.setAlternative(udtValue);
operations.insert(person);
```

## 注意事项

1. **Schema 一致性**：映射的 Java 类必须与 Cassandra 中定义的 UDT 结构一致
2. **集合类型支持**：Spring Data Cassandra 支持在 UDT 中使用 `List`、`Set`、`Map` 等集合
3. **嵌套 UDT**：Cassandra 支持 UDT 嵌套，Spring Data 也能正确处理
4. **性能考虑**：UDT 在 Cassandra 中按值存储，频繁更新可能影响性能

## 扩展知识

1. **复杂数据建模**：UDT 提供了一种组织相关数据的方式，类似于对象关系映射（ORM）
2. **版本兼容性**：需要 Cassandra 2.1+ 支持 UDT 特性
3. **批量操作**：Spring Data Cassandra 支持批量插入含 UDT 的实体
4. **查询投影**：可以在查询时只选择 UDT 中的特定字段
