# `cassandra/example/src/test/java/example/springdata/cassandra/optimisticlocking` 测试教程总览

## 目录内测试类一览

1. `OptimisticPersonRepositoryTests` - 文件 `OptimisticPersonRepositoryTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## OptimisticPersonRepositoryTests 教程
- **包路径**: `example.springdata.cassandra.optimisticlocking`
- **文件**: `OptimisticPersonRepositoryTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration test showing the basic usage of Optimistic Locking through {@link OptimisticPersonRepository}.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `insertShouldIncrementVersion` | 针对 `insertShouldIncrementVersion` 的业务验证 |
| 2 | `updateShouldDetectChangedEntity` | 针对 `updateShouldDetectChangedEntity` 的业务验证 |
| 3 | `updateUsingLightWeightTransactions` | 针对 `updateUsingLightWeightTransactions` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `insertShouldIncrementVersion`
**官方注释**:
```
/**
* Saving an object using the Cassandra Repository will create a persistent representation of the object in Cassandra
* and increment the version property.
*/
```
**核心目的**:
- 数据保存
- 断言校验
**完整代码**:
```java
	void insertShouldIncrementVersion() {

		var person = new OptimisticPerson(42L, 0, "Walter White");

		var saved = repository.save(person);

		assertThat(saved.version()).isGreaterThan(0);
	}
```
**关键断言**:
- assertThat(saved.version()).isGreaterThan(0);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `updateShouldDetectChangedEntity`
**官方注释**:
```
/**
* Modifying an existing object will update the last modified fields.
*/
```
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void updateShouldDetectChangedEntity() {

		var person = new OptimisticPerson(42L, 0, "Walter White");

		// Load the person because we intend to change it.
		var saved = repository.save(person);

		// Another process has changed the person object in the meantime.
		var anotherProcess = repository.findById(person.id()).get();
		anotherProcess = anotherProcess.withName("Heisenberg");
		repository.save(anotherProcess);

		// Now it's our turn to modify the object...
		var ourSaved = saved.withName("Walter");

		// ...which fails with a OptimisticLockingFailureException, using LWT under the hood.
		assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> repository.save(ourSaved));
	}
```
**关键断言**:
- assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> repository.save(ourSaved));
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

#### 测试方法 `updateUsingLightWeightTransactions`
**官方注释**:
```
/**
* This tests uses lightweight transactions by leveraging mapped {@code IF} conditions with the {@code UPDATE}
* statement through {@link CassandraOperations#update(Object, UpdateOptions)}.
*/
```
**核心目的**:
- 事务控制
- 数据更新
- 断言校验
**完整代码**:
```java
	void updateUsingLightWeightTransactions() {

		var person = new SimplePerson();
		person.setId(42L);
		person.setName("Walter White");

		operations.insert(person);

		var success = operations.update(person,
				UpdateOptions.builder().ifCondition(Criteria.where("name").is("Walter White")).build());

		assertThat(success.wasApplied()).isTrue();

		var failed = operations.update(person,
				UpdateOptions.builder().ifCondition(Criteria.where("name").is("Heisenberg")).build());

		assertThat(failed.wasApplied()).isFalse();
	}
```
**关键断言**:
- assertThat(success.wasApplied()).isTrue();
- assertThat(failed.wasApplied()).isFalse();
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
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