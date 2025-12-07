# AccountRepositoryIntegrationTest 测试说明书

## 概述

本测试类验证了改进后的 Spring Data JPA 实现中 Account（账户）实体与 Customer（客户）实体之间的关系映射。通过 Repository 接口展示了如何处理实体间的关联查询。

## 测试目标

| 目标 | 描述 |
|------|------|
| **实体保存** | 验证 Account 实体的持久化 |
| **主键生成** | 验证自动生成的主键分配 |
| **关系查询** | 验证基于 Customer 查询相关 Account |
| **关系完整性** | 验证实体间的映射一致性 |

## 技术栈

- **Spring Data JPA**：JPA 仓库
- **Hibernate**：ORM 实现

## 测试配置

```java
@SpringBootTest
@Transactional
@Sql("classpath:import.sql")
```

## 资源注入

```java
@Autowired AccountRepository accountRepository;
@Autowired CustomerRepository customerRepository;
```

## 核心测试用例

### 1. `savesAccount()` - 账户保存

```java
@Test
void savesAccount() {
    var account = accountRepository.save(new Account());
    assertThat(account.getId()).isNotNull();
}
```

验证账户能正确保存且自动分配 ID。

### 2. `findsCustomersAccounts()` - 关系查询

```java
@Test
void findsCustomersAccounts() {
    var customer = customerRepository.findById(1L);
    var accounts = customer.map(accountRepository::findByCustomer)
        .orElse(Collections.emptyList());
    
    assertThat(accounts).isNotEmpty();
    assertThat(customer).hasValueSatisfying(it -> 
        assertThat(accounts.get(0).getCustomer()).isEqualTo(it)
    );
}
```

验证能通过 Customer 查询其所有 Account。

## 实体关系

```
Customer 1-to-N Account
  ├─ Customer.id (PK)
  └─ Account.customerId (FK)
```

## 要点总结

- 演示了实体关系的正确映射
- 展示了 Optional 的使用
- 验证了外键关系的完整性
