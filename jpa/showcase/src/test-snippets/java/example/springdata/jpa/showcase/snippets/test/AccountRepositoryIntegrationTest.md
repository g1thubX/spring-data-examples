# AccountRepositoryIntegrationTest（Test Snippets）测试说明书

## 概述

本测试类是 JPA Showcase 示例中的代码片段集合，展示了在文档、教程或书籍中使用的可复用的 Account 查询测试用例。

## 测试目标

| 目标 | 描述 |
|------|------|
| **代码片段** | 展示可复用的测试代码片段 |
| **过期账户检测** | 演示基于日期的账户过期查询 |
| **Specification 使用** | 展示 Specification 的实际应用 |

## 关键特点

- 作为文档示例的独立测试类
- 可直接复制到项目中使用
- 展示最佳实践

## 核心测试方法

### 1. `removesExpiredAccountsCorrectly()` - 删除过期账户

```java
public void removesExpiredAccountsCorrectly() throws Exception {
    accountRepository.removedExpiredAccounts(LocalDate.of(2011, 1, 1));
    assertThat(accountRepository.count()).isEqualTo(1L);
}
```

**特点**：
- 删除指定日期前过期的账户
- 验证删除后的记录数
- 展示了业务逻辑的测试方式

### 2. `findsExpiredAccounts()` - 查询过期账户

```java
public void findsExpiredAccounts() {
    var expired = accountRepository.findById(1L);
    var valid = accountRepository.findById(2L);
    
    var findAll = accountRepository.findAll(
        expiresBefore(LocalDate.of(2011, 3, 1))
    );
    
    assertThat(findAll).contains(expired.get());
    assertThat(findAll).doesNotContain(valid.get());
}
```

**执行流程**：
```
1. 获取两个账户（一个过期，一个未过期）
2. 使用 Specification 查询过期账户
3. 验证结果包含过期账户，不包含未过期账户
```

## 使用场景

### 在文档中引用

```markdown
# 如何查询过期账户

请参考以下代码片段：

\`\`\`java
var findAll = accountRepository.findAll(
    expiresBefore(LocalDate.of(2011, 3, 1))
);
\`\`\`
```

### 在教程中使用

可以直接从此测试类复制代码到教程中，作为学习资料。

## Specification 使用

```java
// 定义 Specification
public static Specification<Account> expiresBefore(LocalDate date) {
    return (root, query, cb) -> 
        cb.lessThan(root.get("expiryDate"), date);
}
```

## 关键方法

| 方法 | 用途 |
|------|------|
| `removedExpiredAccounts()` | 删除过期账户 |
| `findAll(Specification)` | 按条件查询 |
| `expiresBefore()` | 构建日期过滤条件 |

## 断言验证

```java
assertThat(findAll)
    .contains(expired.get())           // 包含过期账户
    .doesNotContain(valid.get());      // 不包含有效账户
```

## 注意事项

- 这是抽象基类（abstract），需要继承才能使用
- 适合作为示例代码在文档中引用
- 展示了 Specification 的标准用法

## 扩展知识

- **Snippet 类**：可复用的代码片段
- **文档驱动开发**：通过文档示例指导开发
- **Specification**：类型安全的动态查询

## 要点总结

- 这是示例代码集合，用于文档和教程
- 展示了实际应用中的 Specification 用法
- 提供了可直接复制使用的代码片段
- 遵循最佳实践和设计模式
