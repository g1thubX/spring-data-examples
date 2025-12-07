# `ldap/example/src/test/java/example/springdata/ldap` 测试教程总览

## 目录内测试类一览

1. `PersonRepositoryIntegrationTests` - 文件 `PersonRepositoryIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## PersonRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.ldap`
- **文件**: `PersonRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, LDAP, Spring Boot
### 类注释
```
/**
* Integration tests for {@link PersonRepository}.
*
* @author Mark Paluch
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findOneByName` | 针对 `findOneByName` 的业务验证 |
| 2 | `findAll` | 针对 `findAll` 的业务验证 |
| 3 | `findByLastname` | 针对 `findByLastname` 的业务验证 |
| 4 | `addUser` | 针对 `addUser` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **LDAP**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `findOneByName`
**官方注释**:
```
/**
* Find a {@link Person} by its Id that is a full DN.
*
* @throws InvalidNameException
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findOneByName() throws InvalidNameException {

		var person = personRepository.findById(new LdapName("uid=bob,ou=people,dc=springframework,dc=org"));

		assertThat(person).hasValueSatisfying(it -> {
			assertThat(it.getFullName()).isEqualTo("Bob Hamilton");
			assertThat(it.getLastname()).isEqualTo("Hamilton");
			assertThat(it.getUid()).isEqualTo("bob");
		});
	}
```
**关键断言**:
- assertThat(person).hasValueSatisfying(it -> {
- assertThat(it.getFullName()).isEqualTo("Bob Hamilton");
- assertThat(it.getLastname()).isEqualTo("Hamilton");
- assertThat(it.getUid()).isEqualTo("bob");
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

#### 测试方法 `findAll`
**官方注释**:
```
/**
* Find all entries in the base path.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findAll() {

		var people = personRepository.findAll();

		assertThat(people).hasSize(3).extracting("uid").contains("bob", "joe", "ben");
	}
```
**关键断言**:
- assertThat(people).hasSize(3).extracting("uid").contains("bob", "joe", "ben");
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

#### 测试方法 `findByLastname`
**官方注释**:
```
/**
* Find all {@link Person} objects starting with {@code Ham} in the field {@code lastname}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findByLastname() {

		var people = personRepository.findByLastnameStartsWith("Ham");

		assertThat(people).hasSize(1).extracting("uid").contains("bob");
	}
```
**关键断言**:
- assertThat(people).hasSize(1).extracting("uid").contains("bob");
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

#### 测试方法 `addUser`
**官方注释**:
```
/**
* Add and remove a user to the LDAP repository.
*
* @throws InvalidNameException
*/
```
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
- 断言校验
**完整代码**:
```java
	void addUser() throws InvalidNameException {

		var walter = new Person();
		walter.setFullName("Walter White");
		walter.setUid("heisenberg");
		walter.setLastname("White");

		personRepository.save(walter);

		var people = personRepository.findByUid("heisenberg");

		assertThat(people).hasSize(1).extracting("fullName").contains("Walter White");

		personRepository.delete(people.get(0));
	}
```
**关键断言**:
- assertThat(people).hasSize(1).extracting("fullName").contains("Walter White");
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