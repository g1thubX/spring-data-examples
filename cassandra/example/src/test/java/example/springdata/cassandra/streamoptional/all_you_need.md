# `cassandra/example/src/test/java/example/springdata/cassandra/streamoptional` 测试教程总览

## 目录内测试类一览

1. `Jsr310IntegrationTests` - 文件 `Jsr310IntegrationTests.java`
2. `StreamOptionalIntegrationTests` - 文件 `StreamOptionalIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## Jsr310IntegrationTests 教程
- **包路径**: `example.springdata.cassandra.streamoptional`
- **文件**: `Jsr310IntegrationTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration test to show the usage of JSR-310 date/time types with Spring Data Cassandra.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findOneByJsr310Types` | 针对 `findOneByJsr310Types` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `findOneByJsr310Types`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findOneByJsr310Types() {

		var order = new Order("42", LocalDate.now(), ZoneId.systemDefault());

		repository.save(order);

		assertThat(repository.findOrderByOrderDateAndZoneId(order.getOrderDate(), order.getZoneId())).isEqualTo(order);
	}
```
**关键断言**:
- assertThat(repository.findOrderByOrderDateAndZoneId(order.getOrderDate(), order.getZoneId())).isEqualTo(order);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值


---

## StreamOptionalIntegrationTests 教程
- **包路径**: `example.springdata.cassandra.streamoptional`
- **文件**: `StreamOptionalIntegrationTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration test to show the usage of Java {@link Stream} and {@link Optional} features with Spring Data Cassandra.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `providesFindOneWithOptional` | 针对 `providesFindOneWithOptional` 的业务验证 |
| 2 | `invokesDefaultMethod` | 针对 `invokesDefaultMethod` 的业务验证 |
| 3 | `useJava8StreamsWithCustomQuery` | 针对 `useJava8StreamsWithCustomQuery` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `providesFindOneWithOptional`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void providesFindOneWithOptional() {

		var homer = repository.save(new Person("1", "Homer", "Simpson"));

		assertThat(repository.findById(homer.id).isPresent()).isTrue();
		assertThat(repository.findById(homer.id + 1)).isEqualTo(Optional.<Person> empty());
	}
```
**关键断言**:
- assertThat(repository.findById(homer.id).isPresent()).isTrue();
- assertThat(repository.findById(homer.id + 1)).isEqualTo(Optional.<Person> empty());
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `invokesDefaultMethod`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void invokesDefaultMethod() {

		var homer = repository.save(new Person("1", "Homer", "Simpson"));
		var result = repository.findByPerson(homer);

		assertThat(result.isPresent()).isTrue();
		assertThat(result.get()).isEqualTo(homer);
	}
```
**关键断言**:
- assertThat(result.isPresent()).isTrue();
- assertThat(result.get()).isEqualTo(homer);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
5. 检查查询条件与返回结果
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `useJava8StreamsWithCustomQuery`
**官方注释**:
```
/**
* Streaming data from the store by using a repository method that returns a {@link Stream}. Note, that since the
* resulting {@link Stream} contains state it needs to be closed explicitly after use!
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void useJava8StreamsWithCustomQuery() {

		var homer = repository.save(new Person("1", "Homer", "Simpson"));
		var bart = repository.save(new Person("2", "Bart", "Simpson"));

		try (var stream = repository.findAll()) {
			assertThat(stream.collect(Collectors.toList())).contains(homer, bart);
		}
	}
```
**关键断言**:
- assertThat(stream.collect(Collectors.toList())).contains(homer, bart);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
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