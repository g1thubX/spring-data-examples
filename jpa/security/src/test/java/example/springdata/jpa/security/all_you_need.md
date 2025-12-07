# `jpa/security/src/test/java/example/springdata/jpa/security` 测试教程总览

## 目录内测试类一览

1. `SecurityIntegrationTests` - 文件 `SecurityIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## SecurityIntegrationTests 教程
- **包路径**: `example.springdata.jpa.security`
- **文件**: `SecurityIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot, Spring Security, Spring Transactions
### 类注释
```
/**
* Integration test to show the usage of Spring Security constructs within Repository query methods.
*
* @author Oliver Gierke
* @author Thomas Darimont
* @author Divya Srivastava
* @author Jens Schauder
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findBusinessObjectsForCurrentUserShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner` | 针对 `findBusinessObjectsForCurrentUserShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner` 的业务验证 |
| 2 | `findBusinessObjectsForCurrentUserShouldReturnAllObjectsForAdmin` | 针对 `findBusinessObjectsForCurrentUserShouldReturnAllObjectsForAdmin` 的业务验证 |
| 3 | `findBusinessObjectsForCurrentUserByIdShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner` | 针对 `findBusinessObjectsForCurrentUserByIdShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner` 的业务验证 |
| 4 | `findBusinessObjectsForCurrentUserByIdShouldReturnAllObjectsForAdmin` | 针对 `findBusinessObjectsForCurrentUserByIdShouldReturnAllObjectsForAdmin` 的业务验证 |
| 5 | `customUpdateStatementShouldAllowToUseSecurityContextInformationViaSpelParameters` | 针对 `customUpdateStatementShouldAllowToUseSecurityContextInformationViaSpelParameters` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Security**: 针对该技术的核心用法与断言
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `findBusinessObjectsForCurrentUserShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findBusinessObjectsForCurrentUserShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner() {

		SecurityContextHolder.getContext().setAuthentication(tomAuth);

		var businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUser();

		assertThat(businessObjects).containsExactly(object3);

		SecurityContextHolder.getContext().setAuthentication(new UsernamePasswordAuthenticationToken(ollie, "x"));

		businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUser();

		assertThat(businessObjects).containsExactly(object1, object2);
	}
```
**关键断言**:
- assertThat(businessObjects).containsExactly(object3);
- assertThat(businessObjects).containsExactly(object1, object2);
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

#### 测试方法 `findBusinessObjectsForCurrentUserShouldReturnAllObjectsForAdmin`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findBusinessObjectsForCurrentUserShouldReturnAllObjectsForAdmin() {

		SecurityContextHolder.getContext().setAuthentication(adminAuth);

		var businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUser();

		assertThat(businessObjects).containsExactly(object1, object2, object3);
	}
```
**关键断言**:
- assertThat(businessObjects).containsExactly(object1, object2, object3);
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

#### 测试方法 `findBusinessObjectsForCurrentUserByIdShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findBusinessObjectsForCurrentUserByIdShouldReturnOnlyBusinessObjectsWhereCurrentUserIsOwner() {

		SecurityContextHolder.getContext().setAuthentication(tomAuth);

		var businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUserById();

		assertThat(businessObjects).containsExactly(object3);

		SecurityContextHolder.getContext().setAuthentication(olliAuth);

		businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUserById();

		assertThat(businessObjects).containsExactly(object1, object2);
	}
```
**关键断言**:
- assertThat(businessObjects).containsExactly(object3);
- assertThat(businessObjects).containsExactly(object1, object2);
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

#### 测试方法 `findBusinessObjectsForCurrentUserByIdShouldReturnAllObjectsForAdmin`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findBusinessObjectsForCurrentUserByIdShouldReturnAllObjectsForAdmin() {

		SecurityContextHolder.getContext().setAuthentication(adminAuth);

		var businessObjects = secureBusinessObjectRepository.findBusinessObjectsForCurrentUserById();

		assertThat(businessObjects).containsExactly(object1, object2, object3);
	}
```
**关键断言**:
- assertThat(businessObjects).containsExactly(object1, object2, object3);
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

#### 测试方法 `customUpdateStatementShouldAllowToUseSecurityContextInformationViaSpelParameters`
**核心目的**:
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void customUpdateStatementShouldAllowToUseSecurityContextInformationViaSpelParameters() {

		SecurityContextHolder.getContext().setAuthentication(adminAuth);

		secureBusinessObjectRepository.modifyDataWithRecordingSecurityContext();

		for (var bo : businessObjectRepository.findAll()) {

			assertThat(bo.getLastModifiedDate()).isNotNull();
			assertThat(bo.getLastModifiedBy().getFirstname()).isEqualTo("admin");
		}
	}
```
**关键断言**:
- assertThat(bo.getLastModifiedDate()).isNotNull();
- assertThat(bo.getLastModifiedBy().getFirstname()).isEqualTo("admin");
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