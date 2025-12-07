# ReactiveMongoTemplateIntegrationTest 测试说明书

## 概述

本测试类验证了 Spring Data MongoDB 的反应式操作模板（ReactiveMongoTemplate）功能，展示了使用低级别的反应式 API 进行数据库操作。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式插入** | 验证使用 Flux 批量插入数据 |
| **反应式计数** | 验证异步计数操作 |
| **链式操作** | 验证 Reactor 操作符的链式组合 |

## 核心测试

### `shouldInsertAndCountData()` - 计数和插入链式操作

```java
@Test
void shouldInsertAndCountData() {
    var count = template.count(new Query(), Person.class)
        .doOnNext(System.out::println)  // print: 4
        .thenMany(template.insertAll(
            Arrays.asList(
                new Person("Hank", "Schrader", 43),
                new Person("Mike", "Ehrmantraut", 62)
            )
        ))
        .last()
        .flatMap(v -> template.count(new Query(), Person.class))
        .doOnNext(System.out::println);  // print: 6
    
    count.as(StepVerifier::create)
        .expectNext(6L)
        .verifyComplete();
}
```

## 前置操作

```java
@BeforeEach
void setUp() {
    template.dropCollection(Person.class)
        .as(StepVerifier::create)
        .verifyComplete();
    
    template.insertAll(Flux.just(
        new Person("Walter", "White", 50),
        new Person("Skyler", "White", 45),
        new Person("Saul", "Goodman", 42),
        new Person("Jesse", "Pinkman", 27)
    ).collectList())
        .as(StepVerifier::create)
        .expectNextCount(4)
        .verifyComplete();
}
```

## 执行流程

```
初始：4 条记录
    ↓
count()：4
    ↓ 打印 4
    ↓
insertAll(2条)：插入 2 条新数据
    ↓
last()：获取最后一条
    ↓
count()：6
    ↓ 打印 6
    ↓
StepVerifier 验证
```

## ReactiveMongoTemplate 方法

| 方法 | 返回类型 | 说明 |
|------|---------|------|
| `count()` | `Mono<Long>` | 计数文档 |
| `insertAll()` | `Flux<T>` | 批量插入 |
| `dropCollection()` | `Mono<Void>` | 删除集合 |

## 关键概念

| 概念 | 说明 |
|------|------|
| **ReactiveMongoTemplate** | 低级别反应式操作 API |
| **Mono<T>** | 单值或空的异步流 |
| **Flux<T>** | 多值异步流 |
| **StepVerifier** | 异步流测试工具 |

## 与 Repository 接口的区别

| 特性 | Template | Repository |
|------|----------|-----------|
| 级别 | 低级别 | 高级别 |
| 灵活性 | 高 | 受限 |
| 代码量 | 多 | 少 |
| 使用场景 | 复杂操作 | 标准 CRUD |

## 要点总结

- ReactiveMongoTemplate 提供灵活的低级别 API
- 支持 Reactor 完整的操作符链
- 适合复杂的数据库操作
- StepVerifier 支持详细的异步验证
