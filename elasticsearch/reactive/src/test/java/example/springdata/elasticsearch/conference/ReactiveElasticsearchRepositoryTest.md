# ReactiveElasticsearchRepositoryTest 测试说明书

## 概述

本测试类验证了 Spring Data Elasticsearch 的反应式仓库（Reactive Repository）功能。它展示了使用 Project Reactor 类型（`Flux`、`Mono`）进行异步全文搜索操作，并通过 Testcontainers 提供真实的 Elasticsearch 9.0.3 环境。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式搜索** | 验证使用 Reactor 类型进行非阻塞搜索操作 |
| **异步结果处理** | 验证异步接收和处理搜索结果 |
| **查询衍生方法** | 验证基于方法名自动生成的反应式查询 |
| **StepVerifier 测试** | 验证异步流的正确性 |

## 技术栈

### 核心框架
- **Spring Data Elasticsearch Reactive**：反应式仓库支持
- **Project Reactor**：`Flux`、`Mono`、操作符
- **Elasticsearch 9.0.3**：搜索引擎（通过 Testcontainers）
- **Reactor Test（StepVerifier）**：异步流验证

## 测试环境配置

### Testcontainers 集成

```java
@Container
private static final ElasticsearchContainer container = 
    new ElasticsearchContainer(
        DockerImageName.parse("docker.elastic.co/elasticsearch/elasticsearch:9.0.3")
    )
    .withPassword("foobar")
    .withReuse(true);
```

### 反应式客户端配置

```java
@Configuration
static class TestConfiguration extends ReactiveElasticsearchConfiguration {
    @Override
    public ClientConfiguration clientConfiguration() {
        return ClientConfiguration.builder()
            .connectedTo(container.getHttpHostAddress())
            .usingSsl(container.createSslContextFromCa())
            .withBasicAuth("elastic", "foobar")
            .build();
    }
}
```

### 资源注入

```java
@Autowired ConferenceRepository repository;  // 反应式仓库接口
```

## 核心测试用例

### `textSearch()` - 反应式文本搜索

**测试目标**：验证使用反应式仓库接口进行全文搜索

**方法签名**：
```java
Flux<Conference> findAllByKeywordsContainsAndDateAfter(String keywords, String date);
```

**查询逻辑**：
- `KeywordsContains`：keywords 字段包含指定关键词
- `DateAfter`：date 字段大于或等于指定日期
- 返回反应式 `Flux<Conference>`

**测试操作**：
```java
var expectedDate = "2014-10-29";
var expectedWord = "java";

// 执行反应式查询，返回 Flux<Conference>
repository.findAllByKeywordsContainsAndDateAfter(expectedWord, expectedDate)
    .as(StepVerifier::create)                // 订阅并创建验证器
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))  // 验证第1个
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))  // 验证第2个
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))  // 验证第3个
    .verifyComplete();                       // 验证完成
```

**操作流程**：
```
Flux<Conference> 流
    ↓
发出第 1 个 Conference
    ├─ consumeNextWith 处理并验证
    ├─ verify() 检查条件
    ↓
发出第 2 个 Conference
    ├─ consumeNextWith 处理并验证
    ├─ verify() 检查条件
    ↓
发出第 3 个 Conference
    ├─ consumeNextWith 处理并验证
    ├─ verify() 检查条件
    ↓
流完成
    └─ verifyComplete() 验证成功完成
```

### 验证方法（verify）

```java
private void verify(Conference it, String expectedWord, String expectedDate) {
    // 验证关键词
    assertThat(it.getKeywords()).contains(expectedWord);
    
    // 验证日期
    try {
        assertThat(format.parse(it.getDate()))
            .isAfter(format.parse(expectedDate));
    } catch (ParseException e) {
        fail("Date parsing failed", e);
    }
}
```

**验证逻辑**：
- 每个返回的 Conference 对象的 keywords 必须包含 "java"
- 每个返回的 Conference 对象的 date 必须晚于 "2014-10-29"

## 反应式特性对比

### 与同步仓库的区别

| 特性 | 同步仓库 | 反应式仓库 |
|------|---------|----------|
| 返回类型 | `List<T>` | `Flux<T>` |
| 阻塞性 | 阻塞线程 | 非阻塞 |
| 并发效率 | 受线程数限制 | 高效处理多并发 |
| 测试方式 | 直接断言 | StepVerifier |
| 背压处理 | 无 | 自动处理 |

## 查询衍生方法（Query Derivation）

**方法名解析**：
```
findAllBy
  ↓ 返回所有匹配结果
Keywords
  ↓ keywords 字段
Contains
  ↓ 包含操作
And
  ↓ 逻辑与
Date
  ↓ date 字段
After
  ↓ 之后（大于等于）
```

**自动转换为 Elasticsearch 查询**：
```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "keywords": "java"
          }
        },
        {
          "range": {
            "date": {
              "gte": "2014-10-29"
            }
          }
        }
      ]
    }
  }
}
```

## StepVerifier 验证机制

### 核心方法

| 方法 | 作用 |
|------|------|
| `expectNext(value)` | 期望下一个值 |
| `expectNextCount(n)` | 期望 n 个值 |
| `consumeNextWith(consumer)` | 消费并处理下一个值 |
| `verifyComplete()` | 验证流正常完成 |
| `verifyError()` | 验证以错误结束 |
| `verifyTimeout()` | 验证超时 |

### 执行流程

```
订阅流
    ↓
按预定义的步骤验证
    ↓
如果所有步骤成功，返回成功
    ↓
如果任何步骤失败，抛出 AssertionError
```

## 数据结构

### Conference 实体

```java
Conference {
    String id;
    String title;
    String keywords;          // 可搜索字段
    String date;              // YYYY-MM-DD 格式
}
```

## 异步特性

### 非阻塞 I/O

- 查询不阻塞线程
- 结果异步到达
- 无需等待完整结果集

### 背压管理

- Reactor 自动处理背压
- 消费者可以控制接收速率
- 避免内存溢出

### 流式处理

- 结果流式到达
- 可对每个结果单独处理
- 相比一次加载整个结果集更高效

## 日期处理

```java
private static final SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");

// 解析日期字符串
Date parsedDate = format.parse("2014-10-29");

// 比较日期
assertThat(parsedDate).isAfter(anotherDate);
```

## Elasticsearch 版本

- **版本 9.0.3**：最新版本，提供最新特性和性能优化
- **向后兼容**：查询 DSL 与 8.x 基本兼容

## 容器管理

```java
@Container                              // 由 Testcontainers 管理
private static final ElasticsearchContainer container = ...
    .withReuse(true);                   // 跨测试复用容器
```

**生命周期**：
```
测试类加载
    ↓
容器启动
    ↓
所有测试方法运行
    ↓
容器停止（或复用）
```

## 错误处理

```java
.verifyError(IOException.class)        // 验证以特定异常结束
.verifyError()                         // 验证以任何异常结束
```

## 性能特点

1. **高吞吐量**：单线程处理多并发请求
2. **低延迟**：异步操作避免线程等待
3. **可扩展性**：内存使用相对恒定
4. **资源效率**：少量线程处理大量连接

## 执行环境

- **测试框架**：JUnit 5 + Reactor Test
- **Spring 环境**：`@SpringBootTest`
- **搜索引擎**：Elasticsearch 9.0.3 容器
- **网络隔离**：容器自动网络隔离

## 要点总结

1. **反应式优先**：所有操作返回 Flux/Mono
2. **异步非阻塞**：高效处理并发请求
3. **查询衍生**：方法名自动转换为查询
4. **完整验证**：StepVerifier 提供完整异步验证
5. **真实环境**：Testcontainers 提供真实搜索引擎

## 扩展知识

- **Project Reactor**：遵循 Reactive Streams 规范
- **背压**：消费者控制生产速率的机制
- **热流 vs 冷流**：此测试中为冷流，每次订阅独立执行
- **调度器**：可指定操作执行线程
