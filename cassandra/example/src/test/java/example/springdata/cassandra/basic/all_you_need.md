# `cassandra/example/src/test/java/example/springdata/cassandra/basic` 测试教程总览

## 目录内测试类一览

1. `BasicUserRepositoryTests` - 文件 `BasicUserRepositoryTests.java`
2. `CassandraOperationsIntegrationTests` - 文件 `CassandraOperationsIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## BasicUserRepositoryTests 教程
- **包路径**: `example.springdata.cassandra.basic`
- **文件**: `BasicUserRepositoryTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration test showing the basic usage of {@link BasicUserRepository}.
*
* @author Oliver Gierke
* @author Thomas Darimont
* @author Christoph Strobl
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findSavedUserById` | 针对 `findSavedUserById` 的业务验证 |
| 2 | `findByAnnotatedQueryMethod` | 针对 `findByAnnotatedQueryMethod` 的业务验证 |
| 3 | `findByDerivedQueryMethod` | 针对 `findByDerivedQueryMethod` 的业务验证 |
| 4 | `findByDerivedQueryMethodWithSASI` | 针对 `findByDerivedQueryMethodWithSASI` 的业务验证 |
| 5 | `limitResultSize` | 针对 `limitResultSize` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `findSavedUserById`
**官方注释**:
```
/**
* Saving an object using the Cassandra Repository will create a persistent representation of the object in Cassandra.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findSavedUserById() {

		user = repository.save(user);

		assertThat(repository.findById(user.getId())).contains(user);
	}
```
**关键断言**:
- assertThat(repository.findById(user.getId())).contains(user);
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

#### 测试方法 `findByAnnotatedQueryMethod`
**官方注释**:
```
/**
* Cassandra can be queries by using query methods annotated with {@link @Query}.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByAnnotatedQueryMethod() {

		repository.save(user);

		assertThat(repository.findUserByIdIn(1000)).isNull();
		assertThat(repository.findUserByIdIn(42)).isEqualTo(user);
	}
```
**关键断言**:
- assertThat(repository.findUserByIdIn(1000)).isNull();
- assertThat(repository.findUserByIdIn(42)).isEqualTo(user);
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

#### 测试方法 `findByDerivedQueryMethod`
**官方注释**:
```
/**
* Spring Data Cassandra supports query derivation so annotating query methods with
* {@link org.springframework.data.cassandra.repository.Query} is optional. Querying columns other than the primary
* key requires a secondary index.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByDerivedQueryMethod() throws InterruptedException {

		session.execute("CREATE INDEX IF NOT EXISTS user_username ON users (uname);");
		/*
		  Cassandra secondary indexes are created in the background without the possibility to check
		  whether they are available or not. So we are forced to just wait. *sigh*
		 */
		Thread.sleep(1000);

		repository.save(user);

		assertThat(repository.findUserByUsername(user.getUsername())).isEqualTo(user);
	}
```
**关键断言**:
- assertThat(repository.findUserByUsername(user.getUsername())).isEqualTo(user);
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

#### 测试方法 `findByDerivedQueryMethodWithSASI`
**官方注释**:
```
/**
* Spring Data Cassandra supports {@code LIKE} and {@code CONTAINS} query keywords to for SASI indexes.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByDerivedQueryMethodWithSASI() throws InterruptedException {

		assumeThat(CassandraVersion.getReleaseVersion(session).isGreaterThanOrEqualTo(CASSANDRA_3_4)).isTrue();

		session.execute(
				"CREATE CUSTOM INDEX IF NOT EXISTS users_lname_idx_1 ON users (lname) USING 'org.apache.cassandra.index.sasi.SASIIndex';");
		/*
		  Cassandra secondary indexes are created in the background without the possibility to check
		  whether they are available or not. So we are forced to just wait. *sigh*
		 */
		Thread.sleep(1000);

		repository.save(user);

		assertThat(repository.findUsersByLastnameStartsWith("last")).contains(user);
	}
```
**关键断言**:
- assertThat(repository.findUsersByLastnameStartsWith("last")).contains(user);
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

#### 测试方法 `limitResultSize`
**官方注释**:
```
/**
* Spring Data Cassandra supports {@code Limit} to reduce the number of returned results.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void limitResultSize() throws InterruptedException {

		assumeThat(CassandraVersion.getReleaseVersion(session).isGreaterThanOrEqualTo(CASSANDRA_3_4)).isTrue();

		session.execute(
				"CREATE CUSTOM INDEX IF NOT EXISTS users_lname_idx_1 ON users (lname) USING 'org.apache.cassandra.index.sasi.SASIIndex';");
		/*
		  Cassandra secondary indexes are created in the background without the possibility to check
		  whether they are available or not. So we are forced to just wait. *sigh*
		 */
		Thread.sleep(1000);

		LongStream.range(0, 10).forEach(id -> repository.save(new User(id, user.getFirstname(), user.getLastname())));

		assertThat(repository.findUsersByLastnameStartsWith("last", Limit.of(5))).hasSize(5);
	}
```
**关键断言**:
- assertThat(repository.findUsersByLastnameStartsWith("last", Limit.of(5))).hasSize(5);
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

## CassandraOperationsIntegrationTests 教程
- **包路径**: `example.springdata.cassandra.basic`
- **文件**: `CassandraOperationsIntegrationTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration test showing the basic usage of {@link CassandraTemplate}.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `insertAndSelect` | 针对 `insertAndSelect` 的业务验证 |
| 2 | `insertAndUpdate` | 针对 `insertAndUpdate` 的业务验证 |
| 3 | `insertAsynchronously` | 针对 `insertAsynchronously` 的业务验证 |
| 4 | `selectProjections` | 针对 `selectProjections` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `insertAndSelect`
**官方注释**:
```
/**
* Cassandra {@link com.datastax.driver.core.Statement}s can be used together with {@link CassandraTemplate} and the
* mapping layer.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void insertAndSelect() {

		var insert = QueryBuilder.insertInto("users").value("user_id", QueryBuilder.literal(42L)) //
				.value("uname", QueryBuilder.literal("heisenberg")) //
				.value("fname", QueryBuilder.literal("Walter")) //
				.value("lname", QueryBuilder.literal("White")) //
				.ifNotExists(); //

		template.getCqlOperations().execute(insert.asCql());

		var user = template.selectOneById(42L, User.class);
		assertThat(user.getUsername()).isEqualTo("heisenberg");

		var users = template.select(QueryBuilder.selectFrom("users").all().asCql(), User.class);
		assertThat(users).hasSize(1);
		assertThat(users.get(0)).isEqualTo(user);
	}
```
**关键断言**:
- assertThat(user.getUsername()).isEqualTo("heisenberg");
- assertThat(users).hasSize(1);
- assertThat(users.get(0)).isEqualTo(user);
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

#### 测试方法 `insertAndUpdate`
**官方注释**:
```
/**
* Objects can be inserted and updated using {@link CassandraTemplate}. What you {@code update} is what you
* {@code select}.
*/
```
**核心目的**:
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void insertAndUpdate() {

		var user = new User();
		user.setId(42L);
		user.setUsername("heisenberg");
		user.setFirstname("Walter");
		user.setLastname("White");

		template.insert(user);

		user.setFirstname(null);
		template.update(user);

		var loaded = template.selectOneById(42L, User.class);
		assertThat(loaded.getUsername()).isEqualTo("heisenberg");
		assertThat(loaded.getFirstname()).isNull();
	}
```
**关键断言**:
- assertThat(loaded.getUsername()).isEqualTo("heisenberg");
- assertThat(loaded.getFirstname()).isNull();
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

#### 测试方法 `insertAsynchronously`
**官方注释**:
```
/**
* Asynchronous query execution using callbacks.
*/
```
**核心目的**:
- 异步处理
- 数据查询
- 断言校验
**完整代码**:
```java
	void insertAsynchronously() throws InterruptedException {

		var user = new User();
		user.setId(42L);
		user.setUsername("heisenberg");
		user.setFirstname("Walter");
		user.setLastname("White");

		final var countDownLatch = new CountDownLatch(1);

		var asyncTemplate = new AsyncCassandraTemplate(session);

		var future = asyncTemplate.insert(user);

		future.whenComplete((it, ex) -> {
			var loaded = template.selectOneById(it.getId(), User.class);
			assertThat(loaded).isEqualTo(it);
		});
	}
```
**关键断言**:
- assertThat(loaded).isEqualTo(it);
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

#### 测试方法 `selectProjections`
**官方注释**:
```
/**
* {@link CassandraTemplate} allows selection of projections on template-level. All basic data types including
* {@link Row} can be selected.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void selectProjections() {

		var user = new User();
		user.setId(42L);
		user.setUsername("heisenberg");
		user.setFirstname("Walter");
		user.setLastname("White");

		template.insert(user);

		var id = template.selectOne(QueryBuilder.selectFrom("users").column("user_id").asCql(), Long.class);
		assertThat(id).isEqualTo(user.getId());

		var row = template.selectOne(QueryBuilder.selectFrom("users").column("user_id").asCql(), Row.class);
		assertThat(row.getLong(0)).isEqualTo(user.getId());

		Map<String, Object> map = template.selectOne(QueryBuilder.selectFrom("users").all().asCql(), Map.class);
		assertThat(map).containsEntry("user_id", user.getId());
		assertThat(map).containsEntry("fname", "Walter");
	}
```
**关键断言**:
- assertThat(id).isEqualTo(user.getId());
- assertThat(row.getLong(0)).isEqualTo(user.getId());
- assertThat(map).containsEntry("user_id", user.getId());
- assertThat(map).containsEntry("fname", "Walter");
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