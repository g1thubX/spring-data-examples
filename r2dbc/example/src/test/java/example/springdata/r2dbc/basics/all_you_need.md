# `r2dbc/example/src/test/java/example/springdata/r2dbc/basics` 测试教程总览

## 目录内测试类一览

1. `CustomerRepositoryIntegrationTests` - 文件 `CustomerRepositoryIntegrationTests.java`
2. `TransactionalServiceIntegrationTests` - 文件 `TransactionalServiceIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## CustomerRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.r2dbc.basics`
- **文件**: `CustomerRepositoryIntegrationTests.java`
- **技术栈**: JUnit 5, Project Reactor (Reactive), R2DBC, Spring Boot
### 类注释
```
/**
* @author Oliver Gierke
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `executesFindAll` | 针对 `executesFindAll` 的业务验证 |
| 2 | `executesAnnotatedQuery` | 针对 `executesAnnotatedQuery` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **R2DBC**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `executesFindAll`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void executesFindAll() throws IOException {

		var dave = new Customer(null, "Dave", "Matthews");
		var carter = new Customer(null, "Carter", "Beauford");

		insertCustomers(dave, carter);

		customers.findAll() //
				.as(StepVerifier::create) //
				.expectNext(dave) //
				.expectNext(carter) //
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `executesAnnotatedQuery`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void executesAnnotatedQuery() throws IOException {

		var dave = new Customer(null, "Dave", "Matthews");
		var carter = new Customer(null, "Carter", "Beauford");

		insertCustomers(dave, carter);

		customers.findByLastname("Matthews") //
				.as(StepVerifier::create) //
				.expectNext(dave) //
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值


---

## TransactionalServiceIntegrationTests 教程
- **包路径**: `example.springdata.r2dbc.basics`
- **文件**: `TransactionalServiceIntegrationTests.java`
- **技术栈**: JUnit 5, Project Reactor (Reactive), R2DBC, Spring Boot, Spring Transactions
### 类注释
```
/**
* Integration tests for {@link TransactionalService}.
*
* @author Oliver Drotbohm
* @soundtrack Shame - Tedeschi Trucks Band (Signs)
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `exceptionTriggersRollback` | 针对 `exceptionTriggersRollback` 的业务验证 |
| 2 | `limitResultSize` | 针对 `limitResultSize` 的业务验证 |
| 3 | `insertsDataTransactionally` | 针对 `insertsDataTransactionally` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **R2DBC**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `exceptionTriggersRollback`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void exceptionTriggersRollback() {

		service.save(new Customer(null, "Dave", "Matthews")) //
				.as(StepVerifier::create) //
				.expectError() // Error because of the exception triggered within the service
				.verify();

		// No data inserted due to rollback
		repository.findByLastname("Matthews") //
				.as(StepVerifier::create) //
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `limitResultSize`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void limitResultSize() {

		service.save(new Customer(null, "Carter", "Matthews")) //
				.as(StepVerifier::create) //
				.expectNextMatches(Customer::hasId) //
				.verifyComplete();

		service.save(new Customer(null, "Evad", "Matthews")) //
				.as(StepVerifier::create) //
				.expectNextMatches(Customer::hasId) //
				.verifyComplete();

		repository.findByLastname("Matthews", Limit.of(1)) //
				.as(StepVerifier::create) //
				.expectNextCount(1)
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `insertsDataTransactionally`
**核心目的**:
- 事务控制
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void insertsDataTransactionally() {

		service.save(new Customer(null, "Carter", "Beauford")) //
				.as(StepVerifier::create) //
				.expectNextMatches(Customer::hasId) //
				.verifyComplete();

		// Data inserted due to commit
		repository.findByLastname("Beauford") //
				.as(StepVerifier::create) //
				.expectNextMatches(Customer::hasId) //
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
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