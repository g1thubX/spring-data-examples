# `redis/repositories/src/test/java/example/springdata/redis/repositories` 测试教程总览

## 目录内测试类一览

1. `PersonRepositoryTests` - 文件 `PersonRepositoryTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## PersonRepositoryTests 教程
- **包路径**: `example.springdata.redis.repositories`
- **文件**: `PersonRepositoryTests.java`
- **技术栈**: AssertJ, JUnit 5, Redis, Testcontainers
### 类注释
```
/**
* @author Christoph Strobl
* @author Oliver Gierke
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `saveSingleEntity` | 针对 `saveSingleEntity` 的业务验证 |
| 2 | `findBySingleProperty` | 针对 `findBySingleProperty` 的业务验证 |
| 3 | `findByMultipleProperties` | 针对 `findByMultipleProperties` 的业务验证 |
| 4 | `findByMultiplePropertiesUsingOr` | 针对 `findByMultiplePropertiesUsingOr` 的业务验证 |
| 5 | `findByQueryByExample` | 针对 `findByQueryByExample` 的业务验证 |
| 6 | `findByReturningPage` | 针对 `findByReturningPage` 的业务验证 |
| 7 | `findByEmbeddedProperty` | 针对 `findByEmbeddedProperty` 的业务验证 |
| 8 | `findByGeoLocationProperty` | 针对 `findByGeoLocationProperty` 的业务验证 |
| 9 | `useReferencesToStoreDataToOtherObjects` | 针对 `useReferencesToStoreDataToOtherObjects` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Redis**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `saveSingleEntity`
**官方注释**:
```
/**
* Save a single entity and verify that a key for the given keyspace/prefix exists. <br />
* Print out the hash structure within Redis.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void saveSingleEntity() {

		repository.save(eddard);

		assertThat(operations
				.execute((RedisConnection connection) -> connection.exists(("persons:" + eddard.getId()).getBytes(CHARSET))))
						.isTrue();
	}
```
**关键断言**:
- assertThat(operations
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

#### 测试方法 `findBySingleProperty`
**官方注释**:
```
/**
* Find entity by a single {@link Indexed} property value.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findBySingleProperty() {

		flushTestUsers();

		var starks = repository.findByLastname(eddard.getLastname());

		assertThat(starks).contains(eddard, robb, sansa, arya, bran, rickon).doesNotContain(jon);
	}
```
**关键断言**:
- assertThat(starks).contains(eddard, robb, sansa, arya, bran, rickon).doesNotContain(jon);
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

#### 测试方法 `findByMultipleProperties`
**官方注释**:
```
/**
* Find entities by multiple {@link Indexed} properties using {@literal AND}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByMultipleProperties() {

		flushTestUsers();

		var aryaStark = repository.findByFirstnameAndLastname(arya.getFirstname(), arya.getLastname());

		assertThat(aryaStark).containsOnly(arya);
	}
```
**关键断言**:
- assertThat(aryaStark).containsOnly(arya);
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

#### 测试方法 `findByMultiplePropertiesUsingOr`
**官方注释**:
```
/**
* Find entities by multiple {@link Indexed} properties using {@literal OR}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByMultiplePropertiesUsingOr() {

		flushTestUsers();

		var aryaAndJon = repository.findByFirstnameOrLastname(arya.getFirstname(), jon.getLastname());

		assertThat(aryaAndJon).containsOnly(arya, jon);
	}
```
**关键断言**:
- assertThat(aryaAndJon).containsOnly(arya, jon);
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

#### 测试方法 `findByQueryByExample`
**官方注释**:
```
/**
* Find entities by {@link Example Query by Example}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByQueryByExample() {

		flushTestUsers();

		var example = Example.of(new Person(null, "stark", null));

		var starks = repository.findAll(example);

		assertThat(starks).contains(arya, eddard).doesNotContain(jon);
	}
```
**关键断言**:
- assertThat(starks).contains(arya, eddard).doesNotContain(jon);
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

#### 测试方法 `findByReturningPage`
**官方注释**:
```
/**
* Find entities in range defined by {@link Pageable}.
*/
```
**核心目的**:
- 分页/切片查询
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByReturningPage() {

		flushTestUsers();

		var page1 = repository.findPersonByLastname(eddard.getLastname(), PageRequest.of(0, 5));

		assertThat(page1.getNumberOfElements()).isEqualTo(5);
		assertThat(page1.getTotalElements()).isEqualTo(6);

		var page2 = repository.findPersonByLastname(eddard.getLastname(), PageRequest.of(1, 5));

		assertThat(page2.getNumberOfElements()).isEqualTo(1);
		assertThat(page2.getTotalElements()).isEqualTo(6);
	}
```
**关键断言**:
- assertThat(page1.getNumberOfElements()).isEqualTo(5);
- assertThat(page1.getTotalElements()).isEqualTo(6);
- assertThat(page2.getNumberOfElements()).isEqualTo(1);
- assertThat(page2.getTotalElements()).isEqualTo(6);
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

#### 测试方法 `findByEmbeddedProperty`
**官方注释**:
```
/**
* Find entity by a single {@link Indexed} property on an embedded entity.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByEmbeddedProperty() {

		var winterfell = new Address();
		winterfell.setCountry("the north");
		winterfell.setCity("winterfell");

		eddard.setAddress(winterfell);

		flushTestUsers();

		var eddardStark = repository.findByAddress_City(winterfell.getCity());

		assertThat(eddardStark).containsOnly(eddard);
	}
```
**关键断言**:
- assertThat(eddardStark).containsOnly(eddard);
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

#### 测试方法 `findByGeoLocationProperty`
**官方注释**:
```
/**
* Find entity by a {@link GeoIndexed} property on an embedded entity.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByGeoLocationProperty() {

		var winterfell = new Address();
		winterfell.setCountry("the north");
		winterfell.setCity("winterfell");
		winterfell.setLocation(new Point(52.9541053, -1.2401016));

		eddard.setAddress(winterfell);

		var casterlystein = new Address();
		casterlystein.setCountry("Westerland");
		casterlystein.setCity("Casterlystein");
		casterlystein.setLocation(new Point(51.5287352, -0.3817819));

		robb.setAddress(casterlystein);

		flushTestUsers();

		var innerCircle = new Circle(new Point(51.8911912, -0.4979756), new Distance(50, Metrics.KILOMETERS));
		var eddardStark = repository.findByAddress_LocationWithin(innerCircle);

		assertThat(eddardStark).containsOnly(robb);

		var biggerCircle = new Circle(new Point(51.8911912, -0.4979756), new Distance(200, Metrics.KILOMETERS));
		var eddardAndRobbStark = repository.findByAddress_LocationWithin(biggerCircle);

		assertThat(eddardAndRobbStark).hasSize(2).contains(robb, eddard);
	}
```
**关键断言**:
- assertThat(eddardStark).containsOnly(robb);
- assertThat(eddardAndRobbStark).hasSize(2).contains(robb, eddard);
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

#### 测试方法 `useReferencesToStoreDataToOtherObjects`
**官方注释**:
```
/**
* Store references to other entities without embedding all data. <br />
* Print out the hash structure within Redis.
*/
```
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void useReferencesToStoreDataToOtherObjects() {

		flushTestUsers();

		eddard.setChildren(Arrays.asList(jon, robb, sansa, arya, bran, rickon));

		repository.save(eddard);

		assertThat(repository.findById(eddard.getId())).hasValueSatisfying(it -> {
			assertThat(it.getChildren()).contains(jon, robb, sansa, arya, bran, rickon);
		});

		/*
		 * Deceased:
		 *
		 * - Robb was killed by Roose Bolton during the Red Wedding.
		 * - Jon was stabbed by brothers or the Night's Watch.
		 */
		repository.deleteAll(Arrays.asList(robb, jon));

		assertThat(repository.findById(eddard.getId())).hasValueSatisfying(it -> {
			assertThat(it.getChildren()).contains(sansa, arya, bran, rickon);
			assertThat(it.getChildren()).doesNotContain(robb, jon);
		});
	}
```
**关键断言**:
- assertThat(repository.findById(eddard.getId())).hasValueSatisfying(it -> {
- assertThat(it.getChildren()).contains(jon, robb, sansa, arya, bran, rickon);
- assertThat(repository.findById(eddard.getId())).hasValueSatisfying(it -> {
- assertThat(it.getChildren()).contains(sansa, arya, bran, rickon);
- assertThat(it.getChildren()).doesNotContain(robb, jon);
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