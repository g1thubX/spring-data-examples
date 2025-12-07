# PersonRepositoryIntegrationTest 测试说明书

## 概述

本测试类验证了 Spring Data 对基于内存 Map 的数据存储的支持。它展示了使用 `MapRepository` 进行 CRUD 操作和查询，无需任何真实数据库后端，完全基于内存 Map 实现数据持久化。

## 测试目标

| 目标 | 描述 |
|------|------|
| **Map 仓库基础** | 验证 Spring Data Map Repository 的 CRUD 功能 |
| **自定义查询** | 验证基于方法名推导的查询在 Map 上的实现 |
| **内存数据操作** | 验证数据保存、检索和查询的正确性 |
| **示例实现** | 展示如何为自定义存储后端实现 Spring Data |

## 技术栈

### 核心框架
- **Spring Data Map**：基于 Map 的仓库实现
- **Spring Data Commons**：仓库抽象
- **MapRepository**：自定义 Map 仓库接口

## 测试配置

### 注解说明

```java
@SpringBootTest          // 启动 Spring Boot 上下文
class PersonRepositoryIntegrationTest
```

### 配置类

```java
@SpringBootApplication
@EnableMapRepositories   // 启用 Map 仓库支持
static class Config {}
```

**@EnableMapRepositories**：
- 扫描并注册 Map 仓库
- 使用内存 Map 作为存储后端
- 每个仓库映射到一个 Map

### 资源注入

```java
@Autowired PersonRepository repository;  // Map 仓库接口
```

## 核心测试用例

### 1. `storesPerson()` - 保存和检索

**方法签名**：
```java
public interface PersonRepository extends CrudRepository<Person, Long> {
    // 继承 CRUD 操作
}
```

**测试操作**：
```java
@Test
void storesPerson() {
    // 1. 创建人物对象
    var person = repository.save(
        new Person("Dave", "Matthews", 47)
    );
    
    // 2. 通过 ID 检索
    assertThat(repository.findById(person.getId()))
        .hasValue(person);  // 验证返回完全相同的对象
}
```

**执行流程**：
```
Person 对象 → save()
    ↓
内存 Map 存储
    ├─ key: person.id（自动生成或指定）
    └─ value: person 对象
    ↓
findById() 查询
    ↓
从 Map 中获取对象
    ↓
返回相同的对象实例
```

**ID 生成**：
```java
// 自动生成 ID（Long 类型）
// 每次 save() 时自增
var person1 = repository.save(...);  // id = 1
var person2 = repository.save(...);  // id = 2
```

---

### 2. `findsPersonByAge()` - 条件查询

**方法签名**：
```java
public interface PersonRepository extends CrudRepository<Person, Long> {
    List<Person> findByAgeGreaterThan(int age);  // 查询衍生方法
}
```

**测试操作**：
```java
@Test
void findsPersonByAge() {
    // 1. 保存两个测试数据
    var dave = repository.save(
        new Person("Dave", "Matthews", 47)
    );
    var oliver = repository.save(
        new Person("Oliver August", "Matthews", 7)
    );
    
    // 2. 执行条件查询：年龄 > 18
    var result = repository.findByAgeGreaterThan(18);
    
    // 3. 验证结果
    assertThat(result)
        .contains(dave)           // Dave (47) 满足条件
        .doesNotContain(oliver);  // Oliver (7) 不满足条件
}
```

**查询执行**：
```
遍历内存 Map 中所有 Person 对象
    ↓
检查 person.age > 18
    ├─ Dave: 47 > 18 ✓ 添加到结果
    └─ Oliver: 7 > 18 ✗ 排除
    ↓
返回符合条件的 List
```

**方法名解析**：
- `findBy`：查询操作
- `Age`：对象的 age 属性
- `GreaterThan`：大于操作符（>）

**等价的手动实现**：
```java
public List<Person> findByAgeGreaterThan(int age) {
    return people.values().stream()
        .filter(p -> p.getAge() > age)
        .collect(Collectors.toList());
}
```

## Person 实体结构

```java
public class Person {
    @Id
    private Long id;              // 唯一标识
    
    private String firstname;
    private String lastname;
    private int age;
    
    public Person(String firstname, String lastname, int age) {
        this.firstname = firstname;
        this.lastname = lastname;
        this.age = age;
    }
}
```

## Map 仓库的内部实现

### 存储结构

```java
// Map Repository 的内部存储
Map<Long, Person> storage = new HashMap<>();

// save() 操作
storage.put(person.getId(), person);

// findById() 操作
Person found = storage.get(id);

// findByAgeGreaterThan() 操作
storage.values().stream()
    .filter(p -> p.getAge() > age)
    .collect(toList());
```

### 仓库实现

```java
public class MapRepository<T, ID> implements CrudRepository<T, ID> {
    
    private Map<ID, T> storage = new HashMap<>();
    private AtomicLong idGenerator = new AtomicLong(0);
    
    @Override
    public <S extends T> S save(S entity) {
        if (entity.getId() == null) {
            entity.setId((ID) Long.valueOf(idGenerator.incrementAndGet()));
        }
        storage.put(entity.getId(), entity);
        return entity;
    }
    
    @Override
    public Optional<T> findById(ID id) {
        return Optional.ofNullable(storage.get(id));
    }
    
    @Override
    public List<T> findAll() {
        return new ArrayList<>(storage.values());
    }
    
    // ... 其他 CRUD 方法
}
```

## CrudRepository 接口

### 提供的方法

| 方法 | 功能 |
|------|------|
| `save(T)` | 保存或更新 |
| `findById(ID)` | 按 ID 查询 |
| `findAll()` | 查询所有 |
| `count()` | 计数 |
| `delete(T)` | 删除 |
| `deleteById(ID)` | 按 ID 删除 |

## 使用场景

### 场景 1：单元测试

```java
// 不需要真实数据库，使用内存 Map 仓库
@DataMapTest
class PersonServiceTest {
    @Autowired PersonRepository repository;
    
    @Test
    void testService() {
        var person = new Person("Test", "User", 30);
        repository.save(person);
        // 测试业务逻辑...
    }
}
```

### 场景 2：原型开发

```java
// 快速原型，不用搭建数据库
@SpringBootApplication
@EnableMapRepositories
public class DemoApplication {
    public static void main(String[] args) {
        // 即可运行，无需数据库配置
    }
}
```

### 场景 3：示例实现

```java
// 学习 Spring Data Repository 概念
// 理解如何为自定义存储后端实现仓库
```

## 局限性

### Map 存储的限制

| 限制 | 说明 |
|------|------|
| **持久化** | 应用停止后数据丢失 |
| **并发** | 线程安全性需要额外处理 |
| **查询能力** | 不支持复杂的 SQL 查询 |
| **事务** | 无真实事务支持 |
| **索引** | 所有查询都是全表扫描 |
| **大数据** | 内存受限，不支持大数据集 |

## 对比其他数据存储

| 特性 | Map | JPA | MongoDB | Redis |
|------|-----|-----|---------|-------|
| 持久化 | 否 | 是 | 是 | 是 |
| 类型安全 | 部分 | 是 | 部分 | 否 |
| 事务 | 否 | 是 | 是 | 部分 |
| 查询语言 | 方法推导 | JPQL | Query | 命令 |
| 关系支持 | 否 | 是 | 否 | 否 |

## 测试数据生命周期

```
@Test 开始
    ↓
repository.save(person1)
    ├─ person1.id = 1
    └─ Map { 1: person1 }
    ↓
repository.save(person2)
    ├─ person2.id = 2
    └─ Map { 1: person1, 2: person2 }
    ↓
repository.findByAgeGreaterThan(18)
    └─ 返回 [person1]
    ↓
@Test 结束
    └─ 内存 Map 被清空（新的 Spring 上下文）
```

## Spring Data Repository 学习路径

1. **Map Repository**（当前）
   - 理解基础仓库概念
   - 学习查询衍生方法
   
2. **JPA Repository**
   - 学习 ORM 映射
   - 理解关系管理
   
3. **MongoDB Repository**
   - 理解文档存储
   - 学习聚合框架
   
4. **Custom Repository**
   - 实现自定义后端
   - 创建特定存储仓库

## 查询衍生方法

### 支持的操作符

| 操作符 | JPQL 等价 | 示例 |
|--------|----------|------|
| `GreaterThan` | `>` | `findByAgeGreaterThan(30)` |
| `LessThan` | `<` | `findByAgeLessThan(30)` |
| `Between` | `BETWEEN` | `findByAgeBetween(20, 30)` |
| `Containing` | `LIKE %x%` | `findByFirstnameContaining("Dave")` |
| `In` | `IN (...)` | `findByAgeIn(list)` |
| `OrderBy` | `ORDER BY` | `findByAgeGreaterThanOrderByFirstname(30)` |

## 实际代码示例

### 完整的查询示例

```java
// 多条件查询
List<Person> result = repository.findByFirstnameAndAgeGreaterThan("Dave", 40);

// 带排序的查询
List<Person> result = repository
    .findByAgeGreaterThanOrderByFirstname(30);

// 分页查询（如果支持 PagingAndSortingRepository）
Page<Person> page = repository.findByAgeGreaterThan(30, PageRequest.of(0, 10));
```

## 关键学习点

1. **Repository 抽象**：统一的数据访问接口
2. **查询衍生**：方法名自动转换为查询逻辑
3. **CRUD 操作**：基本的创建、读取、更新、删除
4. **内存存储**：理解最简单的存储实现
5. **Spring Data 概念**：基础概念在各存储上的应用

## 要点总结

- **简单有效**：Map 存储适合学习和原型开发
- **方法推导**：自动解析方法名为查询条件
- **无数据库**：无需安装和配置数据库
- **快速测试**：编写单元测试无需 @DataJpaTest 等复杂配置
- **学习价值**：理解 Spring Data 核心概念的基础

## 扩展知识

- **MapRepository 源码**：了解仓库的实现细节
- **Spring Data Commons**：所有 Spring Data 项目的基础
- **自定义仓库**：为其他存储后端实现 Repository
- **Repository Factory**：了解仓库的创建机制
