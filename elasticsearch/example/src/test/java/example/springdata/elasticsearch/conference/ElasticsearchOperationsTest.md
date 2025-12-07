# ElasticsearchOperationsTest 测试说明书

## 概述

本测试类验证了 Spring Data Elasticsearch 的核心操作功能，展示了使用 `ElasticsearchOperations` 进行文本搜索和地理空间查询的能力。通过 Testcontainers 支持，测试使用真实的 Elasticsearch 8.7.0 容器进行集成测试。

## 测试目标

| 目标 | 描述 |
|------|------|
| **文本搜索** | 验证全文搜索功能，支持关键词匹配和日期范围过滤 |
| **地理空间查询** | 验证基于地理位置的距离范围查询功能 |
| **复杂条件组合** | 验证使用 Criteria API 组合多个查询条件 |
| **搜索结果映射** | 验证 Elasticsearch 查询结果正确映射到 Java 实体对象 |

## 技术栈

### 核心框架
- **Spring Data Elasticsearch**：Elasticsearch 仓库和操作抽象
- **Elasticsearch 8.7.0**：搜索引擎（通过 Testcontainers）
- **Spring Data Criteria API**：声明式查询 DSL
- **AssertJ**：流畅断言库

## 测试环境配置

### Testcontainers 集成

```java
@Container
private static final ElasticsearchContainer container = 
    new ElasticsearchContainer(
        DockerImageName.parse("docker.elastic.co/elasticsearch/elasticsearch:8.7.0")
    )
    .withPassword("foobar")              // 设置密码
    .withReuse(true);                   // 复用容器以提高速度
```

**作用**：
- 自动拉取并启动 Elasticsearch 容器
- 提供真实的搜索引擎环境
- 容器复用支持减少测试启动时间

### 自定义配置（TestConfiguration）

```java
@Configuration
static class TestConfiguration extends ElasticsearchConfiguration {
    @Override
    public ClientConfiguration clientConfiguration() {
        return ClientConfiguration.builder()
            .connectedTo(container.getHttpHostAddress())    // 连接到容器
            .usingSsl(container.createSslContextFromCa())   // SSL 配置
            .withBasicAuth("elastic", "foobar")             // 基本认证
            .build();
    }
}
```

**职责**：
- 配置 Elasticsearch 客户端连接参数
- 使用容器自动生成的 SSL 证书
- 设置身份验证凭据

### 资源注入

```java
@Autowired ElasticsearchOperations operations;  // 低级别操作模板
```

## 核心测试用例

### 1. `textSearch()` - 文本搜索与日期过滤

**测试目标**：验证结合关键词搜索和日期范围过滤的全文搜索功能

**查询构建**：
```java
var expectedDate = "2014-10-29";
var expectedWord = "java";

// 使用 Criteria API 构建复杂查询
var query = new CriteriaQuery(
    new Criteria("keywords").contains(expectedWord)      // keywords 字段包含 "java"
        .and(new Criteria("date").greaterThanEqual(expectedDate))  // 日期 >= "2014-10-29"
);
```

**Criteria DSL 说明**：
| 方法 | 功能 | SQL 等价物 |
|------|------|----------|
| `contains()` | 全文包含 | LIKE |
| `greaterThanEqual()` | 大于等于 | >= |
| `and()` | 逻辑与 | AND |

**执行查询**：
```java
var result = operations.search(query, Conference.class);
```

**验证逻辑**：
```java
assertThat(result).hasSize(3);              // 期望 3 个匹配结果

for (var conference : result) {
    // 验证每个结果都满足两个条件
    assertThat(conference.getContent().getKeywords())
        .contains(expectedWord);            // 包含 "java"
    
    assertThat(format.parse(conference.getContent().getDate()))
        .isAfter(format.parse(expectedDate));  // 日期在 2014-10-29 之后
}
```

**工作原理**：
- Criteria 构建器生成 Elasticsearch JSON 查询
- Spring Data 自动发送到 Elasticsearch 服务器
- 结果映射为 `Conference` 对象列表
- 日期字符串通过 `SimpleDateFormat` 解析为 `Date` 对象进行比较

---

### 2. `geoSpatialSearch()` - 地理空间范围查询

**测试目标**：验证基于地理位置的距离范围查询功能

**查询构建**：
```java
// 定义起始位置（波兰 Kraków 附近）
var startLocation = new GeoPoint(50.0646501D, 19.9449799D);

// 定义搜索范围（330 英里 或 530 公里）
var range = "330mi";

// 构建地理空间查询
var query = new CriteriaQuery(
    new Criteria("location").within(startLocation, range)
);
```

**GeoPoint 说明**：
```java
GeoPoint(纬度, 经度)
GeoPoint(50.0646501, 19.9449799)  // Kraków, Poland 的坐标
```

**距离单位**：
| 单位 | 格式 |
|------|------|
| 英里 | `"330mi"` |
| 公里 | `"530km"` |
| 米 | `"530000m"` |

**执行查询**：
```java
var result = operations.search(
    query, 
    Conference.class, 
    IndexCoordinates.of("conference-index")  // 指定索引名称
);
```

**验证逻辑**：
```java
assertThat(result).hasSize(2);  // 期望在 330 英里范围内找到 2 个会议
```

**工作原理**：
- `GeoPoint` 表示地球上的一个点（经度/纬度坐标）
- `within(location, distance)` 查询返回所有距离该点在指定范围内的文档
- Elasticsearch 使用 Haversine 公式计算球面距离
- 结果根据距离排序

## 数据结构

### Conference 实体

```java
Conference {
    String id;
    String title;
    String keywords;              // 文本字段，支持全文搜索
    String date;                  // 日期字符串 (YYYY-MM-DD 格式)
    GeoPoint location;            // 地理位置字段
}
```

### 索引名称

- `conference-index`：存储会议数据的 Elasticsearch 索引

## 核心概念

### Criteria API

Criteria 是 Spring Data 提供的声明式查询 DSL，提供了类型安全的查询构建：

```java
new Criteria(fieldName)           // 指定查询字段
    .contains(value)              // 条件操作
    .and(new Criteria(...))       // 逻辑组合
```

**常用操作**：
- `contains()`：全文包含
- `equals()`：精确匹配
- `greaterThan()`, `lessThan()`：数值比较
- `within(point, distance)`：地理空间范围
- `and()`, `or()`：逻辑组合

### 搜索流程

```
构建 CriteriaQuery
    ↓
ElasticsearchOperations.search()
    ↓
转换为 Elasticsearch JSON 查询
    ↓
发送到 Elasticsearch 服务器
    ↓
返回匹配结果（SearchHit 列表）
    ↓
自动映射到 Java 实体对象
```

## 测试数据预加载

测试数据通过 `ApplicationConfiguration` 自动加载到 Elasticsearch 索引中，包含：

- 具有 "java" 关键词且日期 >= 2014-10-29 的 3 个会议
- 具有有效地理位置坐标的若干会议

## 日期处理

```java
private static final SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");

// 日期字符串和 Date 对象相互转换
Date parsedDate = format.parse("2014-10-29");

// 用于结果验证
assertThat(parsedDate).isAfter(anotherDate);
```

## 查询转换示例

### 文本搜索查询

```java
// Java Criteria API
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

### 地理空间查询

```java
// Java Criteria API
new Criteria("location").within(new GeoPoint(50.0646501, 19.9449799), "330mi")

// 转换为 Elasticsearch JSON
{
  "query": {
    "bool": {
      "must": [
        {
          "geo_distance": {
            "distance": "330mi",
            "location": {
              "lat": 50.0646501,
              "lon": 19.9449799
            }
          }
        }
      ]
    }
  }
}
```

## 断言验证

使用 AssertJ 库进行链式断言：

```java
assertThat(result)                          // 创建断言上下文
    .hasSize(3)                             // 验证大小
    .isNotEmpty()                           // 验证非空
    .allSatisfy(item -> {                   // 对每个元素验证
        assertThat(item.getKeywords()).contains("java");
    });
```

## Elasticsearch 特性使用

### 全文搜索

- 使用 Elasticsearch 的 `match` 查询进行关键词搜索
- 支持分词和模糊匹配
- 自动文本分析和索引

### 地理空间查询

- 使用 `geo_distance` 查询
- 支持多种距离单位
- 球面距离计算（Haversine 算法）

## 容器生命周期

```
@Container 标注
    ↓
测试类加载时启动容器
    ↓
所有测试方法共享容器实例
    ↓
@withReuse(true) 使容器可在测试会话间复用
    ↓
测试类卸载时容器停止
```

## SSL 和安全认证

```java
.usingSsl(container.createSslContextFromCa())  // 使用容器生成的 CA 证书
.withBasicAuth("elastic", "foobar")            // Basic 认证
```

## 执行环境

- **测试框架**：JUnit 5 with Testcontainers
- **Spring 环境**：`@SpringBootTest`
- **实时搜索引擎**：Elasticsearch 8.7.0 容器
- **网络隔离**：容器独立运行，避免端口冲突

## 要点总结

1. **真实数据库**：使用 Testcontainers 提供真实 Elasticsearch 实例
2. **类型安全**：Criteria API 提供编译时安全的查询构建
3. **多维查询**：支持文本搜索和地理空间查询
4. **自动映射**：查询结果自动映射到 Java 对象
5. **可复用容器**：提高测试执行效率

## 扩展知识

- **Elasticsearch Query DSL**：JSON 查询语言
- **全文搜索**：文本分析、分词、评分
- **地理空间**：GIS 相关计算和查询
- **索引优化**：字段映射、分析器配置
