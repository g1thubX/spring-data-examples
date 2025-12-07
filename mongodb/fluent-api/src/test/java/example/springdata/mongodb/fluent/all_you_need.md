# `mongodb/fluent-api/src/test/java/example/springdata/mongodb/fluent` 测试教程总览

## 目录内测试类一览

1. `FluentMongoApiTests` - 文件 `FluentMongoApiTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## FluentMongoApiTests 教程
- **包路径**: `example.springdata.mongodb.fluent`
- **文件**: `FluentMongoApiTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Some tests showing usage and capabilities of {@link FluentMongoOperations}. <br />
* Please note index and testdata setup in {@link ApplicationConfiguration} with
* <dl>
* <dt>3 Planets</dt>
* <dd>alderaan, stewjon, tatooine</dd>
* <dt>4 Jedis</dt>
* <dd>anakin, leia, luke, obi-wan</dd>
* <dt>1 Human</dt>
* <dd>han</dd>
* </dl>
*
* @author Christoph Strobl
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `usePredefinedFinder` | 针对 `usePredefinedFinder` 的业务验证 |
| 2 | `fetchInterfaceProjection` | 针对 `fetchInterfaceProjection` 的业务验证 |
| 3 | `queryFirstVsOne` | 针对 `queryFirstVsOne` 的业务验证 |
| 4 | `geoNearQuery` | 针对 `geoNearQuery` 的业务验证 |
| 5 | `querySpecificCollection` | 针对 `querySpecificCollection` 的业务验证 |
| 6 | `justInsertOne` | 针对 `justInsertOne` 的业务验证 |
| 7 | `updateAndUpsert` | 针对 `updateAndUpsert` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `usePredefinedFinder`
**官方注释**:
```
/**
* Use the predefined lookup method {@link #findLuke} to query the {@literal star-wars} collection derived from
* {@link SWCharacter}. The originating domain type {@link SWCharacter} is used for mapping the query to
* {@link org.bson.Document}s which results in <code>{ firstname : "luke" }</code> as {@link SWCharacter#name} is
* mapped to {@literal firstname} via {@link org.springframework.data.mongodb.core.mapping.Field}. <br />
* For return type mapping {@link Jedi} is used which allows also reading back the {@link Jedi#lastname} next to the
* {@literal firstname}. <br />
* The samples below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         This is not possible with classic MongoOperations.
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void usePredefinedFinder() {
		assertThat(findLuke.one()).contains(new Jedi("luke", "skywalker"));
	}
```
**关键断言**:
- assertThat(findLuke.one()).contains(new Jedi("luke", "skywalker"));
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

#### 测试方法 `fetchInterfaceProjection`
**官方注释**:
```
/**
* Using {@code as(java.lang.Class)} allows to not only map resulting {@link org.bson.Document}s into a given class
* but also creating interfaces, limiting access to properties. <br />
* {@link Sith#getName()} defines a SpEL expression for {@code firstname + " " + lastname} of the target object via
* {@link org.springframework.beans.factory.annotation.Value}.<br />
* The samples below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         This is not possible with classic MongoOperations.
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void fetchInterfaceProjection() {

		var anakin = mongoOps.query(Jedi.class) // SWCharacter does only define the collection, id and name
				.as(Sith.class) // use an interface as return type to create a projection
				.matching(query(where("firstname").is("anakin"))) // so properties are taken as is
				.oneValue();

		assertThat(anakin.getName()).isEqualTo("anakin skywalker");
	}
```
**关键断言**:
- assertThat(anakin.getName()).isEqualTo("anakin skywalker");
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

#### 测试方法 `queryFirstVsOne`
**官方注释**:
```
/**
* The difference between the terminating methods {@link TerminatingFind#first()} and {@link TerminatingFind#one()} is
* that {@code fist()} returns the very first entry found or none at all. Therefore the query execution is limited to
* exactly {@code 1} element via {@link com.mongodb.client.FindIterable#limit(int)}; <br />
* {@code one()} on the other hand makes a hard assumption on cardinality of the query result and expects exactly one
* element to match the query or none at all. If more than one match is found {@code one()} raises an
* {@link IncorrectResultSizeDataAccessException}. Under the hood, the query execution is limited to {@code 2}
* elements. <br />
* The samples below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         // find first();
*         return template.find(query(where("lastname").is("skywalker")).limit(1), SWCharacter.class, "star-wars")
*             .iterator()
*             .next();
*
*         // find one();
*         List result =  template.find(query(where("lastname").is("skywalker")).limit(2), SWCharacter.class, "star-wars");
*		   if(result.size() > 1) {
*		       throw new IncorrectResultSize...
*		   }
*		   return result.iterator().next();
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void queryFirstVsOne() {

		mongoOps.query(SWCharacter.class) // SWCharacter does only define the collection, id and name
				.matching(query(where("lastname").is("skywalker"))) // so properties are taken as is
				.first(); // and we'll just get the first whatever entry if there is.

		assertThatExceptionOfType(IncorrectResultSizeDataAccessException.class) //
				.isThrownBy(() -> {

					mongoOps.query(SWCharacter.class) // SWCharacter does only define the collection, id and name
							.matching(query(where("lastname").is("skywalker"))) // so properties are taken as is
							.one(); // and we expect there is only one entry matching. Not more! But obviously there is.
				});
	}
```
**关键断言**:
- assertThatExceptionOfType(IncorrectResultSizeDataAccessException.class) //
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

#### 测试方法 `geoNearQuery`
**官方注释**:
```
/**
* GeoNear operations can be executed via {@code near} which needs to be given a {@link NearQuery}. By doing so the
* API will from then on only provide methods suitable for executing a {@literal near} query. In this case options
* like {@code first()} or {@code one()} are no longer available. Even the return type for {@code all()} switches from
* {@link List} to {@link GeoResults}. <br />
* Still it is possible to map the {@code content} of a single {@link org.springframework.data.geo.GeoResult} to a
* different type using {@code as(Class)}. <br />
* The samples below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         template.geoNear(alderaanWithin3Parsecs, SWCharacter.class, "star-wars", Jedi.class);
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void geoNearQuery() {

		var results = mongoOps.query(SWCharacter.class) // SWCharacter defines collection, id and name
				.as(Jedi.class) // but we want to map the results to Jedi
				.near(alderaanWithin3Parsecs) // and find those with home planet near alderaan
				.all();

		assertThat(results.getContent()).hasSize(2);
	}
```
**关键断言**:
- assertThat(results.getContent()).hasSize(2);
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

#### 测试方法 `querySpecificCollection`
**官方注释**:
```
/**
* In this case {@link Human} does not have an explicit {@link org.springframework.data.mongodb.core.mapping.Document}
* annotation which results in {@literal human} as the default collection name. Via {@code inCollection(String)} it is
* possible to override the default and set it to whatever collection should be queried. <br />
* As there is no different return type declared via {@code as(String)}, the originating domain type {@link Human} is
* used for both query and result mapping. <br />
* The sample below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         template.find(query(where("lastname").is("skywalker")), Human.class, "star-wars");
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void querySpecificCollection() {

		var skywalkers = mongoOps.query(Human.class) // Human does not define a collection via @Document
				.inCollection("star-wars") // so we set an explicit collection name
				.matching(query(where("lastname").is("skywalker"))) // to find all documents with a matching "lastname"
				.all();

		assertThat(skywalkers).containsExactlyInAnyOrder(new Human("anakin", "skywalker"), new Human("luke", "skywalker"));
	}
```
**关键断言**:
- assertThat(skywalkers).containsExactlyInAnyOrder(new Human("anakin", "skywalker"), new Human("luke", "skywalker"));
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

#### 测试方法 `justInsertOne`
**官方注释**:
```
/**
* Simple insert operation adding a new {@link Jedi} to the {@literal star-wars} collection.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void justInsertOne() {

		var chewbacca = new SWCharacter("Chewbacca");

		mongoOps.insert(SWCharacter.class).one(chewbacca);

		assertThat(chewbacca.getId()).isNotBlank();
	}
```
**关键断言**:
- assertThat(chewbacca.getId()).isNotBlank();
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

#### 测试方法 `updateAndUpsert`
**官方注释**:
```
/**
* {@link FluentMongoOperations#update(Class)} defines the entry point for performing modifications on potentially
* already existing document without replacing the entire document. The domain type is used for both mapping the query
* identifying the potential update candidates as well as the property mapping for the
* {@link org.springframework.data.mongodb.core.query.Update} itself. <br />
* The sample below would read something like the following using classic {@link MongoOperations}.
*
* <pre>
*     <code>
*         template.upsert(query(where("lastname").is("windu")), update("name", "mence"), Jedi.class, "star-wars");
*     </code>
* </pre>
*/
```
**核心目的**:
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void updateAndUpsert() {

		var result = mongoOps.update(Jedi.class) // Jedi defines the collection and field mapping
				.matching(query(where("lastname").is("windu"))) // so "last" maps to "lastname".
				.apply(update("name", "mence")) // We'll update the "firstname" to "mence"
				.upsert(); // and add a new document if it does not exist already.

		assertThat(result.getMatchedCount()).isEqualTo(0);
		assertThat(result.getUpsertedId()).isNotNull();

		assertThat(
				mongoOps.query(Human.class).inCollection("star-wars").matching(query(where("firstname").is("mence"))).one())
						.contains(new Human("mence", "windu"));
	}
```
**关键断言**:
- assertThat(result.getMatchedCount()).isEqualTo(0);
- assertThat(result.getUpsertedId()).isNotNull();
- assertThat(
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