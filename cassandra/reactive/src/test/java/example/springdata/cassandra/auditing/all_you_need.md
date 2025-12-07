# `cassandra/reactive/src/test/java/example/springdata/cassandra/auditing` 测试教程总览

## 目录内测试类一览

1. `AuditingIntegrationTests` - 文件 `AuditingIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## AuditingIntegrationTests 教程
- **包路径**: `example.springdata.cassandra.auditing`
- **文件**: `AuditingIntegrationTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Project Reactor (Reactive)
### 类注释
```
/**
* Integration tests showing Reactive Auditing with Cassandra in action.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldUpdateAuditor` | 针对 `shouldUpdateAuditor` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
### 测试方法详解
#### 测试方法 `shouldUpdateAuditor`
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	public void shouldUpdateAuditor() throws InterruptedException {

		var order = new Order("4711");
		order.setNew(true);

		orderRepository.save(order).as(StepVerifier::create).assertNext(actual -> {

			assertThat(actual.getCreatedBy()).isEqualTo("the-current-user");
			assertThat(actual.getCreatedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));
			assertThat(actual.getLastModifiedBy()).isEqualTo("the-current-user");
			assertThat(actual.getLastModifiedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));

		}).verifyComplete();

		Thread.sleep(10);

		order = orderRepository.findById("4711").block();

		orderRepository.save(order).as(StepVerifier::create).assertNext(actual -> {

			assertThat(actual.getCreatedBy()).isEqualTo("the-current-user");
			assertThat(actual.getCreatedDate()).isBefore(actual.getLastModifiedDate());
			assertThat(actual.getLastModifiedBy()).isEqualTo("the-current-user");
			assertThat(actual.getLastModifiedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));

		}).verifyComplete();
	}
```
**关键断言**:
- orderRepository.save(order).as(StepVerifier::create).assertNext(actual -> {
- assertThat(actual.getCreatedBy()).isEqualTo("the-current-user");
- assertThat(actual.getCreatedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));
- assertThat(actual.getLastModifiedBy()).isEqualTo("the-current-user");
- assertThat(actual.getLastModifiedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));
- orderRepository.save(order).as(StepVerifier::create).assertNext(actual -> {
- assertThat(actual.getCreatedBy()).isEqualTo("the-current-user");
- assertThat(actual.getCreatedDate()).isBefore(actual.getLastModifiedDate());
- assertThat(actual.getLastModifiedBy()).isEqualTo("the-current-user");
- assertThat(actual.getLastModifiedDate()).isBetween(Instant.now().minusSeconds(60), Instant.now().plusSeconds(60));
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
*共收录 1 个测试类，建议逐个练习以掌握对应技术点*