# ReactivePersonRepositoryIntegrationTest 测试说明书

## 概述

本测试类是针对 Cassandra 反应式仓库（Reactive Repository）的集成测试。它全面验证了使用 Spring Data Cassandra 的反应式仓库接口进行数据查询、计数和流处理的功能，展示了 Project Reactor 框架在实际数据访问层的应用。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式 CRUD 操作** | 验证使用 Reactor 类型（Mono/Flux）进行异步创建、读取、更新操作 |
| **查询衍生方法** | 验证基于方法名自动生成的查询功能 |
| **结果限制** | 验证使用 `Limit` 限制查询结果数量 |
| **字符串查询** | 验证使用 @Query 注解进行自定义查询 |
| **延迟参数** | 验证使用 Mono 作为查询参数进行延迟执行 |

## 技术栈

### 核心框架
- **Spring Data Cassandra Reactive**：反应式仓库支持
- **Project Reactor**：`Mono`、`Flux`、操作符
- **Cassandra Java Driver**：异步数据库驱动
- **JUnit 5 + Reactor Test**：测试框架

### 关键依赖库

| 库 | 用途 |
|----|------|
| `reactor.core.publisher.Flux` | 多元素异步序列 |
| `reactor.core.publisher.Mono` | 单元素或空异步操作 |
| `reactor.test.StepVerifier` | 异步流验证工具 |

## 测试前置操作（@BeforeEach）

```java
void setUp() {
    var deleteAndInsert = repository.deleteAll()  // 清空所有数据，返回 Mono<Void>
        .thenMany(repository.saveAll(              // 转为发出4个元素的 Flux
            Flux.just(
                new Person("Walter", "White", 50),
                new Person("Skyler", "White", 45),
                new Person("Saul", "Goodman", 42),
                new Person("Jesse", "Pinkman", 27)
            )
        ));
    
    deleteAndInsert.as(StepVerifier::create)
        .expectNextCount(4)                        // 验证4条记录插入成功
        .verifyComplete();
}
```

**作用**：
- 清空表确保测试隔离
- 插入4条初始测试数据
- 使用 StepVerifier 确保所有异步操作完成

### 测试数据
```
Person 对象：
  1. Walter White, 50 岁
  2. Skyler White, 45 岁
  3. Saul Goodman, 42 岁
  4. Jesse Pinkman, 27 岁
```

## 核心测试用例详解

### 1. `shouldInsertAndCountData()` - 插入与计数链式操作

**测试目标**：验证数据插入和实时计数的反应式链式操作

**操作流程**：
```
初始状态：4 条记录
    ↓
count()                                    // 第一次计数，应为 4
    ↓
doOnNext(System.out::println)             // 打印第一个计数
    ↓
thenMany(Flux.just(2个新Person))         // 发出 2 个新人物
    ↓
flatMap(repository::save)                 // 对每个新人物执行保存
    ↓
last()                                    // 获取最后保存的人物
    ↓
flatMap(v -> repository.count())          // 再次计数，应为 6
    ↓
doOnNext(System.out::println)             // 打印第二个计数
```

**验证**：
```java
.as(StepVerifier::create)
    .expectNext(6L)                        // 最终计数为 6
    .verifyComplete();                     // 流正常完成
```

**新增数据**：Hank Schrader (43), Mike Ehrmantraut (62)

**预期输出控制台**：
```
4
6
```

---

### 2. `shouldPerformConversionBeforeResultProcessing()` - 数据转换前处理

**测试目标**：验证查询结果在处理前已转换为实体对象

**关键点**：
- Cassandra 驱动的结果集数据行在 Flux 发出前转换为 Person 对象
- `doOnNext(System.out::println)` 会输出完整的 Person 对象
- 不是行对象，而是完整映射的实体

**操作**：
```java
repository.findAll()                      // 返回 Flux<Person>
    .doOnNext(System.out::println)        // 打印每个 Person（副作用）
    .as(StepVerifier::create)
    .expectNextCount(4)                   // 期望 4 个 Person
    .verifyComplete();
```

---

### 3. `shouldQueryDataWithQueryDerivation()` - 查询衍生

**测试目标**：验证通过方法名自动生成查询的功能

**方法签名**：
```java
Flux<Person> findByLastname(String lastname);
```

**查询逻辑**：
- 方法名 `findByLastname` 自动转换为 CQL WHERE 子句
- 等价于：`SELECT * FROM person WHERE lastname = ?`

**测试操作**：
```java
repository.findByLastname("White")        // 查询姓氏为 "White" 的人
    .as(StepVerifier::create)
    .expectNextCount(2)                   // 期望 2 条结果（Walter 和 Skyler）
    .verifyComplete();
```

**工作原理**：
- Spring Data 解析方法名，识别 `findBy` + 属性名 + 参数
- 自动生成对应的 CQL 查询
- 返回反应式 `Flux<Person>`

---

### 4. `limitResultSize()` - 结果数量限制

**测试目标**：验证使用 `Limit` 对象限制查询结果数量

**方法签名**：
```java
Flux<Person> findByLastname(String lastname, Limit limit);
```

**测试操作**：
```java
repository.findByLastname("White", Limit.of(1))
    .as(StepVerifier::create)
    .expectNextCount(1)                   // 只期望 1 条结果（虽然有 2 条匹配）
    .verifyComplete();
```

**特点**：
- `Limit` 是 Spring Data 提供的轻量级分页工具
- 相比 `Pageable` 更简洁，只关心数量限制
- 返回结果限制为 1 条，尽管有 2 条匹配

---

### 5. `shouldQueryDataWithStringQuery()` - 字符串查询

**测试目标**：验证使用 @Query 注解执行自定义查询字符串

**方法签名**：
```java
@Query("SELECT * FROM person WHERE firstname = :firstname AND lastname = :lastname")
Flux<Person> findByFirstnameAndLastname(String firstname, String lastname);
```

**测试操作**：
```java
repository.findByFirstnameAndLastname("Walter", "White")
    .as(StepVerifier::create)
    .expectNextCount(1)                   // 期望 1 条结果（仅 Walter White）
    .verifyComplete();
```

**工作原理**：
- @Query 注解指定完整的 CQL 查询字符串
- 参数通过 `:paramName` 的命名占位符映射
- 返回反应式 Flux，自动映射为 Person 对象

---

### 6. `shouldQueryDataWithDeferredQueryDerivation()` - 延迟参数查询

**测试目标**：验证使用 Mono 作为查询参数实现延迟执行

**方法签名**：
```java
Flux<Person> findByLastname(Mono<String> lastname);
```

**测试操作**：
```java
repository.findByLastname(Mono.just("White"))  // 参数本身是反应式的
    .as(StepVerifier::create)
    .expectNextCount(2)
    .verifyComplete();
```

**执行流程**：
```
Mono.just("White")                        // 延迟发出参数值
    ↓
当该值发出时，执行查询                     // 开始查询
    ↓
返回 Flux<Person>                         // 结果流
```

**优势**：
- 查询执行依赖于参数的异步提供
- 支持复杂的异步依赖链

---

### 7. `shouldQueryDataWithMixedDeferredQueryDerivation()` - 混合延迟参数

**测试目标**：验证同时使用同步和异步参数的查询

**方法签名**：
```java
Flux<Person> findByFirstnameAndLastname(Mono<String> firstname, String lastname);
```

**测试操作**：
```java
repository.findByFirstnameAndLastname(
    Mono.just("Walter"),                 // 异步参数
    "White"                              // 同步参数
).as(StepVerifier::create)
    .expectNextCount(1)                  // 期望 1 条结果
    .verifyComplete();
```

**特点**：
- 混合同步和异步参数
- Spring Data 自动处理参数的组合
- 等待异步参数，同步参数直接使用

## 数据映射

### Person 实体结构
```java
Person {
    @Id
    String id;                           // 自动生成的主键
    String firstname;
    String lastname;
    int age;
}
```

## 反应式编程核心概念

### 操作符说明

| 操作符 | 作用 | 示例 |
|--------|------|------|
| `deleteAll()` | 删除所有记录 | 返回 `Mono<Void>` |
| `saveAll()` | 批量保存 | 返回 `Flux<Person>` |
| `count()` | 计数 | 返回 `Mono<Long>` |
| `findAll()` | 查询所有 | 返回 `Flux<Person>` |
| `findByXxx()` | 条件查询 | 返回 `Flux<Person>` |
| `thenMany()` | 前一个完成后发出 | `Mono` → `Flux` |
| `last()` | 获取最后一个 | `Flux<T>` → `Mono<T>` |
| `doOnNext()` | 副作用处理 | 打印、日志等 |

## 验证机制

### StepVerifier 工作原理
```java
operation.as(StepVerifier::create)       // 创建验证器并订阅
    .expectNextCount(n)                  // 期望 n 个元素
    .expectNext(value)                   // 期望特定值
    .verifyComplete()                    // 验证成功完成
    .verifyError()                       // 验证以错误结束
```

## 并发与非阻塞特性

1. **异步执行**：所有数据库操作不阻塞线程
2. **背压管理**：Reactor 自动处理数据流速率
3. **链式组合**：多个异步操作通过操作符优雅组合
4. **资源效率**：少量线程处理多个并发操作

## 执行环境

- **Spring Boot Test**：`@SpringBootTest` 注解
- **Cassandra 容器**：`@CassandraKeyspace` 配置
- **JUnit 5**：现代化 Java 单元测试框架

## 常见使用模式

### 错误处理
```java
operation.onErrorResume(error -> Mono.empty())
operation.onErrorReturn(defaultValue)
operation.doOnError(error -> log.error(...))
```

### 超时
```java
operation.timeout(Duration.ofSeconds(5))
```

### 重试
```java
operation.retry(3)
operation.retryWhen(companion -> ...)
```

## 要点总结

1. **反应式优先**：所有操作都基于 Mono/Flux，避免阻塞
2. **声明式 API**：清晰描述数据流处理逻辑
3. **自动查询生成**：方法名推导降低代码量
4. **延迟执行**：支持异步参数的延迟查询
5. **易于测试**：StepVerifier 提供完整的异步测试能力

## 扩展内容

- **背压**：消费者控制生产速率
- **热流 vs 冷流**：此测试中均为冷流
- **调度器**：可指定操作执行线程
- **Reactive Streams 规范**：Reactor 遵循该规范

## 与块式仓库的对比

| 特性 | 块式仓库 | 反应式仓库 |
|------|---------|----------|
| 返回类型 | `List<T>`、`T` | `Flux<T>`、`Mono<T>` |
| 阻塞性 | 阻塞 | 非阻塞 |
| 吞吐量 | 受线程数限制 | 高并发效率 |
| 测试方式 | 直接断言 | StepVerifier |
