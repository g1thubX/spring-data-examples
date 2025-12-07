# ApplicationConfigurationTest 测试说明书

## 概述

本测试类验证了 Spring Data 对多存储后端的支持，展示了在同一个应用中混合使用 JPA（关系数据库）和 MongoDB（文档数据库），使每个实体自动路由到正确的数据存储。

## 测试目标

| 目标 | 描述 |
|------|------|
| **多存储支持** | 验证应用能同时使用多个数据存储 |
| **自动路由** | 验证实体自动路由到正确的存储后端 |
| **存储隔离** | 验证不同实体使用不同的存储 |

## 技术栈

- **Spring Data JPA**：关系数据库（PostgreSQL）
- **Spring Data MongoDB**：文档数据库（MongoDB）
- **Spring Data Repositories**：统一仓库抽象

## 测试配置

```java
@SpringBootTest
class ApplicationConfigurationTest {
    
    @Autowired ApplicationContext context;
    
    @TestConfiguration
    static class Infrastructure {
        @Bean
        @ServiceConnection
        MongoDBContainer mongoDBContainer() {
            return new MongoDBContainer(...);
        }
    }
}
```

## 核心测试

### `repositoriesAreAssignedToAppropriateStores()`

```java
@Test
void repositoriesAreAssignedToAppropriateStores() {
    var repositories = new Repositories(context);
    
    // Customer 使用 JPA（关系数据库）
    assertThat(repositories.getEntityInformationFor(Customer.class))
        .isInstanceOf(JpaEntityInformation.class);
    
    // Order 使用 MongoDB（文档数据库）
    assertThat(repositories.getEntityInformationFor(Order.class))
        .isInstanceOf(MongoEntityInformation.class);
}
```

## 实体结构

### Customer - JPA 实体

```java
@Entity
@Table(name = "customers")
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    
    String name;
    String email;
}
```

### Order - MongoDB 文档

```java
@Document(collection = "orders")
public class Order {
    @Id
    ObjectId id;
    
    String orderNumber;
    BigDecimal total;
}
```

## 自动路由机制

```
Spring Data Repository 请求
    ↓
Repositories 分析实体类型
    ├─ Customer → JPA EntityInformation → 关系数据库
    └─ Order → MongoEntityInformation → MongoDB
    ↓
路由到正确的存储后端
```

## 配置方式

```java
@Configuration
public class MultiStoreConfiguration {
    
    // 启用 JPA 仓库
    @EnableJpaRepositories(
        basePackages = "example.springdata.multistore.customer"
    )
    
    // 启用 MongoDB 仓库
    @EnableMongoRepositories(
        basePackages = "example.springdata.multistore.shop"
    )
}
```

## 关键概念

| 概念 | 说明 |
|------|------|
| **EntityInformation** | 实体的存储后端信息 |
| **JpaEntityInformation** | JPA 实体信息 |
| **MongoEntityInformation** | MongoDB 实体信息 |
| **Repositories** | 统一的仓库查询接口 |

## 使用场景

```java
// Customer 仓库
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    List<Customer> findByEmail(String email);
}

// Order 仓库
public interface OrderRepository extends MongoRepository<Order, ObjectId> {
    List<Order> findByOrderNumber(String orderNumber);
}

// 自动路由到各自的存储
@Service
public class OrderService {
    @Autowired CustomerRepository customerRepository;
    @Autowired OrderRepository orderRepository;
    
    public void placeOrder(Customer customer, Order order) {
        customerRepository.save(customer);      // 保存到 JPA
        orderRepository.save(order);            // 保存到 MongoDB
    }
}
```

## 优势

| 优势 | 说明 |
|------|------|
| **最优选择** | 为每个数据类型选择最适合的存储 |
| **灵活性** | 混合不同的数据模型 |
| **统一接口** | 保持代码风格一致 |
| **可维护性** | 清晰的数据划分 |

## 注意事项

1. **跨存储事务**：无法在一个事务中同时修改两个存储的数据
2. **联接操作**：无法使用 SQL JOIN 跨存储查询
3. **一致性**：需要自己管理多存储间的数据一致性

## 要点总结

- Spring Data 支持在同一应用中使用多个存储
- 自动路由实体到正确的存储后端
- 每种数据模型选择最适合的数据库
- 保持代码风格和接口的一致性
