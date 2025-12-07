# ReactiveElasticsearchOperationsTest 测试说明书

## 概述

本测试类验证了 Spring Data Elasticsearch 反应式操作（ReactiveElasticsearchOperations）的核心功能。它展示了使用 Reactor 框架进行异步全文搜索和结果处理，并利用 Testcontainers 提供真实的 Elasticsearch 9.0.3 环境。

## 测试目标

| 目标 | 描述 |
|------|------|
| **反应式搜索操作** | 验证异步全文搜索功能 |
| **SearchHit 处理** | 验证搜索结果对象的正确处理 |
| **Criteria API 支持** | 验证反应式操作下的 Criteria 查询 |
| **异步流验证** | 验证使用 StepVerifier 进行异步结果验证 |

## 技术栈

### 核心框架
- **Spring Data Elasticsearch Reactive**：反应式操作模板
- **Project Reactor**：`Flux`、操作符
- **Elasticsearch 9.0.3**：搜索引擎（Testcontainers）
- **Reactor Test**：`StepVerifier` 异步验证工具

## 环境配置

### Testcontainers 容器

```java
@Container
private static final ElasticsearchContainer container = 
    new ElasticsearchContainer(
        DockerImageName.parse("docker.elastic.co/elasticsearch/elasticsearch:9.0.3")
    )
    .withPassword("foobar")
    .withReuse(true);
```

### 反应式配置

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
@Autowired ReactiveElasticsearchOperations operations;  // 低级别反应式操作
```

## 核心测试用例

### `textSearch()` - 反应式文本搜索操作

**测试目标**：验证使用 Criteria API 构建复杂查询并异步执行搜索

**查询构建**：
```java
var expectedDate = "2014-10-29";
var expectedWord = "java";

// 使用 Criteria API 构建查询条件
var query = new CriteriaQuery(
    new Criteria("keywords").contains(expectedWord)
        .and(new Criteria("date").greaterThanEqual(expectedDate))
);
```

**查询说明**：
- `keywords` 字段包含 "java"
- `date` 字段大于等于 "2014-10-29"
- 使用逻辑与组合条件

**执行反应式搜索**：
```java
// operations.search() 返回 Flux<SearchHit<Conference>>
operations.search(query, Conference.class)
    .as(StepVerifier::create)                          // 创建验证器
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))
    .consumeNextWith(it -> verify(it, expectedWord, expectedDate))
    .verifyComplete();
```

### SearchHit 对象

**结构说明**：
```java
SearchHit<Conference> {
    Conference content;        // 实际的会议对象
    float score;              // 搜索评分
    String id;                // 文档 ID
    // ... 其他元数据
}
```

**访问方法**：
```java
searchHit.getContent()        // 获取 Conference 对象
searchHit.getScore()          // 获取搜索评分
searchHit.getId()             // 获取文档 ID
```

### 验证方法

```java
private void verify(SearchHit<Conference> hit, String expectedWord, String expectedDate) {
    // 从 SearchHit 中提取 Conference 对象
    assertThat(hit.getContent().getKeywords())
        .contains(expectedWord);
    
    try {
        assertThat(format.parse(hit.getContent().getDate()))
            .isAfter(format.parse(expectedDate));
    } catch (ParseException e) {
        fail("Date parsing failed", e);
    }
}
```

**验证流程**：
```
SearchHit<Conference> 到达
    ↓
consumeNextWith 捕获
    ↓
verify() 检查内容
    ├─ 关键词验证
    └─ 日期验证
    ↓
如果验证失败，抛出 AssertionError
```

## 反应式操作与同步操作对比

### ElasticsearchOperations（同步）

```java
// 返回 List，阻塞线程
List<SearchHit<Conference>> results = 
    operations.search(query, Conference.class);
```

### ReactiveElasticsearchOperations（反应式）

```java
// 返回 Flux，非阻塞
Flux<SearchHit<Conference>> results = 
    operations.search(query, Conference.class);
```

| 特性 | 同步 | 反应式 |
|------|-----|--------|
| 返回类型 | `List<SearchHit<T>>` | `Flux<SearchHit<T>>` |
| 线程阻塞 | 是 | 否 |
| 内存消耗 | 加载整个结果集 | 流式处理 |
| 并发能力 | 受线程数限制 | 高效处理 |
| 背压 | 无 | 自动处理 |

## Criteria API 详解

### Criteria 构建

```java
new Criteria("fieldName")              // 选择字段
    .contains(value)                   // 操作
    .and(new Criteria(...))            // 逻辑组合
```

### 常用操作

| 操作 | 含义 | Elasticsearch 等价 |
|------|------|------------------|
| `contains()` | 包含 | `match` 查询 |
| `equals()` | 等于 | `term` 查询 |
| `greaterThanEqual()` | >= | `range` 查询 |
| `lessThan()` | < | `range` 查询 |
| `and()` | 逻辑与 | `bool` must |
| `or()` | 逻辑或 | `bool` should |

### 查询转换示例

```java
// Java DSL
new Criteria("keywords").contains("java")
    .and(new Criteria("date").greaterThanEqual("2014-10-29"))

// 转换为 Elasticsearch JSON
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

## StepVerifier 验证策略

### 基本流程

```
operation.as(StepVerifier::create)
    .consumeNextWith(action)            // 对每个元素执行操作
    .verifyComplete()                   // 验证完成
```

### 验证方法

| 方法 | 作用 |
|------|------|
| `expectNext(value)` | 期望特定值 |
| `expectNextCount(n)` | 期望 n 个值 |
| `consumeNextWith(consumer)` | 消费值并执行操作 |
| `verifyComplete()` | 验证正常完成 |
| `verifyError(exClass)` | 验证异常结束 |

## 实体结构

```java
Conference {
    String id;
    String title;
    String keywords;          // 全文搜索字段
    String date;              // YYYY-MM-DD 格式
    GeoPoint location;        // （可选）地理位置
}
```

## 索引和映射

### 索引名称

- `conference-index`：存储会议文档

### 字段映射

```
keywords  -> text 字段（分词、全文搜索）
date      -> keyword 字段（精确匹配）
location  -> geo_point 字段（地理空间）
```

## 性能特点

### 非阻塞优势

1. **高并发**：单线程处理多个查询
2. **内存高效**：流式处理，无需缓存整个结果
3. **吞吐量高**：高并发场景下性能优于同步
4. **可扩展**：线性扩展支持更多请求

### 背压管理

Reactor 自动处理背压，确保：
- 生产速率不超过消费速率
- 避免内存溢出
- 合理利用系统资源

## 异步执行流程

```
时刻 0          时刻 T1         时刻 T2         时刻 T3
│              │               │               │
Flux subscribe  Hit 1 到达      Hit 2 到达      Hit 3 到达，流完成
                consume         consume         verify
                verify          verify
```

## 日期处理

```java
private static final SimpleDateFormat format = 
    new SimpleDateFormat("yyyy-MM-dd");

// 字符串 → Date
Date parsed = format.parse("2014-10-29");

// Date 比较
assertThat(parsed).isAfter(otherDate);
```

## 错误处理模式

### 捕获错误

```java
operation.onErrorResume(error -> Flux.empty())
operation.onErrorReturn(defaultValue)
```

### 验证错误

```java
operation.as(StepVerifier::create)
    .verifyError(SearchException.class)
```

## Elasticsearch 版本兼容

- **9.0.3**：最新主版本
- **向后兼容**：支持大多数 8.x 特性
- **性能改进**：最新优化和修复

## 容器生命周期

```
@Container 注解
    ↓
类加载时启动容器
    ↓
所有测试运行
    ↓
.withReuse(true) 保留容器
    ↓
下次测试使用已有容器
```

## 执行环境

- **测试框架**：JUnit 5 + Reactor Test
- **Spring Boot**：`@SpringBootTest`
- **搜索引擎**：Elasticsearch 9.0.3 容器
- **验证工具**：StepVerifier

## 要点总结

1. **反应式优先**：返回 Flux，支持异步非阻塞操作
2. **低级别 API**：`ReactiveElasticsearchOperations` 提供灵活控制
3. **Criteria DSL**：声明式查询构建
4. **SearchHit 包装**：结果包含元数据和内容
5. **完整验证**：StepVerifier 支持详细的异步流验证

## 与仓库接口的区别

| 对比 | ReactiveElasticsearchOperations | Repository 接口 |
|------|-----------------------------|----|
| 级别 | 低级别操作模板 | 高级别抽象 |
| 灵活性 | 高 | 受限 |
| 便利性 | 较低 | 高 |
| 自定义查询 | 直接 | 方法名或 @Query |
| 使用场景 | 复杂查询 | 标准 CRUD |

## 扩展知识

- **Elasticsearch Query DSL**：JSON 查询语言
- **全文搜索**：Analyzer、Tokenizer、Filter
- **评分机制**：TF-IDF、BM25 算法
- **索引优化**：Mapping、Analyzer 配置
