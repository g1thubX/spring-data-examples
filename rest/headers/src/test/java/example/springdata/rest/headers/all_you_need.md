# `rest/headers/src/test/java/example/springdata/rest/headers` 测试教程总览

## 目录内测试类一览

1. `ApplicationIntegrationTests` - 文件 `ApplicationIntegrationTests.java`
2. `CrossOriginIntegrationTests` - 文件 `CrossOriginIntegrationTests.java`
3. `WebIntegrationTests` - 文件 `WebIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ApplicationIntegrationTests 教程
- **包路径**: `example.springdata.rest.headers`
- **文件**: `ApplicationIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration tests to bootstrap the application.
*
* @author Oliver Gierke
* @soundtrack The Intersphere - Out of phase (Live at Alte Feuerwache Mannheim)
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `initializesRepositoryWithSampleData` | 针对 `initializesRepositoryWithSampleData` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `initializesRepositoryWithSampleData`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	public void initializesRepositoryWithSampleData() {

		var result = repository.findAll();

		assertThat(result).hasSize(1);
		assertThat(result.iterator().next().getLastModifiedDate()).isNotNull();
	}
```
**关键断言**:
- assertThat(result).hasSize(1);
- assertThat(result.iterator().next().getLastModifiedDate()).isNotNull();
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

## CrossOriginIntegrationTests 教程
- **包路径**: `example.springdata.rest.headers`
- **文件**: `CrossOriginIntegrationTests.java`
- **技术栈**: JUnit 5, MockMvc (Spring MVC Testing), Spring Boot
### 类注释
```
/**
* Integration test for Cross-origin resource sharing.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `executePreflightRequest` | 针对 `executePreflightRequest` 的业务验证 |
| 2 | `executeCrossOriginRequest` | 针对 `executeCrossOriginRequest` 的业务验证 |
| 3 | `rejectCrossOriginRequest` | 针对 `rejectCrossOriginRequest` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MockMvc**: 模拟MVC请求链路，无需真正启动Servlet容器
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `executePreflightRequest`
**核心目的**:
- 数据查询
**完整代码**:
```java
	public void executePreflightRequest() throws Exception {

		var origin = "http://localhost:1234";
		var uri = URI.create("/customers");

		mvc.perform(options(uri).header(ORIGIN, origin).header(ACCESS_CONTROL_REQUEST_METHOD, "POST")) //
				.andExpect(header().string(ACCESS_CONTROL_ALLOW_ORIGIN, is(origin))) //
				.andExpect(header().string(ACCESS_CONTROL_ALLOW_METHODS, containsString("GET"))) //
				.andExpect(header().string(ACCESS_CONTROL_ALLOW_METHODS, containsString("POST"))); //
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

#### 测试方法 `executeCrossOriginRequest`
**核心目的**:
- 数据查询
**完整代码**:
```java
	public void executeCrossOriginRequest() throws Exception {

		var origin = "http://localhost:1234";
		var uri = URI.create("/customers");

		mvc.perform(get(uri).header(ORIGIN, origin)) //
				.andExpect(status().isOk()) //
				.andExpect(header().string(ACCESS_CONTROL_ALLOW_ORIGIN, is(origin)));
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

#### 测试方法 `rejectCrossOriginRequest`
**核心目的**:
- 数据查询
**完整代码**:
```java
	public void rejectCrossOriginRequest() throws Exception {

		var origin = "http://foo.bar";
		var uri = URI.create("/customers");

		mvc.perform(get(uri).header(ORIGIN, origin)) //
				.andExpect(status().isForbidden());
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


---

## WebIntegrationTests 教程
- **包路径**: `example.springdata.rest.headers`
- **文件**: `WebIntegrationTests.java`
- **技术栈**: JUnit 5, MockMvc (Spring MVC Testing), Spring Boot
### 类注释
```
/**
* @author Oliver Gierke
* @soundtrack The Intersphere - Out of phase (Live at Alte Feuerwache Mannheim)
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `executeConditionalGetRequests` | 针对 `executeConditionalGetRequests` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MockMvc**: 模拟MVC请求链路，无需真正启动Servlet容器
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `executeConditionalGetRequests`
**核心目的**:
- 数据查询
**完整代码**:
```java
	void executeConditionalGetRequests() throws Exception {

		var customer = customers.findAll().iterator().next();
		var uri = new UriTemplate("/customers/{id}").expand(customer.getId());

		var response = mvc.perform(get(uri)).//
				andExpect(header().string(ETAG, is(notNullValue()))).//
				andExpect(header().string(LAST_MODIFIED, is(notNullValue()))).//
				andReturn().getResponse();

		// ETag-based

		response = mvc.perform(get(uri).header(IF_NONE_MATCH, response.getHeader(ETAG))).//
				andExpect(status().isNotModified()).//
				andExpect(header().string(ETAG, is(notNullValue()))).//
				andExpect(header().string(LAST_MODIFIED, is(notNullValue()))).//
				andDo(document("if-none-match")).//
				andReturn().getResponse();

		// Last-modified-based

		mvc.perform(get(uri).header(IF_MODIFIED_SINCE, response.getHeader(LAST_MODIFIED))).//
				andExpect(status().isNotModified()).//
				andExpect(header().string(ETAG, is(notNullValue()))).//
				andExpect(header().string(LAST_MODIFIED, is(notNullValue()))).//
				andDo(document("if-modified-since"));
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