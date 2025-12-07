# ReactivePersonRepositoryIntegrationTest 测试说明书

## 概述

本测试类全面验证了 Spring Data MongoDB 反应式仓库的功能，展示了使用 Project Reactor 进行异步数据操作、使用尾游标（Tailable Cursor）进行流式监听、以及延迟参数等高级功能。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式 CRUD** | 验证 Mono/Flux 异步操作 |
| **计数和插入** | 验证链式计数→插入→计数操作 |
| **查询衍生** | 验证方法名推导的反应式查询 |
| **Tailable Cursor** | 验证对 capped 集合的实时监听 |
| **延迟参数** | 验证 Mono 参数的延迟执行 |

## 技术栈

- **Spring Data MongoDB Reactive**
- **Project Reactor**（Mono、Flux、StepVerifier）
- **MongoDB Tailable Cursor**

## 前置操作

```java
@BeforeEach
void setUp() {
    // 创建 capped 集合
    operations.createCollection(Person.class, 
        CollectionOptions.empty()
            .size(1024 * 1024)
            .maxDocuments(100)
            .capped())
        .as(StepVerifier::create)
        .expectNextCount(1)
        .verifyComplete();
    
    // 插入 4 条初始数据
}
```

## 核心测试用例

### 1. `shouldInsertAndCountData()` - 链式计数和插入

```java
@Test
void shouldInsertAndCountData() {
    repository.count()                      // 4
        .doOnNext(System.out::println)      // print: 4
        .thenMany(repository.saveAll(...))  // save 2 new
        .last()
        .flatMap(v -> repository.count())   // 6
        .doOnNext(System.out::println)      // print: 6
        .as(StepVerifier::create)
        .expectNext(6L)
        .verifyComplete();
}
```

### 2. `shouldPerformConversionBeforeResultProcessing()` - 流式处理

```java
@Test
void shouldPerformConversionBeforeResultProcessing() {
    repository.findAll()
        .doOnNext(System.out::println)
        .as(StepVerifier::create)
        .expectNextCount(4)
        .verifyComplete();
}
```

### 3. `shouldStreamDataWithTailableCursor()` - Tailable Cursor

**概念**：Tailable Cursor 是 MongoDB 特性，用于在 capped 集合上进行实时监听。

```java
@Test
void shouldStreamDataWithTailableCursor() throws Exception {
    Queue<Person> people = new ConcurrentLinkedQueue<>();
    
    var disposable = repository.findWithTailableCursorBy()
        .doOnNext(people::add)
        .subscribe();
    
    Thread.sleep(100);
    
    // 插入新数据，流会实时发出
    repository.save(new Person("Tuco", "Salamanca", 33))
        .as(StepVerifier::create)
        .expectNextCount(1)
        .verifyComplete();
    
    Thread.sleep(100);
    disposable.dispose();  // 停止监听
    
    assertThat(people).hasSize(6);  // 4 + 2 新增
}
```

**工作原理**：
- Capped 集合有固定大小和最大文档数
- Tailable Cursor 保持开放，新文档插入时实时发出
- 适用于日志流、实时数据监听

### 4. `shouldQueryDataWithQueryDerivation()` - 查询衍生

```java
@Test
void shouldQueryDataWithQueryDerivation() {
    repository.findByLastname("White")
        .as(StepVerifier::create)
        .expectNextCount(2)
        .verifyComplete();
}
```

### 5. `shouldLimitResultSize()` - 结果限制

```java
@Test
void shouldLimitResultSize() {
    repository.findByLastname("White", Limit.of(1))
        .as(StepVerifier::create)
        .expectNextCount(1)
        .verifyComplete();
}
```

### 6. `shouldQueryDataWithDeferredQueryDerivation()` - 延迟参数

```java
@Test
void shouldQueryDataWithDeferredQueryDerivation() {
    repository.findByLastname(Mono.just("White"))
        .as(StepVerifier::create)
        .expectNextCount(2)
        .verifyComplete();
}
```

### 7. `shouldQueryDataWithMixedDeferredQueryDerivation()` - 混合参数

```java
@Test
void shouldQueryDataWithMixedDeferredQueryDerivation() {
    repository.findByFirstnameAndLastname(
        Mono.just("Walter"), 
        "White"  // 同步参数
    ).as(StepVerifier::create)
    .expectNextCount(1)
    .verifyComplete();
}
```

## 实体结构

```java
@Document
public class Person {
    @Id private String id;
    private String firstname;
    private String lastname;
    private int age;
}
```

## MongoDB Capped 集合

```java
CollectionOptions.empty()
    .size(1024 * 1024)      // 1MB 大小限制
    .maxDocuments(100)      // 最多 100 个文档
    .capped()               // 启用 capped
```

**特点**：
- FIFO（先进先出）数据结构
- 达到大小/数量限制时自动删除旧数据
- 适合日志、时间序列数据

## Tailable Cursor 原理

```
MongoDB 实时监听
    ↓
new document → cursor updates
    ↓
Flux emits → doOnNext
    ↓
应用层接收
```

## 关键概念

| 概念 | 说明 |
|------|------|
| **Mono<T>** | 0 或 1 个元素的异步流 |
| **Flux<T>** | 0-N 个元素的异步流 |
| **Tailable Cursor** | MongoDB capped 集合的流式监听 |
| **Limit** | 轻量级结果限制 |
| **延迟参数** | Mono/Flux 作为查询参数 |

## 执行环境

- MongoDB Testcontainers
- JUnit 5 + Reactor Test
- `@DataMongoTest`

## 要点总结

- 反应式仓库提供异步非阻塞操作
- Tailable Cursor 支持实时数据监听
- 延迟参数支持复杂异步依赖
- StepVerifier 完整验证异步流
- Capped 集合适合流式数据场景
