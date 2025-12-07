# `jpa/example/src/test/java/example/springdata/jpa/compositions` 测试教程总览

## 目录内测试类一览

1. `ComposedRepositoryTests` - 文件 `ComposedRepositoryTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ComposedRepositoryTests 教程
- **包路径**: `example.springdata.jpa.compositions`
- **文件**: `ComposedRepositoryTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot, Spring Transactions
### 类注释
```
/**
* Integration test showing the usage of a composite repository via {@link UserRepository}.
*
* @author Mark Paluch
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `testInsert` | 针对 `testInsert` 的业务验证 |
| 2 | `testContactRepository` | 针对 `testContactRepository` 的业务验证 |
| 3 | `testFindCoworkers` | 针对 `testFindCoworkers` 的业务验证 |
| 4 | `testFindSubordinates` | 针对 `testFindSubordinates` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `testInsert`
**官方注释**:
```
/**
* Tests inserting a user and asserts it can be loaded again.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void testInsert() {

		var user = new User();
		user.setUsername("username");

		user = repository.save(user);

		assertThat(repository.findById(user.getId())).hasValue(user);
	}
```
**关键断言**:
- assertThat(repository.findById(user.getId())).hasValue(user);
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

#### 测试方法 `testContactRepository`
**官方注释**:
```
/**
* Testing {@link ContactRepository} fragment.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void testContactRepository() {

		var walter = new User();
		walter.setUsername("heisenberg");
		walter.setFirstname("Walter");
		walter.setLastname("White");

		var walterJr = new User();
		walterJr.setUsername("flynn");
		walterJr.setFirstname("Walter Jr.");
		walterJr.setLastname("White");

		repository.saveAll(Arrays.asList(walter, walterJr));

		assertThat(repository.findRelatives(walter)).contains(walterJr);
	}
```
**关键断言**:
- assertThat(repository.findRelatives(walter)).contains(walterJr);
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

#### 测试方法 `testFindCoworkers`
**官方注释**:
```
/**
* Testing {@link EmployeeRepository} fragment.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void testFindCoworkers() {

		var gustavo = new User();
		gustavo.setUsername("pollosh");
		gustavo.setFirstname("Gustavo");
		gustavo.setLastname("Fring");

		var walter = new User();
		walter.setUsername("heisenberg");
		walter.setFirstname("Walter");
		walter.setLastname("White");
		walter.setManager(gustavo);

		var jesse = new User();
		jesse.setUsername("capncook");
		jesse.setFirstname("Jesse");
		jesse.setLastname("Pinkman");
		jesse.setManager(gustavo);

		repository.saveAll(Arrays.asList(gustavo, walter, jesse));

		assertThat(repository.findCoworkers(walter)).contains(jesse);
	}
```
**关键断言**:
- assertThat(repository.findCoworkers(walter)).contains(jesse);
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

#### 测试方法 `testFindSubordinates`
**官方注释**:
```
/**
* Testing {@link EmployeeRepository} fragment.
*/
```
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void testFindSubordinates() {

		var gustavo = new User();
		gustavo.setUsername("pollosh");
		gustavo.setFirstname("Gustavo");
		gustavo.setLastname("Fring");

		var walter = new User();
		walter.setUsername("heisenberg");
		walter.setFirstname("Walter");
		walter.setLastname("White");
		walter.setManager(gustavo);

		var jesse = new User();
		jesse.setUsername("capncook");
		jesse.setFirstname("Jesse");
		jesse.setLastname("Pinkman");
		jesse.setManager(gustavo);

		repository.saveAll(Arrays.asList(gustavo, walter, jesse));

		assertThat(repository.findSubordinates(gustavo)).contains(walter, jesse);
		assertThat(repository.findSubordinates(walter)).isEmpty();
	}
```
**关键断言**:
- assertThat(repository.findSubordinates(gustavo)).contains(walter, jesse);
- assertThat(repository.findSubordinates(walter)).isEmpty();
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