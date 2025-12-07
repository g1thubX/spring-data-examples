# `redis/cluster/src/test/java/example/springdata/redis/cluster` 测试教程总览

## 目录内测试类一览

1. `BasicUsageTests` - 文件 `BasicUsageTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## BasicUsageTests 教程
- **包路径**: `example.springdata.redis.cluster`
- **文件**: `BasicUsageTests.java`
- **技术栈**: AssertJ, JUnit 5, Redis, Spring Boot
### 类注释
```
/**
* {@link BasicUsageTests} shows general usage of {@link RedisTemplate} and {@link RedisOperations} in a clustered
* environment.
*
* @author Christoph Strobl
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `singleSlotOperation` | 针对 `singleSlotOperation` 的业务验证 |
| 2 | `multiSlotOperation` | 针对 `multiSlotOperation` 的业务验证 |
| 3 | `fixedSlotOperation` | 针对 `fixedSlotOperation` 的业务验证 |
| 4 | `multiNodeOperation` | 针对 `multiNodeOperation` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `singleSlotOperation`
**官方注释**:
```
/**
* Operation executed on a single node and slot. <br />
* -&gt; {@code SLOT 5798} served by {@code 127.0.0.1:30002}
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void singleSlotOperation() {

		template.opsForValue().set("name", "rand al'thor"); // slot 5798
		assertThat(template.opsForValue().get("name")).isEqualTo("rand al'thor");
	}
```
**关键断言**:
- assertThat(template.opsForValue().get("name")).isEqualTo("rand al'thor");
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

#### 测试方法 `multiSlotOperation`
**官方注释**:
```
/**
* Operation executed on multiple nodes and slots. <br />
* -&gt; {@code SLOT 5798} served by {@code 127.0.0.1:30002} <br />
* -&gt; {@code SLOT 14594} served by {@code 127.0.0.1:30003}
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void multiSlotOperation() {

		template.opsForValue().set("name", "matrim cauthon"); // slot 5798
		template.opsForValue().set("nickname", "prince of the ravens"); // slot 14594

		assertThat(template.opsForValue().multiGet(Arrays.asList("name", "nickname"))).contains("matrim cauthon",
				"prince of the ravens");
	}
```
**关键断言**:
- assertThat(template.opsForValue().multiGet(Arrays.asList("name", "nickname"))).contains("matrim cauthon",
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

#### 测试方法 `fixedSlotOperation`
**官方注释**:
```
/**
* Operation executed on a single node and slot because of pinned slot key <br />
* -&gt; {@code SLOT 5798} served by {@code 127.0.0.1:30002}
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void fixedSlotOperation() {

		template.opsForValue().set("{user}.name", "perrin aybara"); // slot 5474
		template.opsForValue().set("{user}.nickname", "wolfbrother"); // slot 5474

		assertThat(template.opsForValue().multiGet(Arrays.asList("{user}.name", "{user}.nickname")))
				.contains("perrin aybara", "wolfbrother");
	}
```
**关键断言**:
- assertThat(template.opsForValue().multiGet(Arrays.asList("{user}.name", "{user}.nickname")))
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

#### 测试方法 `multiNodeOperation`
**官方注释**:
```
/**
* Operation executed across the cluster to retrieve cumulated result. <br />
* -&gt; {@code KEY age} served by {@code 127.0.0.1:30001} <br />
* -&gt; {@code KEY name} served by {@code 127.0.0.1:30002} <br />
* -&gt; {@code KEY nickname} served by {@code 127.0.0.1:30003}
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void multiNodeOperation() {

		template.opsForValue().set("name", "rand al'thor"); // slot 5798
		template.opsForValue().set("nickname", "dragon reborn"); // slot 14594
		template.opsForValue().set("age", "23"); // slot 741;

		assertThat(template.keys("*")).contains("name", "nickname", "age");
	}
```
**关键断言**:
- assertThat(template.keys("*")).contains("name", "nickname", "age");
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