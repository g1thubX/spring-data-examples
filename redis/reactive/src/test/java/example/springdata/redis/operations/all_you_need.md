# `redis/reactive/src/test/java/example/springdata/redis/operations` 测试教程总览

## 目录内测试类一览

1. `JacksonJsonTests` - 文件 `JacksonJsonTests.java`
2. `ListOperationsTests` - 文件 `ListOperationsTests.java`
3. `ValueOperationsTests` - 文件 `ValueOperationsTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## JacksonJsonTests 教程
- **包路径**: `example.springdata.redis.operations`
- **文件**: `JacksonJsonTests.java`
- **技术栈**: JUnit 5, Project Reactor (Reactive), Redis, Spring Boot
### 类注释
```
/**
* Show usage of reactive Template API on Redis lists using {@link ReactiveRedisOperations} with Jackson serialization.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldWriteAndReadPerson` | 针对 `shouldWriteAndReadPerson` 的业务验证 |
| 2 | `shouldWriteAndReadPersonObject` | 针对 `shouldWriteAndReadPersonObject` 的业务验证 |
| 3 | `shouldWriteAndReadEmailObject` | 针对 `shouldWriteAndReadEmailObject` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `shouldWriteAndReadPerson`
**官方注释**:
```
/**
* {@link ReactiveRedisOperations} using {@link String} keys and {@link Person} values serialized via
* {@link org.springframework.data.redis.serializer.JacksonJsonRedisSerializer} to JSON without additional type hints.
*
* @see RedisTestConfiguration#reactiveJsonPersonRedisTemplate(ReactiveRedisConnectionFactory)
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldWriteAndReadPerson() {

		typedOperations.opsForValue().set("homer", new Person("Homer", "Simpson")).as(StepVerifier::create) //
				.expectNext(true) //
				.verifyComplete();

		var get = typedOperations.execute(conn -> conn.stringCommands().get(ByteBuffer.wrap("homer".getBytes()))) //
				.map(ByteUtils::getBytes) //
				.map(String::new);

		get.as(StepVerifier::create) //
				.expectNext("{\"firstname\":\"Homer\",\"lastname\":\"Simpson\"}") //
				.verifyComplete();

		typedOperations.opsForValue().get("homer").as(StepVerifier::create) //
				.expectNext(new Person("Homer", "Simpson")) //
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

#### 测试方法 `shouldWriteAndReadPersonObject`
**官方注释**:
```
/**
* {@link ReactiveRedisOperations} using {@link String} keys and {@link Object} values serialized via
* {@link org.springframework.data.redis.serializer.JacksonJsonRedisSerializer} to JSON with additional type hints.
* This example uses the non-final type {@link Person} using its FQCN as type identifier.
*
* @see RedisTestConfiguration#reactiveJsonObjectRedisTemplate(ReactiveRedisConnectionFactory)
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldWriteAndReadPersonObject() {

		genericOperations.opsForValue().set("homer", new Person("Homer", "Simpson")) //
				.as(StepVerifier::create) //
				.expectNext(true) //
				.verifyComplete();

		var get = genericOperations.execute(conn -> conn.stringCommands().get(ByteBuffer.wrap("homer".getBytes()))) //
				.map(ByteUtils::getBytes) //
				.map(String::new);

		get.as(StepVerifier::create) //
				.expectNext("{\"_type\":\"example.springdata.redis.Person\",\"firstname\":\"Homer\",\"lastname\":\"Simpson\"}") //
				.verifyComplete();

		genericOperations.opsForValue().get("homer").as(StepVerifier::create) //
				.expectNext(new Person("Homer", "Simpson")) //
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

#### 测试方法 `shouldWriteAndReadEmailObject`
**官方注释**:
```
/**
* {@link ReactiveRedisOperations} using {@link String} keys and {@link Object} values serialized via
* {@link org.springframework.data.redis.serializer.JacksonJsonRedisSerializer} to JSON with additional type hints.
* This example uses the final type {@link example.springdata.redis.EmailAddress} using configuration from
* {@link com.fasterxml.jackson.annotation.JsonTypeInfo} as type identifier.
*
* @see RedisTestConfiguration#reactiveJsonObjectRedisTemplate(ReactiveRedisConnectionFactory)
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldWriteAndReadEmailObject() {

		genericOperations.opsForValue().set("mail", new EmailAddress("homer@the-simpsons.com")) //
				.as(StepVerifier::create) //
				.expectNext(true) //
				.verifyComplete();

		var get = genericOperations.execute(conn -> conn.stringCommands().get(ByteBuffer.wrap("mail".getBytes()))) //
				.map(ByteUtils::getBytes) //
				.map(String::new);

		get.as(StepVerifier::create) //
				.expectNext("{\"_type\":\"example.springdata.redis.EmailAddress\",\"address\":\"homer@the-simpsons.com\"}") //
				.verifyComplete();

		genericOperations.opsForValue().get("mail") //
				.as(StepVerifier::create) //
				.expectNext(new EmailAddress("homer@the-simpsons.com")) //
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

## ListOperationsTests 教程
- **包路径**: `example.springdata.redis.operations`
- **文件**: `ListOperationsTests.java`
- **技术栈**: JUnit 5, Project Reactor (Reactive), Redis, Spring Boot
### 类注释
```
/**
* Show usage of reactive Template API on Redis lists using {@link ReactiveRedisOperations}.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldPollAndPopulateQueue` | 针对 `shouldPollAndPopulateQueue` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `shouldPollAndPopulateQueue`
**官方注释**:
```
/**
* A simple queue using Redis blocking list commands {@code BLPOP} and {@code LPUSH} to produce the queue message.
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void shouldPollAndPopulateQueue() {

		var queue = "foo";

		var listOperations = operations.opsForList();

		var blpop = listOperations //
				.leftPop(queue, Duration.ofSeconds(30)) //
				.log("example.springdata.redis", Level.INFO);

		log.info("Blocking pop...waiting for message");
		blpop.as(StepVerifier::create) //
				.then(() -> {

					Mono.delay(Duration.ofSeconds(10)).doOnSuccess(it -> {

						log.info("Subscriber produces message");

					}).then(listOperations.leftPush(queue, "Hello, World!")).subscribe();

				}).expectNext("Hello, World!").verifyComplete();

		log.info("Blocking pop...done!");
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


---

## ValueOperationsTests 教程
- **包路径**: `example.springdata.redis.operations`
- **文件**: `ValueOperationsTests.java`
- **技术栈**: AssertJ, JUnit 5, Project Reactor (Reactive), Redis, Spring Boot
### 类注释
```
/**
* Show usage of reactive Template API on Redis strings using {@link ReactiveRedisOperations}.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldCacheValue` | 针对 `shouldCacheValue` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `shouldCacheValue`
**官方注释**:
```
/**
* Implement a simple caching sequence using {@code GET} and {@code SETEX} commands.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldCacheValue() {

		var cacheKey = "foo";

		var valueOperations = operations.opsForValue();

		var cachedMono = valueOperations.get(cacheKey) //
				.switchIfEmpty(cacheValue().flatMap(it -> {

					return valueOperations.set(cacheKey, it, Duration.ofSeconds(60)).then(Mono.just(it));
				}));

		log.info("Initial access (takes a while...)");

		cachedMono.as(StepVerifier::create).expectSubscription() //
				.expectNoEvent(Duration.ofSeconds(9)) //
				.expectNext("Hello, World!") //
				.verifyComplete();

		log.info("Subsequent access (use cached value)");

		var duration = cachedMono.as(StepVerifier::create) //
				.expectNext("Hello, World!") //
				.verifyComplete();

		log.info("Done");

		assertThat(duration).isLessThan(Duration.ofSeconds(2));
	}
```
**关键断言**:
- assertThat(duration).isLessThan(Duration.ofSeconds(2));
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
*共收录 3 个测试类，建议逐个练习以掌握对应技术点*