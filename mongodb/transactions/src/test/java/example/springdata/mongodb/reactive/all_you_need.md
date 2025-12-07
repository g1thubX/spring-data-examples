# `mongodb/transactions/src/test/java/example/springdata/mongodb/reactive` 测试教程总览

## 目录内测试类一览

1. `ReactiveManagedTransitionServiceTests` - 文件 `ReactiveManagedTransitionServiceTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ReactiveManagedTransitionServiceTests 教程
- **包路径**: `example.springdata.mongodb.reactive`
- **文件**: `ReactiveManagedTransitionServiceTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Project Reactor (Reactive), Testcontainers
### 类注释
```
/**
* Test showing MongoDB Transaction usage through a reactive API.
*
* @author Christoph Strobl
* @currentRead The Core - Peter V. Brett
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `reactiveTxCommitRollback` | 针对 `reactiveTxCommitRollback` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `reactiveTxCommitRollback`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void reactiveTxCommitRollback() {

		for (var i = 0; i < 10; i++) {
			managedTransitionService.newProcess() //
					.map(Process::id) //
					.flatMap(managedTransitionService::run) //
					.onErrorReturn(-1).as(StepVerifier::create) //
					.consumeNextWith(val -> {}) //
					.verifyComplete();
		}

		Flux.from(client.getDatabase(DB_NAME).getCollection("processes").find(new Document())) //
				.buffer(10) //
				.as(StepVerifier::create) //
				.consumeNextWith(list -> {

					for (var document : list) {

						System.out.println("document: " + document);

						if (document.getInteger("_id") % 3 == 0) {
							assertThat(document.getString("state")).isEqualTo(State.CREATED.toString());
						} else {
							assertThat(document.getString("state")).isEqualTo(State.DONE.toString());
						}
					}

				}) //
				.verifyComplete();
	}
```
**关键断言**:
- assertThat(document.getString("state")).isEqualTo(State.CREATED.toString());
- assertThat(document.getString("state")).isEqualTo(State.DONE.toString());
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