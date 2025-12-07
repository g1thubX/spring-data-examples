# AccountServiceIntegrationTest 测试说明书

## 概述

本测试类验证了改进前的 Account 和 Customer 服务的集成功能，展示了在关系型数据中处理实体间的关联。

## 测试目标

| 目标 | 描述 |
|------|------|
| **账户保存** | 验证账户的持久化 |
| **关系查询** | 验证通过客户查询相关账户 |

## 核心测试

### 1. `savesAccount()` - 保存账户

```java
@Test
void savesAccount() {
    var account = accountService.save(new Account());
    assertThat(account.getId()).isNotNull();
}
```

### 2. `testname()` - 查询客户的账户

```java
@Test
void testname() throws Exception {
    var customer = customerService.findById(1L);
    var accounts = accountService.findByCustomer(customer);
    
    assertThat(accounts).isNotEmpty();
    assertThat(accounts.get(0).getCustomer()).isEqualTo(customer);
}
```

验证关系的双向完整性。

## 使用的服务

- **AccountService**：账户业务服务
- **CustomerService**：客户业务服务

## 数据关系

```
Customer 1-to-N Account
通过 Account.customer_id FK 关联
```

## 要点总结

- 演示了传统服务层的实体关联处理
- 展示了从一个实体查询相关实体
- 验证了关系的完整性和一致性
