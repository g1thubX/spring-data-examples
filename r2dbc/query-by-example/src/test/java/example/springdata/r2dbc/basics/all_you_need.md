# `r2dbc/query-by-example/src/test/java/example/springdata/r2dbc/basics` 测试教程总览

## 目录内测试类一览

1. `PersonRepositoryIntegrationTests` - 文件 `PersonRepositoryIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## PersonRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.r2dbc.basics`
- **文件**: `PersonRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, Project Reactor (Reactive), R2DBC, Spring Boot
### 类注释
```
/**
* Integration test showing the usage of R2DBC Query-by-Example support through Spring Data repositories.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `countBySimpleExample` | 针对 `countBySimpleExample` 的业务验证 |
| 2 | `ignorePropertiesAndMatchByAge` | 针对 `ignorePropertiesAndMatchByAge` 的业务验证 |
| 3 | `substringMatching` | 针对 `substringMatching` 的业务验证 |
| 4 | `matchStartingStringsIgnoreCase` | 针对 `matchStartingStringsIgnoreCase` 的业务验证 |
| 5 | `configuringMatchersUsingLambdas` | 针对 `configuringMatchersUsingLambdas` 的业务验证 |
| 6 | `valueTransformer` | 针对 `valueTransformer` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **R2DBC**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `countBySimpleExample`
**核心目的**:
- 断言校验
**完整代码**:
```java
	void countBySimpleExample() {

		var example = Example.of(new Person(null, null, "White", null));

		people.count(example).as(StepVerifier::create) //
				.expectNext(3L) //
				.verifyComplete();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `ignorePropertiesAndMatchByAge`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void ignorePropertiesAndMatchByAge() {

		var example = Example.of(flynn, matching(). //
				withIgnorePaths("firstname", "lastname"));

		people.findOne(example) //
				.as(StepVerifier::create) //
				.expectNext(flynn) //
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

#### 测试方法 `substringMatching`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void substringMatching() {

		var example = Example.of(new Person(null, "er", null, null), matching(). //
				withStringMatcher(StringMatcher.ENDING));

		people.findAll(example).collectList() //
				.as(StepVerifier::create) //
				.consumeNextWith(actual -> {
					assertThat(actual).containsExactlyInAnyOrder(skyler, walter);
				}) //
				.verifyComplete();
	}
```
**关键断言**:
- assertThat(actual).containsExactlyInAnyOrder(skyler, walter);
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

#### 测试方法 `matchStartingStringsIgnoreCase`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void matchStartingStringsIgnoreCase() {

		var example = Example.of(new Person(null, "Walter", "WHITE", null), matching(). //
				withIgnorePaths("age"). //
				withMatcher("firstname", startsWith()). //
				withMatcher("lastname", ignoreCase()));

		people.findAll(example).collectList() //
				.as(StepVerifier::create) //
				.consumeNextWith(actual -> {
					assertThat(actual).containsExactlyInAnyOrder(flynn, walter);
				}) //
				.verifyComplete();
	}
```
**关键断言**:
- assertThat(actual).containsExactlyInAnyOrder(flynn, walter);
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

#### 测试方法 `configuringMatchersUsingLambdas`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void configuringMatchersUsingLambdas() {

		var example = Example.of(new Person(null, "Walter", "WHITE", null), matching(). //
				withIgnorePaths("age"). //
				withMatcher("firstname", GenericPropertyMatcher::startsWith). //
				withMatcher("lastname", GenericPropertyMatcher::ignoreCase));

		people.findAll(example).collectList() //
				.as(StepVerifier::create) //
				.consumeNextWith(actual -> {
					assertThat(actual).containsExactlyInAnyOrder(flynn, walter);
				}) //
				.verifyComplete();
	}
```
**关键断言**:
- assertThat(actual).containsExactlyInAnyOrder(flynn, walter);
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

#### 测试方法 `valueTransformer`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void valueTransformer() {

		var example = Example.of(new Person(null, null, "White", 99), matching(). //
				withMatcher("age", matcher -> matcher.transform(value -> Optional.of(50))));

		people.findAll(example).collectList() //
				.as(StepVerifier::create) //
				.consumeNextWith(actual -> {
					assertThat(actual).containsExactlyInAnyOrder(walter);
				}) //
				.verifyComplete();
	}
```
**关键断言**:
- assertThat(actual).containsExactlyInAnyOrder(walter);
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
*共收录 1 个测试类，建议逐个练习以掌握对应技术点*