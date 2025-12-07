# CustomerRepositoryIntegrationTest 测试说明书（改进后）

## 概述

本测试类展示了使用 Spring Data JPA Repository 接口和 Specification 进行高级查询的改进方式，相比 before 版本的手动 JPQL 编写，这里使用了 Spring Data 的声明式方法。

## 测试目标

| 目标 | 描述 |
|------|------|
| **Repository 查询** | 验证 Spring Data 方法推导查询 |
| **分页查询** | 验证 Page 返回类型的分页支持 |
| **Specification** | 验证动态 Specification 查询 |

## 核心方法

### 仓库接口

```java
public interface CustomerRepository extends JpaRepository<Customer, Long>, 
                                           JpaSpecificationExecutor<Customer> {
    Page<Customer> findByLastname(String lastname, Pageable pageable);
    List<Customer> findAll(Specification<Customer> spec);
}
```

## 测试用例

### 1. `findsAllCustomers()` - 查询所有

```java
@Test
void findsAllCustomers() throws Exception {
    assertThat(repository.findAll()).isNotEmpty();
}
```

### 2. `findsFirstPageOfMatthews()` - 分页查询

```java
@Test
void findsFirstPageOfMatthews() throws Exception {
    var customers = repository.findByLastname("Matthews", 
        PageRequest.of(0, 2));
    
    assertThat(customers.getContent()).hasSize(2);
    assertThat(customers.hasPrevious()).isFalse();
}
```

返回分页对象 `Page<Customer>`，包含元数据。

### 3. `findsCustomersById()` - ID 查询

```java
@Test
void findsCustomerById() throws Exception {
    assertThat(repository.findById(2L))
        .hasValueSatisfying(it -> {
            assertThat(it.getFirstname()).isEqualTo("Carter");
            assertThat(it.getLastname()).isEqualTo("Beauford");
        });
}
```

### 4. `findsCustomersBySpecification()` - 动态查询

```java
@Test
void findsCustomersBySpecification() throws Exception {
    var expiryLimit = LocalDate.of(2011, 3, 1);
    var result = repository.findAll(
        accountExpiresBefore(expiryLimit)
    );
    
    assertThat(result).hasSize(1);
}
```

## 改进点

| 特性 | Before | After |
|------|--------|-------|
| 分页 | 手动计算 offset/limit | Pageable 自动处理 |
| 返回值 | List<T> | Page<T>（含元数据） |
| 代码行数 | 多 | 少 |
| 维护性 | 较差 | 优秀 |

## 关键类

- **Page**：分页结果容器
- **Specification**：动态查询条件
- **JpaSpecificationExecutor**：Specification 支持接口

## 要点总结

- 使用 Spring Data Repository 简化查询代码
- Specification 提供类型安全的动态查询
- Page 对象提供分页元数据
- 推荐使用此改进方式而非传统 JPQL
