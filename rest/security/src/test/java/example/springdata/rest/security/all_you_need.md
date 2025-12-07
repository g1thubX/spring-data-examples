# `rest/security/src/test/java/example/springdata/rest/security` 测试教程总览

## 目录内测试类一览

1. `MethodLevelSecurityTests` - 文件 `MethodLevelSecurityTests.java`
2. `UrlLevelSecurityTests` - 文件 `UrlLevelSecurityTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## MethodLevelSecurityTests 教程
- **包路径**: `example.springdata.rest.security`
- **文件**: `MethodLevelSecurityTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot, Spring Security
### 类注释
```
/**
* Collection of test cases used to verify method-level security.
*
* @author Greg Turnquist
* @author Oliver Gierke
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `rejectsMethodInvocationsForNoAuth` | 针对 `rejectsMethodInvocationsForNoAuth` 的业务验证 |
| 2 | `rejectsMethodInvocationsForAuthWithInsufficientPermissions` | 针对 `rejectsMethodInvocationsForAuthWithInsufficientPermissions` 的业务验证 |
| 3 | `allowsMethodInvocationsForAuthWithSufficientPermissions` | 针对 `allowsMethodInvocationsForAuthWithSufficientPermissions` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Security**: 针对该技术的核心用法与断言
### 测试方法详解
#### 测试方法 `rejectsMethodInvocationsForNoAuth`
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
**完整代码**:
```java
	void rejectsMethodInvocationsForNoAuth() {

		try {
			itemRepository.findAll();
			fail("Expected a security error");
		} catch (AuthenticationCredentialsNotFoundException e) {
			// expected
		}

		try {
			itemRepository.save(new Item("MacBook Pro"));
			fail("Expected a security error");
		} catch (AuthenticationCredentialsNotFoundException e) {
			// expected
		}

		try {
			itemRepository.deleteById(1L);
			fail("Expected a security error");
		} catch (AuthenticationCredentialsNotFoundException e) {
			// expected
		}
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

#### 测试方法 `rejectsMethodInvocationsForAuthWithInsufficientPermissions`
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
**完整代码**:
```java
	void rejectsMethodInvocationsForAuthWithInsufficientPermissions() {

		SecurityUtils.runAs("system", "system", "ROLE_USER");

		itemRepository.findAll();

		try {
			itemRepository.save(new Item("MacBook Pro"));
			fail("Expected a security error");
		} catch (AccessDeniedException e) {
			// expected
		}
		try {
			itemRepository.deleteById(1L);
			fail("Expected a security error");
		} catch (AccessDeniedException e) {
			// expected
		}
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

#### 测试方法 `allowsMethodInvocationsForAuthWithSufficientPermissions`
**核心目的**:
- 数据保存
- 数据删除
- 数据查询
**完整代码**:
```java
	void allowsMethodInvocationsForAuthWithSufficientPermissions() {

		SecurityUtils.runAs("system", "system", "ROLE_USER", "ROLE_ADMIN");

		itemRepository.findAll();

		var item = itemRepository.save(new Item("MacBook Pro"));

		itemRepository.deleteById(item.getId());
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

## UrlLevelSecurityTests 教程
- **包路径**: `example.springdata.rest.security`
- **文件**: `UrlLevelSecurityTests.java`
- **技术栈**: AssertJ, JUnit 5, MockMvc (Spring MVC Testing), Spring Boot, Spring Security
### 类注释
```
/**
* Test cases that verify the URL level of security by using the Spring MVC test framework.
*
* @author Greg Turnquist
* @author Oliver Gierke
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `allowsAccessToRootResource` | 针对 `allowsAccessToRootResource` 的业务验证 |
| 2 | `rejectsPostAccessToCollectionResource` | 针对 `rejectsPostAccessToCollectionResource` 的业务验证 |
| 3 | `allowsGetRequestsButRejectsPostForUser` | 针对 `allowsGetRequestsButRejectsPostForUser` 的业务验证 |
| 4 | `allowsPostRequestForAdmin` | 针对 `allowsPostRequestForAdmin` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MockMvc**: 模拟MVC请求链路，无需真正启动Servlet容器
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Spring Security**: 针对该技术的核心用法与断言
### 测试方法详解
#### 测试方法 `allowsAccessToRootResource`
**核心目的**:
- 数据查询
**完整代码**:
```java
	void allowsAccessToRootResource() throws Exception {

		mvc.perform(get("/").//
				accept(MediaTypes.HAL_JSON)).//
				andExpect(status().isOk()).//
				andExpect(content().contentTypeCompatibleWith(MediaTypes.HAL_JSON));
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `rejectsPostAccessToCollectionResource`
**核心目的**:
- 验证方法功能是否符合预期
**完整代码**:
```java
	void rejectsPostAccessToCollectionResource() throws Exception {

		mvc.perform(post("/employees").//
				content(PAYLOAD).//
				accept(MediaTypes.HAL_JSON)).//
				andExpect(status().isUnauthorized());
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

#### 测试方法 `allowsGetRequestsButRejectsPostForUser`
**核心目的**:
- 数据查询
**完整代码**:
```java
	void allowsGetRequestsButRejectsPostForUser() throws Exception {

		var headers = new HttpHeaders();
		headers.add(HttpHeaders.ACCEPT, MediaTypes.HAL_JSON_VALUE);
		headers.add(HttpHeaders.AUTHORIZATION,
				"Basic " + new String(Base64.getEncoder().encodeToString(("greg:turnquist").getBytes())));

		mvc.perform(get("/employees").//
				headers(headers)).//
				andExpect(status().isOk()). //
				andExpect(content().contentTypeCompatibleWith(MediaTypes.HAL_JSON));

		mvc.perform(post("/employees").//
				headers(headers)).//
				andExpect(status().isForbidden());
	}
```
**关键断言**:
- 无显式断言，依赖异常或框架验证
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
5. 检查查询条件与返回结果
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `allowsPostRequestForAdmin`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void allowsPostRequestForAdmin() throws Exception {

		var headers = new HttpHeaders();
		headers.set(HttpHeaders.ACCEPT, MediaTypes.HAL_JSON_VALUE);
		headers.set(HttpHeaders.AUTHORIZATION,
				"Basic " + new String(Base64.getEncoder().encodeToString(("ollie:gierke").getBytes())));

		mvc.perform(get("/employees").//
				headers(headers)).//
				andExpect(content().contentTypeCompatibleWith(MediaTypes.HAL_JSON)).//
				andExpect(status().isOk());

		headers.set(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE);

		var location = mvc.perform(post("/employees").//
				content(PAYLOAD).//
				headers(headers)).//
				andExpect(status().isCreated()).//
				andReturn().getResponse().getHeader(HttpHeaders.LOCATION);

		var mapper = new ObjectMapper();

		var content = mvc.perform(get(location)).//
				andReturn().getResponse().getContentAsString();
		var employee = mapper.readValue(content, Employee.class);

		assertThat(employee.getFirstName()).isEqualTo("Saruman");
		assertThat(employee.getLastName()).isEqualTo("the White");
		assertThat(employee.getTitle()).isEqualTo("Wizard");
	}
```
**关键断言**:
- assertThat(employee.getFirstName()).isEqualTo("Saruman");
- assertThat(employee.getLastName()).isEqualTo("the White");
- assertThat(employee.getTitle()).isEqualTo("Wizard");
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
*共收录 2 个测试类，建议逐个练习以掌握对应技术点*