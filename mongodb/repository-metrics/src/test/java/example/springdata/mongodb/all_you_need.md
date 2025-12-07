# `mongodb/repository-metrics/src/test/java/example/springdata/mongodb` 测试教程总览

## 目录内测试类一览

1. `DemoApplicationTests` - 文件 `DemoApplicationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## DemoApplicationTests 教程
- **包路径**: `example.springdata.mongodb`
- **文件**: `DemoApplicationTests.java`
- **技术栈**: JUnit 5, MongoDB, Project Reactor (Reactive), Spring Boot, Testcontainers
### 类注释
```
/**
* Integration tests showing {@link org.springframework.data.repository.core.support.RepositoryMethodInvocationListener}
* using query method in action.
*
* @author Christoph Strobl
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `repositoryMetrics` | 针对 `repositoryMetrics` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Project Reactor**: 验证 Reactive Streams，强调背压与异步特性
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `repositoryMetrics`
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void repositoryMetrics() throws InterruptedException {

		repo.deleteAll().as(StepVerifier::create).verifyComplete();

		var fiona = new Person("p-1", "fiona");

		var frank = new Person("p-2", "frank");

		System.out.println("- Execute - Save Fiona -");
		repo.save(fiona).then().as(StepVerifier::create).verifyComplete();

		System.out.println("- Prepare - Find All -"); // Nothing captured - Invocation will happen in line 53 when subscribing
		var all = repo.findAll();

		System.out.println("- Execute - Save Frank -");
		repo.save(frank).as(StepVerifier::create).expectNextCount(1).verifyComplete();

		System.out.println("- Invoke Prepared - Find All -");
		all.as(StepVerifier::create).expectNextCount(2).verifyComplete(); // subscription triggers invocation/metrics collection.

		System.out.println("- Pause - Main Thread");
		Thread.sleep(1000);

		System.out.println("- Invoke Prepared - Find All -");
		all.as(StepVerifier::create).expectNextCount(2).verifyComplete();

		System.out.println("- Delay - After Invocation -");
		all.delayElements(Duration.ofMillis(1000)).as(StepVerifier::create).expectNextCount(2).verifyComplete();

		System.out.println("- Execute - Find By Name -");
		repo.findByName("fiona").as(StepVerifier::create).expectNextCount(1).verifyComplete();

		System.out.println("- Take - One of Many -");
		repo.findAll().take(1).as(StepVerifier::create).expectNextCount(1).verifyComplete();

		System.out.println("- Execute - Invalid Query -");
		repo.findError().as(StepVerifier::create).verifyError();
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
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