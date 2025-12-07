# CustomerRepositoryIntegrationTest（MongoDB 投影）测试说明书

## 概述

本测试类验证了 MongoDB 仓库的投影功能，展示了将完整实体投影为接口、DTO 或分页结果的各种方式。

## 测试目标

| 目标 | 描述 |
|------|------|
| **接口投影** | 验证投影到接口的功能 |
| **DTO 投影** | 验证投影到 DTO 类 |
| **动态投影** | 验证运行时动态指定投影类型 |
| **分页投影** | 验证投影与分页的组合 |

## 核心测试

### 1. `projectsEntityIntoInterface()` - 接口投影

```java
@Test
void projectsEntityIntoInterface() {
    var result = customers.findAllProjectedBy();
    
    assertThat(result).hasSize(2);
    assertThat(result.iterator().next().getFirstname())
        .isEqualTo("Dave");
}
```

### 2. `projectsToDto()` - DTO 投影

```java
@Test
void projectsToDto() {
    var result = customers.findAllDtoedBy();
    
    assertThat(result).hasSize(2);
    assertThat(result.iterator().next().firstname())
        .isEqualTo("Dave");
}
```

### 3. `projectsDynamically()` - 动态投影

```java
@Test
void projectsDynamically() {
    var result = customers.findByFirstname("Dave", CustomerProjection.class);
    
    assertThat(result).hasSize(1);
    assertThat(result.iterator().next().getFirstname())
        .isEqualTo("Dave");
}
```

### 4. `supportsProjectionInCombinationWithPagination()` - 分页投影

```java
@Test
void supportsProjectionInCombinationWithPagination() {
    var page = customers.findPagedProjectedBy(
        PageRequest.of(0, 1, Sort.by(Direction.ASC, "lastname"))
    );
    
    assertThat(page.getContent().get(0).getFirstname())
        .isEqualTo("Carter");
}
```

## 仓库方法

```java
public interface CustomerRepository extends MongoRepository<Customer, String> {
    Collection<CustomerProjection> findAllProjectedBy();
    Collection<CustomerDto> findAllDtoedBy();
    <T> Collection<T> findByFirstname(String firstname, Class<T> type);
    Page<CustomerProjection> findPagedProjectedBy(Pageable pageable);
}
```

## 投影接口

```java
public interface CustomerProjection {
    String getFirstname();
    String getLastname();
}

public interface CustomerSummary {
    String getFullName();
}
```

## 要点总结

- MongoDB 支持多种投影方式
- 动态投影支持同一查询返回不同视图
- 投影与分页无缝组合
- 只加载需要的字段，优化性能
