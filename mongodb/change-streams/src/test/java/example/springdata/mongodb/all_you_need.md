# `mongodb/change-streams/src/test/java/example/springdata/mongodb` 测试教程总览

## 目录内测试类一览

1. `ChangeStreamsTests` - 文件 `ChangeStreamsTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ChangeStreamsTests 教程
- **包路径**: `example.springdata.mongodb`
- **文件**: `ChangeStreamsTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Project Reactor (Reactive), Testcontainers
### 类注释
```
/**
* A simple Test demonstrating required {@link Configuration} for consumption of MongoDB
* <a href="https://docs.mongodb.com/manual/changeStreams/">Change Streams</a> using the sync and Reactive Streams Java
* driver.
*
* @author Christoph Strobl
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `imperativeChangeEvents` | 针对 `imperativeChangeEvents` 的业务验证 |
| 2 | `reactiveChangeEvents` | 针对 `reactiveChangeEvents` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `imperativeChangeEvents`
**官方注释**:
```
/**
* Use the {@link MessageListenerContainer} registered within the
* {@link org.springframework.context.ApplicationContext} to subscribe to MongoDB Change Streams. Events published via
* {@link com.mongodb.client.ChangeStreamIterable} are passed to the
* {@link org.springframework.data.mongodb.core.messaging.MessageListener#onMessage(Message) MessageListener}.
*/
```
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	public void imperativeChangeEvents() throws InterruptedException {

		var messageListener = new CollectingMessageListener<ChangeStreamDocument<Document>, Person>();

		var request = ChangeStreamRequest.builder(messageListener) //
				.collection("person") //
				.filter(newAggregation(match(where("operationType").is("insert")))) // we are only interested in inserts
				.build();

		var subscription = container.register(request, Person.class);
		subscription.await(Duration.ofMillis(200)); // wait till the subscription becomes active

		template.save(gabriel);
		template.save(ash);

		messageListener.awaitNextMessages(2);

		assertThat(messageListener.messageCount()).isEqualTo(2); // first two insert events, so far so good

		template.update(Person.class) //
				.matching(query(where("id").is(ash.id()))) //
				.apply(update("age", 40)) //
				.first();

		Thread.sleep(200);

		assertThat(messageListener.messageCount()).isEqualTo(2); // updates are skipped

		template.save(michael);

		messageListener.awaitNextMessages(1);

		assertThat(messageListener.messageCount()).isEqualTo(3); // there we go, all events received.
	}
```
**关键断言**:
- assertThat(messageListener.messageCount()).isEqualTo(2); // first two insert events, so far so good
- assertThat(messageListener.messageCount()).isEqualTo(2); // updates are skipped
- assertThat(messageListener.messageCount()).isEqualTo(3); // there we go, all events received.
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

#### 测试方法 `reactiveChangeEvents`
**官方注释**:
```
/**
* Use a {@link reactor.core.publisher.Flux} to subscribe to MongoDB Change Streams.
*/
```
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	public void reactiveChangeEvents() {

		var changeStream = reactiveTemplate.changeStream("person",
				ChangeStreamOptions.builder().filter(newAggregation(match(where("operationType").is("insert")))).build(),
				Person.class);

		changeStream.as(StepVerifier::create) //
				.expectSubscription() //
				.expectNoEvent(Duration.ofMillis(200)) // wait till change streams becomes active

				// Save documents and await their change events
				.then(() -> {
					reactiveTemplate.save(gabriel).as(StepVerifier::create).expectNextCount(1).verifyComplete();
					reactiveTemplate.save(ash).as(StepVerifier::create).expectNextCount(1).verifyComplete();
				}).expectNextCount(2) //

				// Update a document
				.then(() -> {

					reactiveTemplate.update(Person.class) //
							.matching(query(where("id").is(ash.id()))) //
							.apply(update("age", 40)) //
							.first() //
							.as(StepVerifier::create) //
							.expectNextCount(1) //
							.verifyComplete();
				}).expectNoEvent(Duration.ofMillis(200)) // updates are skipped

				// Save another document and await its change event
				.then(() -> {
					reactiveTemplate.save(michael).as(StepVerifier::create).expectNextCount(1).verifyComplete();
				}).expectNextCount(1) // there we go, all events received.

				.thenCancel() // change streams are infinite streams, at some point we need to unsubscribe
				.verify();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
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