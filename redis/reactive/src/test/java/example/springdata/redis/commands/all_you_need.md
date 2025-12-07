# `redis/reactive/src/test/java/example/springdata/redis/commands` 测试教程总览

## 目录内测试类一览

1. `KeyCommandsTests` - 文件 `KeyCommandsTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## KeyCommandsTests 教程
- **包路径**: `example.springdata.redis.commands`
- **文件**: `KeyCommandsTests.java`
- **技术栈**: JUnit 5, Project Reactor (Reactive), Redis, Spring Boot
### 类注释
```
/**
* Show usage of reactive operations on Redis keys using low level API provided by
* {@link ReactiveRedisConnectionFactory}.
*
* @author Mark Paluch
* @author Arooba Shahoor
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `iterateOverKeysMatchingPrefixUsingKeysCommand` | 针对 `iterateOverKeysMatchingPrefixUsingKeysCommand` 的业务验证 |
| 2 | `storeToListAndPop` | 针对 `storeToListAndPop` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `iterateOverKeysMatchingPrefixUsingKeysCommand`
**官方注释**:
```
/**
* Uses {@code KEYS} command for loading all matching keys. <br />
* Note that {@code KEYS} is a blocking command that potentially might affect other operations execution time. <br />
* All keys will be loaded within <strong>one single</strong> operation.
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void iterateOverKeysMatchingPrefixUsingKeysCommand() {

		generateRandomKeys(50);

		var keyCount = connection.keyCommands() //
				.keys(ByteBuffer.wrap(serializer.serialize(KEY_PATTERN))) //
				.flatMapMany(Flux::fromIterable) //
				.doOnNext(byteBuffer -> System.out.println(toString(byteBuffer))) //
				.count() //
				.doOnSuccess(count -> System.out.printf("Total No. found: %s%n", count));

		keyCount.as(StepVerifier::create).expectNext(50L).verifyComplete();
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

#### 测试方法 `storeToListAndPop`
**官方注释**:
```
/**
* Uses {@code RPUSH} to store an item inside a list and {@code BRPOP} <br />
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void storeToListAndPop() {

		var popResult = connection.listCommands().brPop(Collections.singletonList(ByteBuffer.wrap("list".getBytes())),
				Duration.ofSeconds(5));

		var llen = connection.listCommands().lLen(ByteBuffer.wrap("list".getBytes()));

		var popAndLlen = connection.listCommands() //
				.rPush(ByteBuffer.wrap("list".getBytes()), Collections.singletonList(ByteBuffer.wrap("item".getBytes())))
				.flatMap(l -> popResult) //
				.doOnNext(result -> System.out.println(toString(result.getValue()))) //
				.flatMap(result -> llen) //
				.doOnNext(count -> System.out.printf("Total items in list left: %s%n", count));//

		popAndLlen.as(StepVerifier::create).expectNext(0L).verifyComplete();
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