# CustomerServiceIntegrationTest 测试说明书

## 概述

本测试类测试了 JPA Showcase 示例中的"改进前"实现（before）。它演示了传统的 JPA 查询编写方式，通过自定义 Service 类手动实现分页和查询逻辑，没有使用 Spring Data 的高级功能。

## 测试目标

| 目标 | 描述 |
|------|------|
| **传统查询方式** | 验证使用 JPA EntityManager 或传统接口的查询 |
| **手动分页** | 验证自定义分页实现的功能 |
| **条件查询** | 验证基于条件的数据库查询 |
| **改进前vs改进后对比** | 展示 Spring Data 如何简化代码 |

## 技术栈

### 核心框架
- **Spring Data JPA**：JPA 基础支持
- **Hibernate**：JPA 实现
- **Traditional JPA API**：自定义实现

## 测试配置

### 注解说明
```java
@SpringBootTest           // 启动完整 Spring Boot 上下文
@Transactional            // 事务管理，测试后回滚
@Sql("classpath:import.sql")  // 加载测试数据
```

### 资源注入
```java
@Autowired CustomerService repository;  // 自定义服务类
```

**注意**：虽然变量名叫 `repository`，实际上这是一个 Service 类，不是 Spring Data Repository。

## 测试数据加载

### import.sql 文件

测试数据通过 SQL 脚本导入（classpath:import.sql）：

```sql
INSERT INTO customer (id, firstname, lastname) VALUES (1, 'Dave', 'Matthews');
INSERT INTO customer (id, firstname, lastname) VALUES (2, 'Carter', 'Beauford');
INSERT INTO customer (id, firstname, lastname) VALUES (3, 'David', 'Matthews');
INSERT INTO customer (id, firstname, lastname) VALUES (4, 'Bryon', 'Steltzer');
-- ... 其他测试数据
```

### 数据库状态

初始化后数据库包含多个 Customer 记录，用于测试查询和分页。

## 核心测试用例

### 1. `findsAllCustomers()` - 查询所有客户

**方法签名（Service 层）**：
```java
public List<Customer> findAll() {
    // 传统实现：使用 EntityManager 或 JPA 查询
    return entityManager.createQuery(
        "SELECT c FROM Customer c", 
        Customer.class
    ).getResultList();
}
```

**测试操作**：
```java
@Test
void findsAllCustomers() throws Exception {
    var result = repository.findAll();
    
    assertThat(result).isNotNull();
    assertThat(result).isNotEmpty();
}
```

**验证**：
- 返回结果不为空
- 结果是非空列表
- 包含所有数据库中的客户记录

**特点**：
- 简单直接的全表查询
- 返回完整列表，无分页

---

### 2. `findsPageOfMatthews()` - 分页查询

**方法签名（Service 层）**：
```java
public List<Customer> findByLastname(String lastname, int page, int pageSize) {
    // 手动分页实现
    int offset = page * pageSize;
    
    return entityManager.createQuery(
        "SELECT c FROM Customer c WHERE c.lastname = :lastname", 
        Customer.class
    )
    .setParameter("lastname", lastname)
    .setFirstResult(offset)                    // OFFSET
    .setMaxResults(pageSize)                   // LIMIT
    .getResultList();
}
```

**测试操作**：
```java
@Test
void findsPageOfMatthews() throws Exception {
    var customers = repository.findByLastname("Matthews", 0, 2);
    
    assertThat(customers).hasSize(2);
}
```

**参数说明**：
- `"Matthews"`：查询条件（姓氏）
- `0`：第 0 页（第一页）
- `2`：每页 2 条记录

**执行流程**：
```
WHERE lastname = 'Matthews'
    ↓ 找到所有匹配的客户
    ↓
OFFSET 0 LIMIT 2
    ↓ 分页截取
    ↓
返回 2 条记录
```

**数据库中的 Matthews**：
- Dave Matthews
- David Matthews
- （可能还有其他）

该查询返回前 2 条。

---

### 3. `findsCustomerById()` - 按 ID 查询

**方法签名（Service 层）**：
```java
public Customer findById(Long id) {
    return entityManager.find(Customer.class, id);
    // 或使用 JPQL：
    // return entityManager.createQuery(
    //     "SELECT c FROM Customer c WHERE c.id = :id",
    //     Customer.class
    // )
    // .setParameter("id", id)
    // .getSingleResult();
}
```

**测试操作**：
```java
@Test
void findsCustomerById() throws Exception {
    var customer = repository.findById(2L);
    
    assertThat(customer.getFirstname()).isEqualTo("Carter");
    assertThat(customer.getLastname()).isEqualTo("Beauford");
}
```

**验证**：
- 通过 ID 2 查询返回 Carter Beauford
- 姓名字段准确性验证

## CustomerService 传统实现特点

### 手动实现的特征

```java
@Service
@Transactional
public class CustomerService {
    
    @PersistenceContext
    private EntityManager em;
    
    // 手动查询方法
    public List<Customer> findAll() {
        return em.createQuery("SELECT c FROM Customer c", Customer.class)
            .getResultList();
    }
    
    // 手动分页方法
    public List<Customer> findByLastname(String lastname, int page, int pageSize) {
        return em.createQuery(
            "SELECT c FROM Customer c WHERE c.lastname = ?", 
            Customer.class
        )
        .setParameter(1, lastname)
        .setFirstResult(page * pageSize)
        .setMaxResults(pageSize)
        .getResultList();
    }
    
    // 手动保存
    public void save(Customer customer) {
        em.persist(customer);
    }
}
```

### 特点和问题

| 特点 | 问题 |
|------|------|
| 细粒度控制 | 代码冗长 |
| 完全自由 | 容易出错（参数绑定） |
| 学习曲线 | 需要深入理解 JPQL、JPA |
| 性能调优空间 | 优化机制不够自动化 |

## 与改进后对比

### Before（当前测试）

```java
// 传统方式：手动写查询和分页
public List<Customer> findByLastname(String lastname, int page, int pageSize) {
    return em.createQuery(
        "SELECT c FROM Customer c WHERE c.lastname = :lastname",
        Customer.class
    )
    .setParameter("lastname", lastname)
    .setFirstResult(page * pageSize)
    .setMaxResults(pageSize)
    .getResultList();
}
```

### After（改进后）

```java
// Spring Data 方式：简洁的接口声明
public interface CustomerRepository extends PagingAndSortingRepository<Customer, Long> {
    Page<Customer> findByLastname(String lastname, Pageable pageable);
}
```

**优势对比**：
- After：方法名自动转换为查询
- After：分页通过 Pageable 参数处理
- After：更易维护和测试

## 测试执行环境

### 事务处理

```java
@Transactional  // 每个测试方法都在事务中运行
```

**含义**：
- 测试开始时开启事务
- 测试结束时自动回滚
- 保证测试隔离（不影响其他测试）

### SQL 导入

```java
@Sql("classpath:import.sql")  // 在每个测试方法前执行
```

**执行顺序**：
```
1. 开启事务
2. 执行 import.sql 脚本
3. 运行测试方法
4. 回滚事务
```

## 传统 JPA 查询方式

### JPA 查询 API

```java
// JPQL 查询
em.createQuery(queryString, resultClass)
    .setParameter(name, value)      // 参数绑定
    .setFirstResult(offset)          // 分页：偏移
    .setMaxResults(limit)            // 分页：限制
    .getSingleResult()               // 单个结果
    .getResultList()                 // 结果列表
```

### 参数绑定方式

```java
// 命名参数（推荐）
.setParameter("lastname", "Matthews")

// 位置参数（不推荐，易出错）
.setParameter(1, "Matthews")
```

## 分页实现细节

### 手动分页计算

```java
int page = 0;        // 第一页
int pageSize = 2;    // 每页 2 条
int offset = page * pageSize;  // = 0

SELECT c FROM Customer c 
WHERE c.lastname = 'Matthews'
OFFSET 0 LIMIT 2
```

### 获取总数

```java
// 传统方式：额外查询获取总数
public long count(String lastname) {
    return em.createQuery(
        "SELECT COUNT(c) FROM Customer c WHERE c.lastname = :lastname",
        Long.class
    )
    .setParameter("lastname", lastname)
    .getSingleResult();
}
```

**问题**：
- 需要两个查询（一个获取总数，一个获取数据）
- 容易忘记统计查询
- 代码重复

## 预期输出日志

### Hibernate SQL

```sql
-- findsAllCustomers()
SELECT customer0_.id, customer0_.firstname, customer0_.lastname 
FROM customer customer0_

-- findsPageOfMatthews()
SELECT customer0_.id, customer0_.firstname, customer0_.lastname 
FROM customer customer0_ 
WHERE customer0_.lastname = ?
OFFSET 0 LIMIT 2

-- findsCustomerById()
SELECT customer0_.id, customer0_.firstname, customer0_.lastname 
FROM customer customer0_ 
WHERE customer0_.id = ?
```

## 现实应用场景

### 什么时候使用传统方式

✓ 极度复杂的查询逻辑
✓ 特定性能优化需求
✓ 与遗留系统集成
✓ 需要直接控制 SQL

### 什么时候改进到 Spring Data

✓ 大多数 CRUD 操作
✓ 标准的条件查询
✓ 分页和排序
✓ 新项目开发

## 关键学习点

1. **JPQL 语法**：类似 SQL 但基于实体类
2. **参数绑定**：避免 SQL 注入的方式
3. **分页计算**：OFFSET/LIMIT 的正确用法
4. **事务管理**：@Transactional 的作用
5. **与 Spring Data 对比**：理解简化的原因

## 要点总结

- **传统方式**：明确但冗长，需要手动编写查询
- **分页处理**：需要手动计算 OFFSET/LIMIT
- **代码重复**：易产生重复代码
- **维护复杂**：参数数量增加时容易出错
- **学习价值**：理解底层机制，为使用 Spring Data 打基础

## 进阶知识

- **Named Queries**：在实体上定义查询
- **Criteria API**：类型安全的查询构建器
- **QueryDSL**：更强大的类型安全查询
- **JPA 2.1+**：增强的查询语言
