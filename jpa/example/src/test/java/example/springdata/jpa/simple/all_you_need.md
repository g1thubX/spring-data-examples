# `jpa/example/src/test/java/example/springdata/jpa/simple` 测试教程总览

## 目录内测试类一览

1. `SimpleUserRepositoryTests` - 文件 `SimpleUserRepositoryTests.java`
2. `VirtualThreadsTests` - 文件 `VirtualThreadsTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## SimpleUserRepositoryTests 教程
- **包路径**: `example.springdata.jpa.simple`
- **文件**: `SimpleUserRepositoryTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot, Spring Transactions
### 类注释
```
/**
* Integration test showing the basic usage of {@link SimpleUserRepository}.
*
* @author Oliver Gierke
* @author Thomas Darimont
* @author Christoph Strobl
* @author Divya Srivastava
* @author Jens Schauder
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findSavedUserById` | 针对 `findSavedUserById` 的业务验证 |
| 2 | `findSavedUserByLastname` | 针对 `findSavedUserByLastname` 的业务验证 |
| 3 | `findLimitedNumberOfUsersViaDerivedQuery` | 针对 `findLimitedNumberOfUsersViaDerivedQuery` 的业务验证 |
| 4 | `findLimitedNumberOfUsersViaAnnotatedQuery` | 针对 `findLimitedNumberOfUsersViaAnnotatedQuery` 的业务验证 |
| 5 | `findByFirstnameOrLastname` | 针对 `findByFirstnameOrLastname` 的业务验证 |
| 6 | `useOptionalAsReturnAndParameterType` | 针对 `useOptionalAsReturnAndParameterType` 的业务验证 |
| 7 | `removeByLastname` | 针对 `removeByLastname` 的业务验证 |
| 8 | `useSliceToLoadContent` | 针对 `useSliceToLoadContent` 的业务验证 |
| 9 | `findFirst2ByOrderByLastnameAsc` | 针对 `findFirst2ByOrderByLastnameAsc` 的业务验证 |
| 10 | `findTop2ByWithSort` | 针对 `findTop2ByWithSort` 的业务验证 |
| 11 | `findByFirstnameOrLastnameUsingSpEL` | 针对 `findByFirstnameOrLastnameUsingSpEL` 的业务验证 |
| 12 | `useJava8StreamsWithCustomQuery` | 针对 `useJava8StreamsWithCustomQuery` 的业务验证 |
| 13 | `useJava8StreamsWithDerivedQuery` | 针对 `useJava8StreamsWithDerivedQuery` 的业务验证 |
| 14 | `rejectsStreamExecutionIfNoSurroundingTransactionActive` | 针对 `rejectsStreamExecutionIfNoSurroundingTransactionActive` 的业务验证 |
| 15 | `supportsCompletableFuturesAsReturnTypeWrapper` | 针对 `supportsCompletableFuturesAsReturnTypeWrapper` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `findSavedUserById`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findSavedUserById() {

		user = repository.save(user);

		assertThat(repository.findById(user.getId())).hasValue(user);
	}
```
**关键断言**:
- assertThat(repository.findById(user.getId())).hasValue(user);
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

#### 测试方法 `findSavedUserByLastname`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findSavedUserByLastname() {

		user = repository.save(user);

		assertThat(repository.findByLastname("lastname")).contains(user);
	}
```
**关键断言**:
- assertThat(repository.findByLastname("lastname")).contains(user);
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

#### 测试方法 `findLimitedNumberOfUsersViaDerivedQuery`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void findLimitedNumberOfUsersViaDerivedQuery() {

		IntStream.range(0, 10).forEach($ -> repository.save(new User(user.getFirstname(), user.getLastname())));

		assertThat(repository.findByLastname("lastname", Limit.of(5))).hasSize(5);
	}
```
**关键断言**:
- assertThat(repository.findByLastname("lastname", Limit.of(5))).hasSize(5);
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

#### 测试方法 `findLimitedNumberOfUsersViaAnnotatedQuery`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void findLimitedNumberOfUsersViaAnnotatedQuery() {

		IntStream.range(0, 10).forEach($ -> repository.save(new User(user.getFirstname(), user.getLastname())));

		assertThat(repository.findByFirstname(user.getFirstname(), Limit.of(5))).hasSize(5);
	}
```
**关键断言**:
- assertThat(repository.findByFirstname(user.getFirstname(), Limit.of(5))).hasSize(5);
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

#### 测试方法 `findByFirstnameOrLastname`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByFirstnameOrLastname() {

		user = repository.save(user);

		assertThat(repository.findByFirstnameOrLastname("lastname")).contains(user);
	}
```
**关键断言**:
- assertThat(repository.findByFirstnameOrLastname("lastname")).contains(user);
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

#### 测试方法 `useOptionalAsReturnAndParameterType`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void useOptionalAsReturnAndParameterType() {

		assertThat(repository.findByUsername(Optional.of("foobar"))).isEmpty();

		repository.save(user);

		assertThat(repository.findByUsername(Optional.of("foobar"))).isPresent();
	}
```
**关键断言**:
- assertThat(repository.findByUsername(Optional.of("foobar"))).isEmpty();
- assertThat(repository.findByUsername(Optional.of("foobar"))).isPresent();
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

#### 测试方法 `removeByLastname`
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void removeByLastname() {

		// create a 2nd user with the same lastname as user
		var user2 = new User();
		user2.setLastname(user.getLastname());

		// create a 3rd user as control group
		var user3 = new User();
		user3.setLastname("no-positive-match");

		repository.saveAll(Arrays.asList(user, user2, user3));

		assertThat(repository.removeByLastname(user.getLastname())).isEqualTo(2L);
		assertThat(repository.existsById(user3.getId())).isTrue();
	}
```
**关键断言**:
- assertThat(repository.removeByLastname(user.getLastname())).isEqualTo(2L);
- assertThat(repository.existsById(user3.getId())).isTrue();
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

#### 测试方法 `useSliceToLoadContent`
**核心目的**:
- 分页/切片查询
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void useSliceToLoadContent() {

		repository.deleteAll();

		// int repository with some values that can be ordered
		var totalNumberUsers = 11;
		List<User> source = new ArrayList<>(totalNumberUsers);

		for (var i = 1; i <= totalNumberUsers; i++) {

			var user = new User();
			user.setLastname(this.user.getLastname());
			user.setUsername(user.getLastname() + "-" + String.format("%03d", i));
			source.add(user);
		}

		repository.saveAll(source);

		var users = repository.findByLastnameOrderByUsernameAsc(this.user.getLastname(), PageRequest.of(1, 5));

		assertThat(users).containsAll(source.subList(5, 10));
	}
```
**关键断言**:
- assertThat(users).containsAll(source.subList(5, 10));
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

#### 测试方法 `findFirst2ByOrderByLastnameAsc`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findFirst2ByOrderByLastnameAsc() {

		var user0 = new User();
		user0.setLastname("lastname-0");

		var user1 = new User();
		user1.setLastname("lastname-1");

		var user2 = new User();
		user2.setLastname("lastname-2");

		// we deliberately save the items in reverse
		repository.saveAll(Arrays.asList(user2, user1, user0));

		var result = repository.findFirst2ByOrderByLastnameAsc();

		assertThat(result).containsExactly(user0, user1);
	}
```
**关键断言**:
- assertThat(result).containsExactly(user0, user1);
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

#### 测试方法 `findTop2ByWithSort`
**核心目的**:
- 排序
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findTop2ByWithSort() {

		var user0 = new User();
		user0.setLastname("lastname-0");

		var user1 = new User();
		user1.setLastname("lastname-1");

		var user2 = new User();
		user2.setLastname("lastname-2");

		// we deliberately save the items in reverse
		repository.saveAll(Arrays.asList(user2, user1, user0));

		var resultAsc = repository.findTop2By(Sort.by(ASC, "lastname"));

		assertThat(resultAsc).containsExactly(user0, user1);

		var resultDesc = repository.findTop2By(Sort.by(DESC, "lastname"));

		assertThat(resultDesc).containsExactly(user2, user1);
	}
```
**关键断言**:
- assertThat(resultAsc).containsExactly(user0, user1);
- assertThat(resultDesc).containsExactly(user2, user1);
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

#### 测试方法 `findByFirstnameOrLastnameUsingSpEL`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByFirstnameOrLastnameUsingSpEL() {

		var first = new User();
		first.setLastname("lastname");

		var second = new User();
		second.setFirstname("firstname");

		var third = new User();

		repository.saveAll(Arrays.asList(first, second, third));

		var reference = new User();
		reference.setFirstname("firstname");
		reference.setLastname("lastname");

		var users = repository.findByFirstnameOrLastname(reference);

		assertThat(users).containsExactly(first, second);
	}
```
**关键断言**:
- assertThat(users).containsExactly(first, second);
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

		var user1 = repository.save(new User("Customer1", "Foo"));
		var user2 = repository.save(new User("Customer2", "Bar"));

		try (var stream = repository.streamAllCustomers()) {
			assertThat(stream.collect(Collectors.toList())).contains(user1, user2);
		}
	}
```
**关键断言**:
- assertThat(stream.collect(Collectors.toList())).contains(user1, user2);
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

#### 测试方法 `useJava8StreamsWithDerivedQuery`
**官方注释**:
```
/**
* Streaming data from the store by using a repository method that returns a {@link Stream} with a derived query.
* Note, that since the resulting {@link Stream} contains state it needs to be closed explicitly after use!
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void useJava8StreamsWithDerivedQuery() {

		var user1 = repository.save(new User("Customer1", "Foo"));
		var user2 = repository.save(new User("Customer2", "Bar"));

		try (var stream = repository.findAllByLastnameIsNotNull()) {
			assertThat(stream.collect(Collectors.toList())).contains(user1, user2);
		}
	}
```
**关键断言**:
- assertThat(stream.collect(Collectors.toList())).contains(user1, user2);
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

#### 测试方法 `rejectsStreamExecutionIfNoSurroundingTransactionActive`
**官方注释**:
```
/**
* Query methods using streaming need to be used inside a surrounding transaction to keep the connection open while
* the stream is consumed. We simulate that not being the case by actively disabling the transaction here.
*/
```
**核心目的**:
- 事务控制
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void rejectsStreamExecutionIfNoSurroundingTransactionActive() {
		Assertions.assertThrows(InvalidDataAccessApiUsageException.class, () -> {
			repository.findAllByLastnameIsNotNull();
		});
	}
```
**关键断言**:
- Assertions.assertThrows(InvalidDataAccessApiUsageException.class, () -> {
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

#### 测试方法 `supportsCompletableFuturesAsReturnTypeWrapper`
**官方注释**:
```
/**
* Here we demonstrate the usage of {@link CompletableFuture} as a result wrapper for asynchronous repository query
* methods. Note, that we need to disable the surrounding transaction to be able to asynchronously read the written
* data from another thread within the same test method.
*/
```
**核心目的**:
- 异步处理
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void supportsCompletableFuturesAsReturnTypeWrapper() throws Exception {

		repository.save(new User("Customer1", "Foo"));
		repository.save(new User("Customer2", "Bar"));

		var future = repository.readAllBy().thenAccept(users -> {

			assertThat(users).hasSize(2);
			users.forEach(customer -> log.info(customer.toString()));
			log.info("Completed!");
		});

		while (!future.isDone()) {
			log.info("Waiting for the CompletableFuture to finish...");
			TimeUnit.MILLISECONDS.sleep(500);
		}

		future.get();

		log.info("Done!");

		repository.deleteAll();
	}
```
**关键断言**:
- assertThat(users).hasSize(2);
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

## VirtualThreadsTests 教程
- **包路径**: `example.springdata.jpa.simple`
- **文件**: `VirtualThreadsTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot, Spring Transactions
### 类注释
```
/**
* Integration test showing the basic usage of {@link SimpleUserRepository} with Virtual Threads.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `supportsVirtualThreads` | 针对 `supportsVirtualThreads` 的业务验证 |
| 2 | `asyncUsesVirtualThreads` | 针对 `asyncUsesVirtualThreads` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `supportsVirtualThreads`
**官方注释**:
```
/**
* This repository invocation runs on a dedicated virtual thread.
*/
```
**核心目的**:
- 异步处理
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void supportsVirtualThreads() throws Exception {

		BlockingQueue<String> thread = new LinkedBlockingQueue<>();
		repository.save(new User("Customer1", "Foo"));
		repository.save(new User("Customer2", "Bar"));

		try (SimpleAsyncTaskExecutor executor = new SimpleAsyncTaskExecutor()) {
			executor.setVirtualThreads(true);

			var future = executor.submit(() -> {
				thread.add(Thread.currentThread().toString());
				return repository.findAll();
			});

			List<User> users = future.get();
			String threadName = thread.poll(1, TimeUnit.SECONDS);

			assertThat(threadName).contains("VirtualThread");
			assertThat(users).hasSize(2);
		}

		repository.deleteAll();
	}
```
**关键断言**:
- assertThat(threadName).contains("VirtualThread");
- assertThat(users).hasSize(2);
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

#### 测试方法 `asyncUsesVirtualThreads`
**官方注释**:
```
/**
* Here we demonstrate the usage of {@link CompletableFuture} as a result wrapper for asynchronous repository query
* methods running on Virtual Threads. Note, that we need to disable the surrounding transaction to be able to
* asynchronously read the written data from another thread within the same test method.
*/
```
**核心目的**:
- 异步处理
- 数据保存
- 数据删除
- 断言校验
**完整代码**:
```java
	void asyncUsesVirtualThreads() throws Exception {

		BlockingQueue<String> thread = new LinkedBlockingQueue<>();
		repository.save(new User("Customer1", "Foo"));
		repository.save(new User("Customer2", "Bar"));

		var future = repository.readAllBy().thenAccept(users -> {

			assertThat(users).hasSize(2);
			thread.add(Thread.currentThread().toString());
		});

		future.join();
		String threadName = thread.poll(1, TimeUnit.SECONDS);

		assertThat(threadName).contains("VirtualThread");

		repository.deleteAll();
	}
```
**关键断言**:
- assertThat(users).hasSize(2);
- assertThat(threadName).contains("VirtualThread");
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