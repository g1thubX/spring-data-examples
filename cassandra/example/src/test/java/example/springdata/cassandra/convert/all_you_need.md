# `cassandra/example/src/test/java/example/springdata/cassandra/convert` 测试教程总览

## 目录内测试类一览

1. `ConversionIntegrationTests` - 文件 `ConversionIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ConversionIntegrationTests 教程
- **包路径**: `example.springdata.cassandra.convert`
- **文件**: `ConversionIntegrationTests.java`
- **技术栈**: AssertJ, Cassandra, JUnit 5, Spring Boot
### 类注释
```
/**
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldCreateAddressbook` | 针对 `shouldCreateAddressbook` 的业务验证 |
| 2 | `shouldReadAddressbook` | 针对 `shouldReadAddressbook` 的业务验证 |
| 3 | `shouldReadCustomAddressbook` | 针对 `shouldReadCustomAddressbook` 的业务验证 |
| 4 | `shouldWriteConvertedMapsAndTuples` | 针对 `shouldWriteConvertedMapsAndTuples` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **Cassandra**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `shouldCreateAddressbook`
**官方注释**:
```
/**
* Creates and stores a new {@link Addressbook} inside of Cassandra. {@link Contact} classes are converted using the
* custom {@link example.springdata.cassandra.convert.ConverterConfiguration.PersonWriteConverter}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldCreateAddressbook() {

		var addressbook = new Addressbook();
		addressbook.setId("private");

		addressbook.setMe(new Contact("Walter", "White"));
		addressbook.setFriends(Arrays.asList(new Contact("Jesse", "Pinkman"), new Contact("Saul", "Goodman")));

		operations.insert(addressbook);

		var row = operations.selectOne(QueryBuilder.selectFrom("addressbook").all().asCql(), Row.class);

		assertThat(row).isNotNull();

		assertThat(row.getString("id")).isEqualTo("private");
		assertThat(row.getString("me")).contains("\"firstname\":\"Walter\"");
		assertThat(row.getList("friends", String.class)).hasSize(2);
	}
```
**关键断言**:
- assertThat(row).isNotNull();
- assertThat(row.getString("id")).isEqualTo("private");
- assertThat(row.getString("me")).contains("\"firstname\":\"Walter\"");
- assertThat(row.getList("friends", String.class)).hasSize(2);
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

#### 测试方法 `shouldReadAddressbook`
**官方注释**:
```
/**
* Creates and loads a new {@link Addressbook} inside of Cassandra. {@link Contact} classes are converted using the
* custom {@link example.springdata.cassandra.convert.ConverterConfiguration.PersonReadConverter}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldReadAddressbook() {

		var addressbook = new Addressbook();
		addressbook.setId("private");

		addressbook.setMe(new Contact("Walter", "White"));
		addressbook.setFriends(Arrays.asList(new Contact("Jesse", "Pinkman"), new Contact("Saul", "Goodman")));

		operations.insert(addressbook);

		var loaded = operations.selectOne(QueryBuilder.selectFrom("addressbook").all().asCql(), Addressbook.class);

		assertThat(loaded.getMe()).isEqualTo(addressbook.getMe());
		assertThat(loaded.getFriends()).isEqualTo(addressbook.getFriends());
	}
```
**关键断言**:
- assertThat(loaded.getMe()).isEqualTo(addressbook.getMe());
- assertThat(loaded.getFriends()).isEqualTo(addressbook.getFriends());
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

#### 测试方法 `shouldReadCustomAddressbook`
**官方注释**:
```
/**
* Creates and stores a new {@link Addressbook} inside of Cassandra. The {@link Addressbook} is read back to a
* {@link CustomAddressbook} class using the
* {@link example.springdata.cassandra.convert.ConverterConfiguration.CustomAddressbookReadConverter}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldReadCustomAddressbook() {

		var addressbook = new Addressbook();
		addressbook.setId("private");

		addressbook.setMe(new Contact("Walter", "White"));

		operations.insert(addressbook);

		var loaded = operations.selectOne(QueryBuilder.selectFrom("addressbook").all().asCql(),
				CustomAddressbook.class);

		assertThat(loaded.theId()).isEqualTo(addressbook.getId());
		assertThat(loaded.myDetailsAsJson()).contains("\"firstname\":\"Walter\"");
	}
```
**关键断言**:
- assertThat(loaded.theId()).isEqualTo(addressbook.getId());
- assertThat(loaded.myDetailsAsJson()).contains("\"firstname\":\"Walter\"");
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

#### 测试方法 `shouldWriteConvertedMapsAndTuples`
**官方注释**:
```
/**
* Creates and stores a new {@link Addressbook} inside of Cassandra writing map and tuple columns.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldWriteConvertedMapsAndTuples() {

		var addressbook = new Addressbook();
		addressbook.setId("private");

		Map<Integer, Currency> preferredCurrencies = new HashMap<>();
		preferredCurrencies.put(1, Currency.getInstance("USD"));
		preferredCurrencies.put(2, Currency.getInstance("EUR"));

		var address = new Address("3828 Piermont Dr", "Albuquerque", "87111");

		addressbook.setPreferredCurrencies(preferredCurrencies);
		addressbook.setAddress(address);

		operations.insert(addressbook);

		var row = operations.selectOne(QueryBuilder.selectFrom("addressbook").all().asCql(), Row.class);

		assertThat(row).isNotNull();

		var tupleValue = row.getTupleValue("address");
		assertThat(tupleValue.getString(0)).isEqualTo(address.address());
		assertThat(tupleValue.getString(1)).isEqualTo(address.city());
		assertThat(tupleValue.getString(2)).isEqualTo(address.zip());

		var rawPreferredCurrencies = row.getMap("preferredCurrencies", Integer.class, String.class);

		assertThat(rawPreferredCurrencies).containsEntry(1, "USD").containsEntry(2, "EUR");
	}
```
**关键断言**:
- assertThat(row).isNotNull();
- assertThat(tupleValue.getString(0)).isEqualTo(address.address());
- assertThat(tupleValue.getString(1)).isEqualTo(address.city());
- assertThat(tupleValue.getString(2)).isEqualTo(address.zip());
- assertThat(rawPreferredCurrencies).containsEntry(1, "USD").containsEntry(2, "EUR");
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