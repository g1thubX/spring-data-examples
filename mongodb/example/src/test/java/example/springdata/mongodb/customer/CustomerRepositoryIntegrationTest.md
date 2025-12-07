# CustomerRepositoryIntegrationTest 测试说明书

## 概述

本测试类全面验证了 Spring Data MongoDB 的核心功能。它展示了使用 MongoDB 仓库进行 CRUD 操作、高级查询（Querydsl、Limit、Stream）以及地理空间查询的完整实现。通过 Testcontainers 提供真实的 MongoDB 环境。

## 测试目标

| 目标 | 描述 |
|------|------|
| **ID 自动生成** | 验证 MongoDB ObjectId 的自动生成 |
| **Querydsl 排序** | 验证类型安全的查询排序 |
| **结果限制** | 验证 Limit 限制查询结果数量 |
| **流式处理** | 验证使用 Java Stream 处理大量数据 |
| **地理空间查询** | 验证基于地理位置的范围查询 |

## 技术栈

### 核心框架
- **Spring Data MongoDB**：MongoDB 仓库和操作
- **MongoDB**：文档数据库（Testcontainers）
- **Querydsl**：类型安全的查询
- **Spring Data Limit**：结果限制
- **Java Stream API**：流式数据处理

## 测试环境配置

### Testcontainers 容器

```java
@Container
private static MongoDBContainer mongoDBContainer = 
    MongoContainers.getDefaultContainer();

@DynamicPropertySource
static void setProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.data.mongodb.uri", 
        mongoDBContainer::getReplicaSetUrl);
}
```

**作用**：
- 启动 MongoDB 容器
- 自动配置连接参数
- 支持副本集

### 注解说明

```java
@Testcontainers          // 启用 Testcontainers 支持
@DataMongoTest           // MongoDB 测试配置
```

## 前置操作

### setUp() - 数据初始化

```java
@BeforeEach
void setUp() {
    repository.deleteAll();  // 清空所有数据
    
    // 保存测试数据
    dave = repository.save(new Customer("Dave", "Matthews"));
    oliver = repository.save(new Customer("Oliver August", "Matthews"));
    carter = repository.save(new Customer("Carter", "Beauford"));
}
```

**初始化数据**：
```
Customer 对象：
1. Dave Matthews
2. Oliver August Matthews
3. Carter Beauford
```

## 核心测试用例

### 1. `setsIdOnSave()` - ID 自动生成

**测试目标**：验证 MongoDB ObjectId 的自动分配

**方法**：
```java
public interface CustomerRepository extends MongoRepository<Customer, String> {
    // MongoDB 自动处理 ID 生成
}
```

**测试操作**：
```java
@Test
void setsIdOnSave() {
    var dave = repository.save(new Customer("Dave", "Matthews"));
    assertThat(dave.getId()).isNotNull();
}
```

**执行流程**：
```
Customer 对象（无 ID）
    ↓
repository.save()
    ↓
MongoDB 自动生成 ObjectId
    ↓
返回带 ID 的对象
```

**ID 特性**：
- 类型：MongoDB ObjectId（String 表示）
- 唯一性：全局唯一
- 包含时间戳、机器码、进程号、计数器

---

### 2. `findCustomersUsingQuerydslSort()` - Querydsl 排序

**特点**：
- 类型安全的查询
- 编译时检查字段名
- 避免字符串硬编码错误

**方法签名**：
```java
List<Customer> findByLastname(String lastname, Sort sort);
```

**测试操作**：
```java
@Test
void findCustomersUsingQuerydslSort() {
    // 使用 Querydsl 创建类型安全的排序
    var customer = QCustomer.customer;  // Q 对象，对应实体元数据
    var result = repository.findByLastname(
        "Matthews",
        new QSort(customer.firstname.asc())  // 按 firstname 升序
    );
    
    assertThat(result).hasSize(2);
    assertThat(result.get(0)).isEqualTo(dave);      // Dave
    assertThat(result.get(1)).isEqualTo(oliver);    // Oliver
}
```

**Querydsl 优势**：
```java
// 类型安全（Querydsl）
new QSort(customer.firstname.asc())

// vs 字符串方式
Sort.by(Direction.ASC, "firstname")  // 易出错
```

**生成的排序**：
```
WHERE lastname = 'Matthews'
ORDER BY firstname ASC
```

**结果**：
- Dave Matthews（D < O）
- Oliver August Matthews

---

### 3. `limitResultSize()` - 结果限制

**特点**：
- 轻量级的结果限制
- 相比 Pageable 更简洁
- 只关心数量，不涉及分页

**方法签名**：
```java
List<Customer> findByLastname(String lastname, Limit limit);
```

**测试操作**：
```java
@Test
void limitResultSize() {
    var result = repository.findByLastname("Matthews", Limit.of(1));
    assertThat(result).hasSize(1);  // 只返回 1 条
}
```

**执行流程**：
```
匹配条件：lastname = 'Matthews'（2 条记录）
    ↓
Limit.of(1)：只取第 1 条
    ↓
返回结果集：1 条记录
```

### 4. `findCustomersAsStream()` - 流式处理

**特点**：
- 使用 Java Stream API
- 允许大数据集处理
- 支持自动关闭资源

**方法签名**：
```java
Stream<Customer> findAllByCustomQueryWithStream();
```

**测试操作**：
```java
@Test
void findCustomersAsStream() {
    try (var result = repository.findAllByCustomQueryWithStream()) {
        result.forEach(System.out::println);  // 逐条处理
    }
}
```

**执行流程**：
```
查询返回 Stream<Customer>
    ↓
forEach() 逐条打印
    ↓
try-with-resources 自动关闭流
```

**Stream 优势**：
- 数据库链接保持打开直到全部消费
- 避免加载整个结果集到内存
- 适合大数据集处理

---

### 5. `exposesGeoSpatialFunctionality()` - 地理空间查询

**特点**：
- 基于地理坐标的查询
- 计算距离并排序
- 支持距离单位转换

**测试步骤**：

**步骤 1：创建地理索引**
```java
var indexDefinition = new GeospatialIndex("address.location");
indexDefinition.getIndexOptions().put("min", -180);
indexDefinition.getIndexOptions().put("max", 180);
operations.indexOps(Customer.class).ensureIndex(indexDefinition);
```

**步骤 2：保存带位置的数据**
```java
var ollie = new Customer("Oliver", "Gierke");
ollie.setAddress(new Address(
    new Point(52.52548, 13.41477)  // Berlin 坐标
));
ollie = repository.save(ollie);
```

**步骤 3：执行地理查询**
```java
var referenceLocation = new Point(52.51790, 13.41239);  // 查询起点
var oneKilometer = new Distance(1, Metrics.KILOMETERS);  // 搜索范围

var result = repository.findByAddressLocationNear(
    referenceLocation, 
    oneKilometer
);
```

**步骤 4：验证结果**
```java
assertThat(result.getContent()).hasSize(1);

var distanceToFirstStore = result.getContent().get(0).getDistance();
assertThat(distanceToFirstStore.getMetric())
    .isEqualTo(Metrics.KILOMETERS);
assertThat(distanceToFirstStore.getValue())
    .isCloseTo(0.862, offset(0.001));  // 约 862 米
```

## 实体结构

### Customer 实体

```java
@Document(collection = "customers")
public class Customer {
    @Id
    private String id;              // MongoDB ObjectId
    
    private String firstname;
    private String lastname;
    private Address address;        // 嵌入式文档
}
```

### Address 嵌入式文档

```java
public class Address {
    private Point location;         // GeoJSON Point
    
    public Address(Point location) {
        this.location = location;
    }
}
```

### Point（地理坐标）

```java
new Point(latitude, longitude)
new Point(52.52548, 13.41477)  // Berlin
```

## MongoDB 查询方法

### 仓库接口

```java
public interface CustomerRepository extends MongoRepository<Customer, String> {
    
    // 基础查询
    List<Customer> findByLastname(String lastname);
    
    // 带排序
    List<Customer> findByLastname(String lastname, Sort sort);
    
    // 带限制
    List<Customer> findByLastname(String lastname, Limit limit);
    
    // 流式查询
    Stream<Customer> findAllByCustomQueryWithStream();
    
    // 地理空间查询
    GeoResults<Customer> findByAddressLocationNear(Point location, Distance distance);
}
```

## 高级概念

### Querydsl 元模型（Q 对象）

```java
// QCustomer 是由 APT（Annotation Processing Tool）生成的元模型
QCustomer customer = QCustomer.customer;

// 提供类型安全的属性访问
customer.firstname      // StringPath
customer.lastname       // StringPath
customer.address        // EntityPathBase<Address>
```

### 地理空间查询原理

```
创建索引：2d 或 2dsphere
    ↓
MongoDB 优化空间查询
    ↓
使用球面距离公式（haversine）
    ↓
返回距离排序的结果
```

### Offset.offset(value)

```java
// 浮点数比较时的精度容差
offset(0.001)  // 允许 ±0.001 的误差
```

## 测试数据分析

### 地理坐标

```
Oliver 的位置：52.52548, 13.41477（Berlin）
查询起点：52.51790, 13.41239（Berlin 另一点）
距离：约 862 米

实际计算：
Δlat = 52.52548 - 52.51790 = 0.00758
Δlon = 13.41477 - 13.41239 = 0.00238

使用 Haversine 公式：
distance ≈ 0.862 km = 862 m
```

## MongoDB 特有特性

### 文档存储

```javascript
{
  "_id": ObjectId(...),
  "firstname": "Dave",
  "lastname": "Matthews",
  "address": {
    "location": {
      "type": "Point",
      "coordinates": [13.41477, 52.52548]  // [lon, lat]
    }
  }
}
```

### GeoJSON 格式

MongoDB 使用 GeoJSON 标准存储地理数据：
```json
{
  "type": "Point",
  "coordinates": [longitude, latitude]
}
```

**注意**：坐标顺序是 [经度, 纬度]，与常见的 [纬度, 经度] 相反！

## 性能特点

| 操作 | 时间复杂度 | 说明 |
|------|----------|------|
| `save()` | O(1) | 无序插入 |
| `findByLastname()` | O(n) | 全表扫描（除非有索引） |
| `findByAddressLocationNear()` | O(log n) | 地理索引加速 |
| `Stream` 查询 | O(1) 内存 | 流式处理，常数内存 |

## 断言方法

```java
// 大小验证
assertThat(result).hasSize(1);

// 包含性验证
assertThat(result.get(0)).isEqualTo(dave);

// 浮点数精度验证
assertThat(value).isCloseTo(0.862, offset(0.001));
```

## 执行环境

- **数据库**：MongoDB（Testcontainers）
- **测试框架**：JUnit 5 + Testcontainers
- **Spring Boot**：`@DataMongoTest`

## 关键学习点

1. **MongoDB 文档存储**：与关系数据库的区别
2. **ObjectId**：MongoDB 的自动 ID 生成
3. **Querydsl**：类型安全的查询构建
4. **地理空间**：GIS 功能的应用
5. **流式处理**：大数据集的高效处理

## 要点总结

- **灵活存储**：MongoDB 的灵活文档模型
- **丰富查询**：支持多种查询方式
- **地理功能**：内置的地理空间查询
- **性能优化**：多种查询方式适配不同场景
- **类型安全**：Querydsl 提供编译时安全性

## 扩展知识

- **Aggregation Pipeline**：MongoDB 聚合框架
- **Transactions**：MongoDB 事务支持
- **Change Streams**：实时数据监听
- **Text Search**：全文搜索功能
