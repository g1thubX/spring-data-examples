# CustomerRepositoryIntegrationTest 测试说明书

## 概述

本测试类全面验证了 Spring Data JPA 的投影（Projection）功能。它展示了在 JPA 中使用投影将完整实体转换为 DTO、接口投影或动态投影的多种方式，包括分页支持和 Specification 配合使用。

## 测试目标

| 目标 | 描述 |
|------|------|
| **接口投影** | 验证将实体投影到定义了特定方法的接口 |
| **DTO 投影** | 验证直接映射到 DTO 类的投影 |
| **Map 投影** | 验证将数据投影到 Map 结构 |
| **动态投影** | 验证在查询时动态指定投影类型 |
| **分页投影** | 验证投影与分页的组合使用 |
| **Optional 投影** | 验证可选值的投影处理 |
| **Specification 投影** | 验证与 JPA Specification 的组合 |

## 技术栈

### 核心框架
- **Spring Data JPA**：JPA 仓库抽象
- **Hibernate**：JPA 实现
- **Spring Data Projections**：投影支持
- **Spring Data Specifications**：动态查询

### 主要依赖
```java
import org.springframework.data.projection.ProjectionFactory;
import org.springframework.data.projection.SpelAwareProxyProjectionFactory;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.PageRequest;
```

## 测试类结构

### 配置（Config 内部类）
```java
@Configuration
@EnableAutoConfiguration
static class Config {}
```

简单配置，由 Spring Boot 自动配置所有必要的 JPA beans。

### 资源注入
```java
@Autowired CustomerRepository customers;  // JPA 仓库接口
```

### 前置操作（@BeforeEach）
```java
void setUp() {
    // 清空旧数据并保存两个测试客户
    this.dave = customers.save(new Customer("Dave", "Matthews"));
    this.carter = customers.save(new Customer("Carter", "Beauford"));
}
```

## 投影类型详解

### 1. 接口投影（Interface Projection）

**定义投影接口**：
```java
public interface CustomerProjection {
    String getFirstname();
    String getLastname();
}
```

**特点**：
- 接口定义了投影视图
- Spring Data 自动创建实现类
- 只返回接口中声明的属性

---

## 核心测试用例

### 1. `projectsEntityIntoInterface()` - 基础接口投影

**方法签名**：
```java
Collection<CustomerProjection> findAllProjectedBy();
```

**测试操作**：
```java
@Test
void projectsEntityIntoInterface() {
    assertThat(customers.findAllProjectedBy())
        .hasSize(2)
        .first()
        .satisfies(it -> assertThat(it.getFirstname()).isEqualTo("Dave"));
}
```

**验证**：
- 返回 2 个投影对象
- 第一个投影的 firstname 为 "Dave"
- 只加载投影接口中声明的属性

---

### 2. `projectsMapIntoInterface()` - Map 映射投影

**方法签名**：
```java
Collection<CustomerProjection> findsByProjectedColumns();
```

**特点**：
- 查询结果被投影到 Map
- Map 然后被适配为投影接口
- 避免不必要的完整实体加载

**测试操作**：
```java
@Test
void projectsMapIntoInterface() {
    assertThat(customers.findsByProjectedColumns())
        .hasSize(2)
        .first()
        .satisfies(it -> assertThat(it.getFirstname()).isEqualTo("Dave"));
}
```

---

### 3. `projectsToDto()` - DTO 投影

**DTO 类定义**：
```java
public record CustomerDto(String firstname, String lastname) {}
```

**方法签名**：
```java
Collection<CustomerDto> findAllDtoedBy();
```

**测试操作**：
```java
@Test
void projectsToDto() {
    assertThat(customers.findAllDtoedBy())
        .hasSize(2)
        .first()
        .satisfies(it -> assertThat(it.firstname()).isEqualTo("Dave"));
}
```

**优势**：
- DTO 是不可变的（使用 record）
- 编译时类型安全
- 明确的数据契约

---

### 4. `projectsDynamically()` - 动态投影

**方法签名**：
```java
<T> Collection<T> findByFirstname(String firstname, Class<T> type);
```

**特点**：
- 通过类型参数指定投影类型
- 同一查询可返回不同的投影视图
- 运行时灵活选择

**测试操作**：
```java
@Test
void projectsDynamically() {
    assertThat(customers.findByFirstname("Dave", CustomerProjection.class))
        .hasSize(1)
        .first()
        .satisfies(it -> assertThat(it.getFirstname()).isEqualTo("Dave"));
}
```

**工作原理**：
```
1. 执行查询返回实体
2. 根据类型参数创建投影
3. 返回指定类型的投影对象
```

---

### 5. `projectsIndividualDynamically()` - 个体动态投影

**投影接口**：
```java
public interface CustomerSummary {
    String getFullName();  // 计算属性
}
```

**方法签名**：
```java
<T> T findProjectedById(Long id, Class<T> type);
```

**测试操作**：
```java
@Test
void projectsIndividualDynamically() {
    var result = customers.findProjectedById(dave.getId(), CustomerSummary.class);
    
    assertThat(result.getFullName()).isEqualTo("Dave Matthews");
    
    // 验证是 TargetAware 代理
    assertThat(result)
        .isInstanceOfSatisfying(TargetAware.class,
            it -> assertThat(it.getTarget()).isInstanceOf(Customer.class));
}
```

**特点**：
- `getFullName()` 是计算属性（firstname + lastname）
- 返回 TargetAware 代理
- 可访问底层实体

---

### 6. `projectIndividualInstance()` - 单个实例接口投影

**方法签名**：
```java
CustomerProjection findProjectedById(Long id);
```

**测试操作**：
```java
@Test
void projectIndividualInstance() {
    var projectedDave = customers.findProjectedById(dave.getId());
    
    assertThat(projectedDave.getFirstname()).isEqualTo("Dave");
    
    // 验证返回 Map 支持的代理
    assertThat(projectedDave)
        .isInstanceOfSatisfying(TargetAware.class,
            it -> assertThat(it.getTarget()).isInstanceOf(Map.class));
}
```

**返回类型**：
- Map 支持的投影代理
- 底层为 Map 而非实体

---

### 7. `projectsDtoUsingConstructorExpression()` - 构造器投影

**方法签名**：
```java
@Query("SELECT new com.example.CustomerDto(c.firstname) " +
       "FROM Customer c WHERE c.firstname = :firstname")
Collection<CustomerDto> findDtoWithConstructorExpression(String firstname);
```

**特点**：
- 使用 JPQL 构造器表达式
- 数据库层直接生成 DTO
- 性能优优

**测试操作**：
```java
@Test
void projectsDtoUsingConstructorExpression() {
    var result = customers.findDtoWithConstructorExpression("Dave");
    
    assertThat(result).hasSize(1);
    assertThat(result.iterator().next().firstname()).isEqualTo("Dave");
}
```

---

### 8. `supportsProjectionInCombinationWithPagination()` - 分页投影

**方法签名**：
```java
Page<CustomerProjection> findPagedProjectedBy(Pageable pageable);
```

**特点**：
- 投影与分页结合
- 返回 Page<Projection>
- 支持排序和偏移

**测试操作**：
```java
@Test
void supportsProjectionInCombinationWithPagination() {
    var page = customers.findPagedProjectedBy(
        PageRequest.of(0, 1, Sort.by(Direction.ASC, "lastname"))
    );
    
    assertThat(page.getContent().get(0).getFirstname())
        .isEqualTo("Carter");  // 按 lastname 升序，Beauford 在前
}
```

**分页信息**：
- 第 0 页，每页 1 条
- 按 lastname 升序排列
- Beauford < Matthews，所以 Carter 在第一页

---

### 9. `appliesProjectionToOptional()` - Optional 投影

**方法签名**：
```java
Optional<CustomerProjection> findOptionalProjectionByLastname(String lastname);
```

**特点**：
- 投影与 Optional 结合
- 安全处理可能不存在的结果

**测试操作**：
```java
@Test
void appliesProjectionToOptional() {
    assertThat(customers.findOptionalProjectionByLastname("Beauford"))
        .isPresent();
}
```

---

### 10. `projectsWithSpecification()` - Specification 投影

**方法签名**：
```java
<T> Collection<T> findBy(
    Specification<Customer> spec,
    Function<FluentQuery.ReactiveFluentQuery<Customer>, ? extends Collection<T>> queryFunction
);
```

**特点**：
- 动态 Specification 查询
- 与投影组合
- 类型安全的流式 API

**测试操作**：
```java
@Test
void projectsWithSpecification() {
    var result = customers.findBy(
        (query, cb) -> cb.equal(query.get("firstname"), "Dave"),
        it -> it.as(CustomerDto.class).all()
    );
    
    assertThat(result)
        .hasSize(1)
        .extracting(CustomerDto::firstname)
        .containsOnly("Dave");
}
```

**Specification 说明**：
- `(query, cb) -> ...`：lambda 定义动态条件
- `cb.equal()`：条件生成器方法
- `it.as(CustomerDto.class)`：转换为投影类型
- `.all()`：获取所有匹配结果

## 实体结构

### Customer 实体
```java
@Entity
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    
    String firstname;
    String lastname;
}
```

### 投影接口
```java
public interface CustomerProjection {
    String getFirstname();
    String getLastname();
}

public interface CustomerSummary {
    @Value("#{target.firstname + ' ' + target.lastname}")
    String getFullName();
}
```

### DTO 类
```java
public record CustomerDto(String firstname, String lastname) {}
```

## 投影机制说明

### 工作流程

```
1. 执行查询
    ↓
2. 获取实体或 Map 结果
    ↓
3. 根据投影定义创建代理
    ├─ 接口投影 → 动态代理实现接口
    ├─ DTO 投影 → 映射到 DTO 类
    └─ Map 投影 → 使用 Map 数据
    ↓
4. 返回投影对象
```

### TargetAware 代理

```java
// 获取底层实体或 Map
Object target = ((TargetAware) projectionObject).getTarget();

if (target instanceof Customer) {
    // 底层是实体
} else if (target instanceof Map) {
    // 底层是 Map
}
```

## 断言验证策略

```java
assertThat(result)
    .hasSize(2)
    .first()
    .satisfies(it -> assertThat(it.getFirstname()).isEqualTo("Dave"));

// 分页验证
assertThat(page.getContent())
    .hasSize(1);
assertThat(page.isFirst()).isTrue();

// Optional 验证
assertThat(optional).isPresent();
```

## 性能优化

### 投影优势

1. **选择性加载**：只加载需要的字段
2. **内存节省**：投影比完整实体更轻量
3. **网络优化**：传输更少的数据

### 性能对比

| 方式 | 加载字段 | 内存 | 网络 |
|------|---------|------|------|
| 完整实体 | 所有 | 高 | 高 |
| 接口投影 | 选定 | 低 | 低 |
| DTO 投影 | 选定 | 低 | 低 |
| 构造器表达式 | 选定 | 最低 | 最低 |

## 使用场景

### 场景 1：API 响应 DTO
```java
@GetMapping("/customers/{id}")
public CustomerDto getCustomer(@PathVariable Long id) {
    return repository.findDtoById(id);
}
```

### 场景 2：列表查询优化
```java
public Page<CustomerProjection> list(Pageable pageable) {
    return repository.findAllProjectedBy(pageable);
}
```

### 场景 3：动态投影
```java
<T> T findById(Long id, Class<T> projectionType) {
    return repository.findById(id, projectionType);
}
```

## 执行环境

- **测试框架**：JUnit 5
- **Spring Boot 环境**：`@SpringBootTest`
- **事务管理**：`@Transactional`
- **内存数据库**：H2

## 要点总结

1. **多种投影方式**：接口、DTO、Map、动态
2. **灵活组合**：投影与分页、Specification 组合
3. **性能优化**：选择性字段加载
4. **类型安全**：编译时检查投影类型
5. **完整覆盖**：展示了投影功能的各个方面

## 扩展知识

- **SpEL 表达式**：@Value 中使用 Spring 表达式语言
- **闭合投影**：只包含匹配接口方法的属性
- **开放投影**：允许任何类型的返回值
- **嵌套投影**：投影中包含嵌套投影对象
