# `jpa/multitenant/partition/src/test/java/example/springdata/jpa/hibernatemultitenant/partition` 测试教程总览

## 目录内测试类一览

1. `ApplicationTests` - 文件 `ApplicationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## ApplicationTests 教程
- **包路径**: `example.springdata.jpa.hibernatemultitenant.partition`
- **文件**: `ApplicationTests.java`
- **技术栈**: AssertJ, JUnit 5, Spring Boot
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `saveAndLoadPerson` | 针对 `saveAndLoadPerson` 的业务验证 |
| 2 | `findById` | 针对 `findById` 的业务验证 |
| 3 | `queryJPQL` | 针对 `queryJPQL` 的业务验证 |
| 4 | `querySQL` | 针对 `querySQL` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `saveAndLoadPerson`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void saveAndLoadPerson() {

		final Person adam = createPerson(PIVOTAL, "Adam");
		final Person eve = createPerson(VMWARE, "Eve");

		assertThat(adam.getTenant()).isEqualTo(PIVOTAL);
		assertThat(eve.getTenant()).isEqualTo(VMWARE);

		currentTenant.setCurrentTenant(VMWARE);
		assertThat(persons.findAll()).extracting(Person::getName).containsExactly("Eve");

		currentTenant.setCurrentTenant(PIVOTAL);
		assertThat(persons.findAll()).extracting(Person::getName).containsExactly("Adam");
	}
```
**关键断言**:
- assertThat(adam.getTenant()).isEqualTo(PIVOTAL);
- assertThat(eve.getTenant()).isEqualTo(VMWARE);
- assertThat(persons.findAll()).extracting(Person::getName).containsExactly("Eve");
- assertThat(persons.findAll()).extracting(Person::getName).containsExactly("Adam");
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

#### 测试方法 `findById`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void findById() {

		final Person adam = createPerson(PIVOTAL, "Adam");
		final Person vAdam = createPerson(VMWARE, "Adam");

		currentTenant.setCurrentTenant(VMWARE);
		assertThat(persons.findById(vAdam.getId()).get().getTenant()).isEqualTo(VMWARE);
		assertThat(persons.findById(adam.getId())).isEmpty();
	}
```
**关键断言**:
- assertThat(persons.findById(vAdam.getId()).get().getTenant()).isEqualTo(VMWARE);
- assertThat(persons.findById(adam.getId())).isEmpty();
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

#### 测试方法 `queryJPQL`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void queryJPQL() {

		createPerson(PIVOTAL, "Adam");
		createPerson(VMWARE, "Adam");
		createPerson(VMWARE, "Eve");

		currentTenant.setCurrentTenant(VMWARE);
		assertThat(persons.findJpqlByName("Adam").getTenant()).isEqualTo(VMWARE);

		currentTenant.setCurrentTenant(PIVOTAL);
		assertThat(persons.findJpqlByName("Eve")).isNull();
	}
```
**关键断言**:
- assertThat(persons.findJpqlByName("Adam").getTenant()).isEqualTo(VMWARE);
- assertThat(persons.findJpqlByName("Eve")).isNull();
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

#### 测试方法 `querySQL`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void querySQL() {

		createPerson(PIVOTAL, "Adam");
		createPerson(VMWARE, "Adam");

		currentTenant.setCurrentTenant(VMWARE);
		assertThatThrownBy(() -> persons.findSqlByName("Adam")).isInstanceOf(IncorrectResultSizeDataAccessException.class);
	}
```
**关键断言**:
- assertThatThrownBy(() -> persons.findSqlByName("Adam")).isInstanceOf(IncorrectResultSizeDataAccessException.class);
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