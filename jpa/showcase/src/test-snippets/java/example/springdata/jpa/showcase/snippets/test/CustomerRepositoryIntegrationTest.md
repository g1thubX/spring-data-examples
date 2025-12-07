# CustomerRepositoryIntegrationTest（Test Snippets）测试说明书

## 概述

本测试类是 JPA Showcase 示例中的 Customer Specification 代码片段集合，展示了如何使用 Specification 进行类型安全的动态查询。

## 测试目标

| 目标 | 描述 |
|------|------|
| **Specification 示例** | 展示标准的 Specification 用法 |
| **动态查询** | 演示基于条件的灵活查询 |
| **代码复用** | 提供可复制使用的片段 |

## 关键特点

- 作为 Specification 用法的标准示例
- 可直接复制到项目中参考
- 展示最佳实践

## 核心测试方法

### `findsCustomersBySpecification()` - 使用 Specification 查询

```java
public void findsCustomersBySpecification() throws Exception {
    var dave = repository.findById(1L);
    
    var expiryLimit = LocalDate.of(2011, 3, 1);
    var result = repository.findAll(
        accountExpiresBefore(expiryLimit)
    );
    
    assertThat(result).hasSize(1);
    assertThat(dave).hasValueSatisfying(it -> 
        assertThat(result).contains(it)
    );
}
```

## Specification 定义

```java
// 在 CustomerSpecifications 中定义
public static Specification<Customer> accountExpiresBefore(LocalDate date) {
    return (root, query, cb) -> {
        // 通过关联查询：Customer 的 Account
        Join<Customer, Account> accounts = 
            root.join("accounts", JoinType.INNER);
        
        // 条件：Account 的 expiryDate < 指定日期
        return cb.lessThan(accounts.get("expiryDate"), date);
    };
}
```

## Specification 特点

### 类型安全

```java
// 编译时检查
root.join("accounts", JoinType.INNER)  // 字段必须存在
accounts.get("expiryDate")              // 属性必须存在
```

### 可组合

```java
// 组合多个 Specification
Specification<Customer> spec = 
    Specification
        .where(accountExpiresBefore(date))
        .and(hasFirstname("Dave"));
```

## 使用场景

### 在教程中引用

```markdown
## 使用 Specification 进行关联查询

请参考以下示例：

\`\`\`java
var result = repository.findAll(
    accountExpiresBefore(LocalDate.of(2011, 3, 1))
);
\`\`\`
```

### 作为学习资料

学习者可以：
1. 理解 Specification 的结构
2. 学习如何构建条件
3. 查看实际应用示例

## 关键组件

| 组件 | 说明 |
|------|------|
| **Root<T>** | 查询的根实体 |
| **CriteriaQuery** | 查询对象 |
| **CriteriaBuilder** | 条件构建器 |
| **Join** | 关联查询 |

## 查询流程

```
1. Root：定位 Customer 实体
2. Join：关联到 Account
3. Predicate：构建 expiryDate < date 条件
4. 返回满足条件的 Customer
```

## Optional 使用

```java
Optional<Customer> dave = repository.findById(1L);

dave.hasValueSatisfying(it -> 
    assertThat(result).contains(it)  // 满足条件时验证
);
```

## 断言模式

```java
assertThat(result)
    .hasSize(1)                     // 结果大小验证
    .allSatisfy(customer ->         // 对所有结果验证
        assertThat(customer)
            .extracting("firstname")
            .containsOnly("Dave")
    );
```

## 与其他查询方式对比

| 方式 | 优势 | 劣势 |
|------|------|------|
| **JPQL** | 直观 | 字符串，不安全 |
| **Criteria** | 类型安全 | 冗长 |
| **Specification** | 平衡 | 需要理解 CriteriaBuilder |
| **方法名** | 简洁 | 复杂查询无法表示 |

## 扩展知识

### Specification 组合示例

```java
Specification<Customer> spec = 
    where(accountExpiresBefore(date))
    .and(hasFirstname("Dave"))
    .or(hasLastname("Matthews"));
```

### Join 类型

```java
JoinType.INNER   // 内连接
JoinType.LEFT    // 左外连接
JoinType.RIGHT   // 右外连接
```

## 要点总结

- 这是 Specification 用法的标准示例
- 展示了关联查询的正确写法
- 提供了可直接复制的代码片段
- 遵循 JPA Criteria Query 最佳实践

## 相关资源

- **CustomerSpecifications**：Specification 定义类
- **Repository**：使用 JpaSpecificationExecutor 接口
- **Criteria API**：JPA 官方查询 API
