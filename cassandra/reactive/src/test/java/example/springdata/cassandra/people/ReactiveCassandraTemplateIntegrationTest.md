# ReactiveCassandraTemplateIntegrationTest 测试说明书

## 概述

本测试类验证了 Spring Data Cassandra 中反应式编程模型的核心功能。它展示了使用 `ReactiveCassandraTemplate` 和 Project Reactor 框架进行非阻塞的数据操作，包括数据插入、计数和链式操作。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式数据操作** | 验证使用 Reactor 类型（`Mono`、`Flux`）进行异步数据库操作 |
| **操作链式组合** | 验证通过 Reactor 操作符链式组合多个数据库操作 |
| **数据持久化** | 验证数据的正确插入、截断和恢复 |
| **副作用处理** | 验证在响应式流中执行 side effects（如打印）的功能 |
| **计数和统计** | 验证实时数据计数的准确性 |

## 核心概念

### Reactor 类型系统
| 类型 | 说明 | 特点 |
|------|------|------|
| **Mono<T>** | 发出 0 或 1 个元素的响应式流 | 适用于单个异步操作，如 `count()` 或 `insert()` 的完成 |
| **Flux<T>** | 发出 0 到多个元素的响应式流 | 适用于序列数据操作，如批量数据处理 |

## 测试类组成

### 资源注入
- **ReactiveCassandraTemplate**：Spring 提供的反应式 Cassandra 操作模板，支持 Reactor 类型

### 前置操作（@BeforeEach setUp）

```java
void setUp() {
    var truncateAndInsert = template.truncate(Person.class)      // 清空表（Mono<Void>）
        .thenMany(Flux.just(4个Person对象))                      // 转为发出4个元素的 Flux
        .flatMap(template::insert);                              // 对每个 Person 执行 insert
    
    truncateAndInsert.as(StepVerifier::create)                   // 转为 StepVerifier 进行验证
        .expectNextCount(4)                                       // 期望接收4次 onNext 事件
        .verifyComplete();                                        // 验证成功完成
}
```

**作用**：
- 清空 person 表
- 插入4条测试数据
- 使用 `StepVerifier` 验证所有异步操作成功完成

**测试数据**：
```
Walter White, 50
Skyler White, 45
Saul Goodman, 42
Jesse Pinkman, 27
```

### 核心测试用例

#### `shouldInsertAndCountData()` - 插入与计数链式操作

**测试目标**：验证在单个反应式流中执行计数→插入→计数的链式操作

**操作流程**：
```
1. count()                                  // 计数当前记录（应为4）
   ↓
2. doOnNext(System.out::println)            // 打印第一个计数（副作用：输出 4）
   ↓
3. thenMany(Flux.just(2个新Person))         // 转为发出2个新元素的 Flux
   ↓
4. flatMap(template::insert)                // 对每个新 Person 执行插入
   ↓
5. last()                                   // 获取最后一条插入的记录
   ↓
6. flatMap(v -> count())                    // 再次计数（应为6）
   ↓
7. doOnNext(System.out::println)            // 打印第二个计数（副作用：输出 6）
```

**执行特点**：
- **非阻塞**：整个操作链不会阻塞线程
- **懒加载**：直到 `StepVerifier::create` 后才开始执行
- **背压管理**：Reactor 框架自动处理数据流的背压（backpressure）

**验证步骤**：
```java
saveAndCount.as(StepVerifier::create)
    .expectNext(6L)              // 期望最终计数为 6
    .verifyComplete();           // 验证流完整结束
```

**预期输出**：
```
4                               // 首次计数
6                               // 二次计数
```

**工作原理**：
1. `count()` 返回 `Mono<Long>` - 计算所有记录数
2. `doOnNext()` 是一个 peek 操作，执行副作用但不改变流内容
3. `thenMany()` 将 `Mono` 转换为 `Flux`，在前一个 `Mono` 完成后发出指定元素
4. `flatMap()` 对每个元素执行异步操作，并扁平化结果
5. `last()` 获取最后一个元素并返回 `Mono`
6. `as(StepVerifier::create)` 启动响应式流并进行验证

## 技术架构

### 涉及的框架

| 框架 | 角色 |
|------|------|
| **Spring Data Cassandra** | 提供 `ReactiveCassandraTemplate` |
| **Project Reactor** | 提供反应式编程基础（`Mono`、`Flux`、操作符） |
| **Cassandra Java Driver** | 底层数据库驱动，支持异步操作 |
| **JUnit 5 with StepVerifier** | 异步测试框架 |

### 核心 Reactor 操作符

| 操作符 | 作用 | 返回类型 |
|-------|------|---------|
| `truncate()` | 清空表 | `Mono<Void>` |
| `insert()` | 插入单条记录 | `Mono<Entity>` |
| `count()` | 计数所有记录 | `Mono<Long>` |
| `thenMany()` | Mono 完成后发出元素 | `Flux<T>` |
| `flatMap()` | 对每个元素进行异步变换 | `Flux<U>` / `Mono<U>` |
| `last()` | 获取最后一个元素 | `Mono<T>` |
| `doOnNext()` | 对每个元素执行副作用 | 不变 |
| `verifyComplete()` | 验证流正确完成 | 同步阻塞验证 |

## StepVerifier 验证机制

`StepVerifier` 是 Reactor Test 库提供的工具，用于测试响应式流：

```java
saveAndCount.as(StepVerifier::create)
    .expectNext(6L)              // 验证期望下一个值为 6L
    .verifyComplete();           // 验证流完整完成，无错误
```

**关键方法**：
- `expectNext(value)`：期望流中下一个发出的值
- `expectNextCount(n)`：期望流发出 n 个值，不关心具体值
- `verifyComplete()`：验证流正常完成
- `verifyError()`：验证流以错误结束

## 实体结构

```java
Person {
    String firstname;
    String lastname;
    int age;
}
```

## 异步执行流程分析

### 时间线：
```
时间 0ms     时间 T1ms          时间 T2ms         时间 T3ms
│            │                  │                 │
└─ count()   └─ flatMap insert  └─ last()         └─ verifyComplete
   "4"          (2个对象)           │
               side effect        count()
               print "4"          "6"
                                 side effect
                                 print "6"
```

## 性能特点

1. **非阻塞 I/O**：不占用线程等待数据库响应
2. **背压管理**：自动处理数据流的速率匹配
3. **内存高效**：流式处理，不需要一次性加载所有数据
4. **并发友好**：可在同一线程处理多个并发操作

## 常见模式

### 1. 错误处理
```java
operation.onErrorResume(e -> Mono.empty())  // 错误时返回空
operation.onErrorReturn(defaultValue)       // 错误时返回默认值
```

### 2. 超时控制
```java
operation.timeout(Duration.ofSeconds(5))    // 5秒超时
```

### 3. 重试逻辑
```java
operation.retry(3)                          // 失败时重试3次
```

## 执行环境

- **测试框架**：JUnit 5 + StepVerifier
- **Spring Boot 环境**：`@SpringBootTest` 启动反应式应用上下文
- **Cassandra 配置**：通过 `@CassandraKeyspace` 配置测试环境

## 要点总结

1. **反应式模型**：所有操作都返回 `Mono` 或 `Flux`，不产生阻塞
2. **链式组合**：使用操作符链式组合多个异步操作
3. **惰性执行**：订阅前不执行任何操作
4. **声明式**：使用声明式 API 描述数据流处理逻辑
5. **可测试**：`StepVerifier` 提供了完整的异步测试能力

## 扩展知识

- **Project Reactor**：遵循 Reactive Streams 规范
- **背压（Backpressure）**：消费者可以告知生产者其处理能力
- **热流 vs 冷流**：此测试中的流是冷流，每个订阅者都会得到独立的数据序列
- **调度器（Scheduler）**：可以指定操作执行的线程
