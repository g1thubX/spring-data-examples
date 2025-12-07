# `mongodb/query-by-example/src/test/java/example/springdata/mongodb/querybyexample` 测试教程总览

## 目录内测试类一览

1. `ContactRepositoryIntegrationTests` - 文件 `ContactRepositoryIntegrationTests.java`
2. `MongoOperationsIntegrationTests` - 文件 `MongoOperationsIntegrationTests.java`
3. `UserRepositoryIntegrationTests` - 文件 `UserRepositoryIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ContactRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.querybyexample`
- **文件**: `ContactRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Integration test showing the usage of MongoDB Query-by-Example support through Spring Data repositories for a case
* where two domain types are stored in one collection.
*
* @author Mark Paluch
* @author Oliver Gierke
* @soundtrack Paul van Dyk - VONYC Sessions Episode 496 with guest Armin van Buuren
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `countByConcreteSubtypeExample` | 针对 `countByConcreteSubtypeExample` 的业务验证 |
| 2 | `findAllPersonsBySimpleExample` | 针对 `findAllPersonsBySimpleExample` 的业务验证 |
| 3 | `findAllRelativesBySimpleExample` | 针对 `findAllRelativesBySimpleExample` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `countByConcreteSubtypeExample`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void countByConcreteSubtypeExample() {

		var example = Example.of(new Person(null, null, null));

		assertThat(userRepository.count(example)).isEqualTo(3L);
	}
```
**关键断言**:
- assertThat(userRepository.count(example)).isEqualTo(3L);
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

#### 测试方法 `findAllPersonsBySimpleExample`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findAllPersonsBySimpleExample() {

		var example = Example.of(new Person(".*", null, null), //
				matching().withStringMatcher(StringMatcher.REGEX));

		assertThat(userRepository.findAll(example)).contains(skyler, walter, flynn);
		assertThat((Iterable) userRepository.findAll(example)).doesNotContain(hank, marie);
	}
```
**关键断言**:
- assertThat(userRepository.findAll(example)).contains(skyler, walter, flynn);
- assertThat((Iterable) userRepository.findAll(example)).doesNotContain(hank, marie);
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

#### 测试方法 `findAllRelativesBySimpleExample`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findAllRelativesBySimpleExample() {

		var example = Example.of(new Relative(".*", null, null), //
				matching().withStringMatcher(StringMatcher.REGEX));

		assertThat(contactRepository.findAll(example)).contains(hank, marie);
		assertThat((Iterable) contactRepository.findAll(example)).doesNotContain(skyler, walter, flynn);
	}
```
**关键断言**:
- assertThat(contactRepository.findAll(example)).contains(hank, marie);
- assertThat((Iterable) contactRepository.findAll(example)).doesNotContain(skyler, walter, flynn);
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

## MongoOperationsIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.querybyexample`
- **文件**: `MongoOperationsIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Integration test showing the usage of MongoDB Query-by-Example support through Spring Data repositories.
*
* @author Mark Paluch
* @author Oliver Gierke
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `ignoreNullProperties` | 针对 `ignoreNullProperties` 的业务验证 |
| 2 | `substringMatching` | 针对 `substringMatching` 的业务验证 |
| 3 | `regexMatching` | 针对 `regexMatching` 的业务验证 |
| 4 | `matchStartingStringsIgnoreCase` | 针对 `matchStartingStringsIgnoreCase` 的业务验证 |
| 5 | `configuringMatchersUsingLambdas` | 针对 `configuringMatchersUsingLambdas` 的业务验证 |
| 6 | `valueTransformer` | 针对 `valueTransformer` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `ignoreNullProperties`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void ignoreNullProperties() {

		var query = query(byExample(new Person(null, null, 17)));

		assertThat(operations.find(query, Person.class)).contains(flynn);
	}
```
**关键断言**:
- assertThat(operations.find(query, Person.class)).contains(flynn);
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

#### 测试方法 `substringMatching`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void substringMatching() {

		var example = Example.of(new Person("er", null, null), matching().//
				withStringMatcher(StringMatcher.ENDING));

		assertThat(operations.find(query(byExample(example)), Person.class)).contains(skyler, walter);
	}
```
**关键断言**:
- assertThat(operations.find(query(byExample(example)), Person.class)).contains(skyler, walter);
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

#### 测试方法 `regexMatching`
**官方注释**:
```
/**
* @see #154
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void regexMatching() {

		var example = Example.of(new Person("(Skyl|Walt)er", null, null), matching().//
				withMatcher("firstname", GenericPropertyMatcher::regex));

		assertThat(operations.find(query(byExample(example)), Person.class)).contains(skyler, walter);
	}
```
**关键断言**:
- assertThat(operations.find(query(byExample(example)), Person.class)).contains(skyler, walter);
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

#### 测试方法 `matchStartingStringsIgnoreCase`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void matchStartingStringsIgnoreCase() {

		var example = Example.of(new Person("Walter", "WHITE", null), matching(). //
				withIgnorePaths("age").//
				withMatcher("firstname", startsWith()).//
				withMatcher("lastname", ignoreCase()));

		assertThat(operations.find(query(byExample(example)), Person.class)).contains(flynn, walter);
	}
```
**关键断言**:
- assertThat(operations.find(query(byExample(example)), Person.class)).contains(flynn, walter);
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

#### 测试方法 `configuringMatchersUsingLambdas`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void configuringMatchersUsingLambdas() {

		var example = Example.of(new Person("Walter", "WHITE", null), matching().//
				withIgnorePaths("age"). //
				withMatcher("firstname", GenericPropertyMatcher::startsWith). //
				withMatcher("lastname", GenericPropertyMatcher::ignoreCase));

		assertThat(operations.find(query(byExample(example)), Person.class)).contains(flynn, walter);
	}
```
**关键断言**:
- assertThat(operations.find(query(byExample(example)), Person.class)).contains(flynn, walter);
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

#### 测试方法 `valueTransformer`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void valueTransformer() {

		var example = Example.of(new Person(null, "White", 99), matching(). //
				withMatcher("age", matcher -> matcher.transform(value -> Optional.of(50))));

		assertThat(operations.find(query(byExample(example)), Person.class)).contains(walter);
	}
```
**关键断言**:
- assertThat(operations.find(query(byExample(example)), Person.class)).contains(walter);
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

## UserRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.querybyexample`
- **文件**: `UserRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Integration test showing the usage of MongoDB Query-by-Example support through Spring Data repositories.
*
* @author Mark Paluch
* @author Oliver Gierke
* @author Jens Schauder
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `countBySimpleExample` | 针对 `countBySimpleExample` 的业务验证 |
| 2 | `ignorePropertiesAndMatchByAge` | 针对 `ignorePropertiesAndMatchByAge` 的业务验证 |
| 3 | `substringMatching` | 针对 `substringMatching` 的业务验证 |
| 4 | `regexMatching` | 针对 `regexMatching` 的业务验证 |
| 5 | `matchStartingStringsIgnoreCase` | 针对 `matchStartingStringsIgnoreCase` 的业务验证 |
| 6 | `configuringMatchersUsingLambdas` | 针对 `configuringMatchersUsingLambdas` 的业务验证 |
| 7 | `valueTransformer` | 针对 `valueTransformer` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `countBySimpleExample`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 断言校验
**完整代码**:
```java
	void countBySimpleExample() {

		var example = Example.of(new Person(null, "White", null));

		assertThat(repository.count(example)).isEqualTo(3L);
	}
```
**关键断言**:
- assertThat(repository.count(example)).isEqualTo(3L);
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

#### 测试方法 `ignorePropertiesAndMatchByAge`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void ignorePropertiesAndMatchByAge() {

		var example = Example.of(flynn, matching(). //
				withIgnorePaths("firstname", "lastname"));

		assertThat(repository.findOne(example)).contains(flynn);
	}
```
**关键断言**:
- assertThat(repository.findOne(example)).contains(flynn);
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

#### 测试方法 `substringMatching`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void substringMatching() {

		var example = Example.of(new Person("er", null, null), matching(). //
				withStringMatcher(StringMatcher.ENDING));

		assertThat(repository.findAll(example)).containsExactlyInAnyOrder(skyler, walter);
	}
```
**关键断言**:
- assertThat(repository.findAll(example)).containsExactlyInAnyOrder(skyler, walter);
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

#### 测试方法 `regexMatching`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void regexMatching() {

		var example = Example.of(new Person("(Skyl|Walt)er", null, null), matching(). //
				withMatcher("firstname", GenericPropertyMatcher::regex));

		assertThat(repository.findAll(example)).contains(skyler, walter);
	}
```
**关键断言**:
- assertThat(repository.findAll(example)).contains(skyler, walter);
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

#### 测试方法 `matchStartingStringsIgnoreCase`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void matchStartingStringsIgnoreCase() {

		var example = Example.of(new Person("Walter", "WHITE", null), matching(). //
				withIgnorePaths("age"). //
				withMatcher("firstname", startsWith()). //
				withMatcher("lastname", ignoreCase()));

		assertThat(repository.findAll(example)).containsExactlyInAnyOrder(flynn, walter);
	}
```
**关键断言**:
- assertThat(repository.findAll(example)).containsExactlyInAnyOrder(flynn, walter);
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

#### 测试方法 `configuringMatchersUsingLambdas`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void configuringMatchersUsingLambdas() {

		var example = Example.of(new Person("Walter", "WHITE", null), matching(). //
				withIgnorePaths("age"). //
				withMatcher("firstname", GenericPropertyMatcher::startsWith). //
				withMatcher("lastname", GenericPropertyMatcher::ignoreCase));

		assertThat(repository.findAll(example)).containsExactlyInAnyOrder(flynn, walter);
	}
```
**关键断言**:
- assertThat(repository.findAll(example)).containsExactlyInAnyOrder(flynn, walter);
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

#### 测试方法 `valueTransformer`
**官方注释**:
```
/**
* @see #153
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void valueTransformer() {

		var example = Example.of(new Person(null, "White", 99), matching(). //
				withMatcher("age", matcher -> matcher.transform(value -> Optional.of(50))));

		assertThat(repository.findAll(example)).containsExactlyInAnyOrder(walter);
	}
```
**关键断言**:
- assertThat(repository.findAll(example)).containsExactlyInAnyOrder(walter);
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