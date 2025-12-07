# `rest/projections/src/test/java/example/springdata/rest/projections` 测试教程总览

## 目录内测试类一览

1. `ApplicationIntegrationTests` - 文件 `ApplicationIntegrationTests.java`
2. `SimpleProjectionTests` - 文件 `SimpleProjectionTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ApplicationIntegrationTests 教程
- **包路径**: `example.springdata.rest.projections`
- **文件**: `ApplicationIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration tests to bootstrap the application.
*
* @author Oliver Gierke
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `initializesRepositoryWithSampleData` | 针对 `initializesRepositoryWithSampleData` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `initializesRepositoryWithSampleData`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void initializesRepositoryWithSampleData() {

		var result = repository.findAll();

		assertThat(result).hasSize(1);
	}
```
**关键断言**:
- assertThat(result).hasSize(1);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值


---

## SimpleProjectionTests 教程
- **包路径**: `example.springdata.rest.projections`
- **文件**: `SimpleProjectionTests.java`
- **技术栈**: AssertJ, JUnit 5
### 类注释
```
/**
* Test cases showing the programmatic use of a {@link ProjectionFactory}.
*
* @author Oliver Gierke
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `createMapBackedProjection` | 针对 `createMapBackedProjection` 的业务验证 |
| 2 | `createsProxyForSourceMap` | 针对 `createsProxyForSourceMap` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
### 测试方法详解
#### 测试方法 `createMapBackedProjection`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void createMapBackedProjection() {

		var customer = factory.createProjection(Customer.class);
		customer.setFirstname("Dave");
		customer.setLastname("Matthews");

		// Verify accessors work
		assertThat(customer.getFirstname()).isEqualTo("Dave");
		assertThat(customer.getLastname()).isEqualTo("Matthews");

		// Verify evaluating a SpEL expression
		assertThat(customer.getFullName()).isEqualTo("Dave Matthews");
	}
```
**关键断言**:
- assertThat(customer.getFirstname()).isEqualTo("Dave");
- assertThat(customer.getLastname()).isEqualTo("Matthews");
- assertThat(customer.getFullName()).isEqualTo("Dave Matthews");
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `createsProxyForSourceMap`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void createsProxyForSourceMap() {

		Map<String, Object> backingMap = new HashMap<>();
		backingMap.put("firstname", "Dave");
		backingMap.put("lastname", "Matthews");

		var customer = factory.createProjection(Customer.class, backingMap);

		// Verify accessors work
		assertThat(customer.getFirstname()).isEqualTo("Dave");
		assertThat(customer.getLastname()).isEqualTo("Matthews");
	}
```
**关键断言**:
- assertThat(customer.getFirstname()).isEqualTo("Dave");
- assertThat(customer.getLastname()).isEqualTo("Matthews");
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值


---

## 调试通用清单
- [ ] 确认 `application.properties` / `test` 配置正确
- [ ] 检查数据库/外部服务是否可用（容器或本地实例）
- [ ] 若测试依赖随机数据，确保断言不依赖具体顺序
- [ ] 使用断点 + Evaluate Expression 理解中间变量
- [ ] 测试失败时，优先查看抛出的异常与堆栈信息

## 参考资料
- [Spring Guides](https://spring.io/guides)
- [Spring Data 官方站点](https://spring.io/projects/spring-data)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [AssertJ 文档](https://assertj.github.io/doc/)

---
*共收录 2 个测试类，建议逐个练习以掌握对应技术点*