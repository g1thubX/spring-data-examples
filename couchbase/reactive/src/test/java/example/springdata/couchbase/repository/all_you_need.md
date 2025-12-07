# `couchbase/reactive/src/test/java/example/springdata/couchbase/repository` 测试教程总览

## 目录内测试类一览

1. `ReactiveAirlineRepositoryIntegrationTests` - 文件 `ReactiveAirlineRepositoryIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ReactiveAirlineRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.couchbase.repository`
- **文件**: `ReactiveAirlineRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, Couchbase, JUnit 5, Project Reactor (Reactive), Spring Boot
### 类注释
```
/**
* Integration tests showing basic CRUD operations through {@link ReactiveAirlineRepository}
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldFindAirlineN1ql` | 针对 `shouldFindAirlineN1ql` 的业务验证 |
| 2 | `shouldFindById` | 针对 `shouldFindById` 的业务验证 |
| 3 | `shouldFindAll` | 针对 `shouldFindAll` 的业务验证 |
| 4 | `shouldCreateAirline` | 针对 `shouldCreateAirline` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Couchbase**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `shouldFindAirlineN1ql`
**官方注释**:
```
/**
* The derived query executes a N1QL query emitting a single element.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void shouldFindAirlineN1ql() {

		airlineRepository.findByIata("TQ") //
				.as(StepVerifier::create) //
				.assertNext(it -> {
					assertThat(it.getCallsign()).isEqualTo("TXW");
				}).verifyComplete();
	}
```
**关键断言**:
- .assertNext(it -> {
- assertThat(it.getCallsign()).isEqualTo("TXW");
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

#### 测试方法 `shouldFindById`
**官方注释**:
```
/**
* The derived query executes a N1QL query and the emitted element is used to invoke
* {@link org.springframework.data.repository.reactive.ReactiveCrudRepository#findById(Object)} for an Id-based
* lookup. Queries without a result do not emit a value.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void shouldFindById() {

		Mono<Airline> airline = airlineRepository.findByIata("TQ") //
				.map(Airline::getId) //
				.flatMap(airlineRepository::findById);

		airline.as(StepVerifier::create) //
				.assertNext(it -> {

					assertThat(it.getCallsign()).isEqualTo("TXW");
				}).verifyComplete();

	}
```
**关键断言**:
- .assertNext(it -> {
- assertThat(it.getCallsign()).isEqualTo("TXW");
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

#### 测试方法 `shouldFindAll`
**官方注释**:
```
/**
* Find all {@link Airline}s applying the {@code airlines/all} view.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void shouldFindAll() {
		airlineRepository.findAllBy().count() //
				.as(StepVerifier::create) //
				.assertNext(count -> {

					assertThat(count).isGreaterThan(100);
				}).verifyComplete();
	}
```
**关键断言**:
- .assertNext(count -> {
- assertThat(count).isGreaterThan(100);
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

#### 测试方法 `shouldCreateAirline`
**官方注释**:
```
/**
* Created elements are emitted by the
* {@link org.springframework.data.repository.reactive.ReactiveCrudRepository#save(Object)} method.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	public void shouldCreateAirline() {

		Airline airline = new Airline();

		airline.setId("LH");
		airline.setIata("LH");
		airline.setIcao("DLH");
		airline.setCallsign("Lufthansa");
		airline.setName("Lufthansa");
		airline.setCountry("Germany");

		Mono<Airline> airlineMono = airlineRepository.save(airline) //
				.map(Airline::getId) //
				.flatMap(airlineRepository::findById);

		airlineMono.as(StepVerifier::create) //
				.expectNext(airline) //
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
*共收录 1 个测试类，建议逐个练习以掌握对应技术点*