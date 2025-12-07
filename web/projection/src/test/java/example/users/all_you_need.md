# `web/projection/src/test/java/example/users` 测试教程总览

## 目录内测试类一览

1. `UserControllerClientTests` - 文件 `UserControllerClientTests.java`
2. `UserControllerIntegrationTests` - 文件 `UserControllerIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## UserControllerClientTests 教程
- **包路径**: `example.users`
- **文件**: `UserControllerClientTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot
### 类注释
```
/**
* Integration tests for {@link UserController} to demonstrate client-side resilience of the payload type against
* changes in the representation.
*
* @author Oliver Gierke
* @author Divya Srivastava
* @author Jens Schauder
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `accessJsonFieldsOnSimplePayload` | 针对 `accessJsonFieldsOnSimplePayload` 的业务验证 |
| 2 | `accessJsonFieldsOnNestedPayload` | 针对 `accessJsonFieldsOnNestedPayload` 的业务验证 |
| 3 | `accessXmlElementsOnSimplePayload` | 针对 `accessXmlElementsOnSimplePayload` 的业务验证 |
| 4 | `accessXmlElementsOnNestedPayload` | 针对 `accessXmlElementsOnNestedPayload` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `accessJsonFieldsOnSimplePayload`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void accessJsonFieldsOnSimplePayload() {
		assertDave(issueGet("/", MediaType.APPLICATION_JSON));
	}
```
**关键断言**:
- assertDave(issueGet("/", MediaType.APPLICATION_JSON));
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

#### 测试方法 `accessJsonFieldsOnNestedPayload`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void accessJsonFieldsOnNestedPayload() {
		assertDave(issueGet("/changed", MediaType.APPLICATION_JSON));
	}
```
**关键断言**:
- assertDave(issueGet("/changed", MediaType.APPLICATION_JSON));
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

#### 测试方法 `accessXmlElementsOnSimplePayload`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void accessXmlElementsOnSimplePayload() {
		assertDave(issueGet("/", MediaType.APPLICATION_XML));
	}
```
**关键断言**:
- assertDave(issueGet("/", MediaType.APPLICATION_XML));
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

#### 测试方法 `accessXmlElementsOnNestedPayload`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void accessXmlElementsOnNestedPayload() {
		assertDave(issueGet("/changed", MediaType.APPLICATION_XML));
	}
```
**关键断言**:
- assertDave(issueGet("/changed", MediaType.APPLICATION_XML));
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

## UserControllerIntegrationTests 教程
- **包路径**: `example.users`
- **文件**: `UserControllerIntegrationTests.java`
- **技术栈**: JUnit 5, MockMvc (Spring MVC Testing), Spring Boot
### 类注释
```
/**
* Integration tests for {@link UserController}.
*
* @author Oliver Gierke
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `handlesJsonPayloadWithExactProperties` | 针对 `handlesJsonPayloadWithExactProperties` 的业务验证 |
| 2 | `handlesJsonPayloadWithNestedProperties` | 针对 `handlesJsonPayloadWithNestedProperties` 的业务验证 |
| 3 | `handlesXmlPayLoadWithExactProperties` | 针对 `handlesXmlPayLoadWithExactProperties` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MockMvc**: 模拟MVC请求链路，无需真正启动Servlet容器
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `handlesJsonPayloadWithExactProperties`
**核心目的**:
- 验证方法功能是否符合预期
**完整代码**:
```java
	void handlesJsonPayloadWithExactProperties() throws Exception {
		postAndExpect("{ \"firstname\" : \"Dave\", \"lastname\" : \"Matthews\" }", MediaType.APPLICATION_JSON);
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

#### 测试方法 `handlesJsonPayloadWithNestedProperties`
**核心目的**:
- 验证方法功能是否符合预期
**完整代码**:
```java
	void handlesJsonPayloadWithNestedProperties() throws Exception {
		postAndExpect("{ \"user\" : { \"firstname\" : \"Dave\", \"lastname\" : \"Matthews\" } }",
				MediaType.APPLICATION_JSON);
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

#### 测试方法 `handlesXmlPayLoadWithExactProperties`
**核心目的**:
- 验证方法功能是否符合预期
**完整代码**:
```java
	void handlesXmlPayLoadWithExactProperties() throws Exception {

		postAndExpect("<user><firstname>Dave</firstname><lastname>Matthews</lastname></user>", MediaType.APPLICATION_XML);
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