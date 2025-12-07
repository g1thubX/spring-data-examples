# `mongodb/example/src/test/java/example/springdata/mongodb/converters` 测试教程总览

## 目录内测试类一览

1. `CustomerIntegrationTests` - 文件 `CustomerIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## CustomerIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.converters`
- **文件**: `CustomerIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Integration tests for {@link Customer} conversions.
*
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `appliesConverters` | 针对 `appliesConverters` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `appliesConverters`
**官方注释**:
```
/**
* Applies {@link org.springframework.data.mongodb.core.convert.MongoValueConverter} to individual properties.
* {@code primary} and {@code secondary} are configured with different converters of which the first one uses JSON
* conversion and the second converter interacts directly with a MongoDB {@link Document}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void appliesConverters() {

		var primaryAddress = new Address(new Point(4.1, 5.6));
		primaryAddress.setStreet("308 Negra Arroyo Lane");
		primaryAddress.setZipCode("87104");

		var secondaryAddress = new Address(new Point(6.1, 7.6));
		secondaryAddress.setStreet("3828 Piermont Drive");
		secondaryAddress.setZipCode("87111");

		var customer = new Customer("Walter", "White");
		customer.setPrimary(primaryAddress);
		customer.setSecondary(secondaryAddress);

		operations.insert(customer);

		Document document = operations.findOne(new Query(), Document.class, "customer");

		assertThat(document.get("primary"))
				.isEqualTo("{\"location\":{\"x\":4.1,\"y\":5.6},\"street\":\"308 Negra Arroyo Lane\",\"zipCode\":\"87104\"}");
		assertThat(document.get("secondary")).isEqualTo(
				new Document("x", secondaryAddress.getLocation().getX()).append("y", secondaryAddress.getLocation().getY()));

		Customer loadedCustomer = operations.findOne(new Query(), Customer.class, "customer");

		// Primary address marshalled as JSON
		assertThat(loadedCustomer.getPrimary()).isNotNull();
		assertThat(loadedCustomer.getPrimary().getStreet()).isEqualTo(primaryAddress.getStreet());
		assertThat(loadedCustomer.getPrimary().getZipCode()).isEqualTo(primaryAddress.getZipCode());
		assertThat(loadedCustomer.getPrimary().getLocation()).isEqualTo(primaryAddress.getLocation());

		// Secondary address stores only location as the converter considers only points
		assertThat(loadedCustomer.getSecondary()).isNotNull();
		assertThat(loadedCustomer.getSecondary().getStreet()).isNull();
		assertThat(loadedCustomer.getSecondary().getLocation()).isEqualTo(secondaryAddress.getLocation());

	}
```
**关键断言**:
- assertThat(document.get("primary"))
- assertThat(document.get("secondary")).isEqualTo(
- assertThat(loadedCustomer.getPrimary()).isNotNull();
- assertThat(loadedCustomer.getPrimary().getStreet()).isEqualTo(primaryAddress.getStreet());
- assertThat(loadedCustomer.getPrimary().getZipCode()).isEqualTo(primaryAddress.getZipCode());
- assertThat(loadedCustomer.getPrimary().getLocation()).isEqualTo(primaryAddress.getLocation());
- assertThat(loadedCustomer.getSecondary()).isNotNull();
- assertThat(loadedCustomer.getSecondary().getStreet()).isNull();
- assertThat(loadedCustomer.getSecondary().getLocation()).isEqualTo(secondaryAddress.getLocation());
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