# `redis/example/src/test/java/example/springdata/redis/commands` 测试教程总览

## 目录内测试类一览

1. `GeoOperationsTests` - 文件 `GeoOperationsTests.java`
2. `KeyOperationsTests` - 文件 `KeyOperationsTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## GeoOperationsTests 教程
- **包路径**: `example.springdata.redis.commands`
- **文件**: `GeoOperationsTests.java`
- **技术栈**: AssertJ, JUnit 5, Redis, Spring Boot
### 类注释
```
/**
* Show usage of redis geo-index operations using Template API provided by {@link GeoOperations}.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `geoRadiusByMember` | 针对 `geoRadiusByMember` 的业务验证 |
| 2 | `geoRadius` | 针对 `geoRadius` 的业务验证 |
| 3 | `geoDistance` | 针对 `geoDistance` 的业务验证 |
| 4 | `geoHash` | 针对 `geoHash` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Redis**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `geoRadiusByMember`
**官方注释**:
```
/**
* Look up points using a geo-index member as reference.
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void geoRadiusByMember() {

		var byDistance = geoOperations.radius("Sicily", "Palermo",
				new Distance(100, DistanceUnit.KILOMETERS));

		assertThat(byDistance).hasSize(2).extracting("content.name").contains("Arigento", "Palermo");

		var greaterDistance = geoOperations.radius("Sicily", "Palermo",
				new Distance(200, DistanceUnit.KILOMETERS));

		assertThat(greaterDistance).hasSize(3).extracting("content.name").contains("Arigento", "Catania", "Palermo");
	}
```
**关键断言**:
- assertThat(byDistance).hasSize(2).extracting("content.name").contains("Arigento", "Palermo");
- assertThat(greaterDistance).hasSize(3).extracting("content.name").contains("Arigento", "Catania", "Palermo");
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

#### 测试方法 `geoRadius`
**官方注释**:
```
/**
* Lookup points within a circle around coordinates.
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void geoRadius() {

		var circle = new Circle(new Point(13.583333, 37.316667), //
				new Distance(100, DistanceUnit.KILOMETERS));
		var result = geoOperations.radius("Sicily", circle);

		assertThat(result).hasSize(2).extracting("content.name").contains("Arigento", "Palermo");
	}
```
**关键断言**:
- assertThat(result).hasSize(2).extracting("content.name").contains("Arigento", "Palermo");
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

#### 测试方法 `geoDistance`
**官方注释**:
```
/**
* Calculate the distance between two geo-index members.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void geoDistance() {

		var distance = geoOperations.distance("Sicily", "Catania", "Palermo", DistanceUnit.KILOMETERS);

		assertThat(distance.getValue()).isBetween(130d, 140d);
	}
```
**关键断言**:
- assertThat(distance.getValue()).isBetween(130d, 140d);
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

#### 测试方法 `geoHash`
**官方注释**:
```
/**
* Return the geo-hash.
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void geoHash() {

		var geohashes = geoOperations.hash("Sicily", "Catania", "Palermo");

		assertThat(geohashes).hasSize(2).contains("sqdtr74hyu0", "sq9sm1716e0");
	}
```
**关键断言**:
- assertThat(geohashes).hasSize(2).contains("sqdtr74hyu0", "sq9sm1716e0");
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

## KeyOperationsTests 教程
- **包路径**: `example.springdata.redis.commands`
- **文件**: `KeyOperationsTests.java`
- **技术栈**: JUnit 5, Redis
### 类注释
```
/**
* Show usage of operations on redis keys using low level API provided by {@link RedisConnection}.
*
* @author Christoph Strobl
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `iterateOverKeysMatchingPrefixUsingKeysCommand` | 针对 `iterateOverKeysMatchingPrefixUsingKeysCommand` 的业务验证 |
| 2 | `iterateOverKeysMatchingPrefixUsingScanCommand` | 针对 `iterateOverKeysMatchingPrefixUsingScanCommand` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Redis**: 针对该技术的核心用法与断言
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
- 验证方法功能是否符合预期
**完整代码**:
```java
	void iterateOverKeysMatchingPrefixUsingKeysCommand() {

		generateRandomKeys(1000);

		var keys = this.connection.keys(serializer.serialize(KEY_PATTERN));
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

#### 测试方法 `iterateOverKeysMatchingPrefixUsingScanCommand`
**官方注释**:
```
/**
* Uses {@code SCAN} command for loading all matching keys. <br />
* {@code SCAN} uses a cursor on server side returning only a subset of the available data with the possibility to
* ripple load further elements using the cursors position. <br />
* All keys will be loaded using <strong>multiple</strong> operations.
*/
```
**核心目的**:
- 验证方法功能是否符合预期
**完整代码**:
```java
	void iterateOverKeysMatchingPrefixUsingScanCommand() {

		generateRandomKeys(1000);

		this.connection.scan(ScanOptions.scanOptions().match(KEY_PATTERN).build());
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