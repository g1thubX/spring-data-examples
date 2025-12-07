# `jdbc/howto/idgeneration/src/test/java/example/springdata/jdbc/howto/idgeneration` 测试教程总览

## 目录内测试类一览

1. `IdGenerationApplicationTests` - 文件 `IdGenerationApplicationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## IdGenerationApplicationTests 教程
- **包路径**: `example.springdata.jdbc.howto.idgeneration`
- **文件**: `IdGenerationApplicationTests.java`
- **技术栈**: AssertJ, JDBC, JUnit 5
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `saveWithNewIdFromDb` | 针对 `saveWithNewIdFromDb` 的业务验证 |
| 2 | `cantSaveNewAggregateWithPresetId` | 针对 `cantSaveNewAggregateWithPresetId` 的业务验证 |
| 3 | `insertNewAggregateWithPresetIdUsingTemplate` | 针对 `insertNewAggregateWithPresetIdUsingTemplate` 的业务验证 |
| 4 | `idByCallBack` | 针对 `idByCallBack` 的业务验证 |
| 5 | `determineIsNewPerVersion` | 针对 `determineIsNewPerVersion` 的业务验证 |
| 6 | `determineIsNewPerPersistable` | 针对 `determineIsNewPerPersistable` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JDBC**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
### 测试方法详解
#### 测试方法 `saveWithNewIdFromDb`
**核心目的**:
- 数据保存
- 断言校验
**完整代码**:
```java
	void saveWithNewIdFromDb() {

		Minion before = new Minion("Bob");
		assertThat(before.id).isNull();

		Minion after = minions.save(before);

		assertThat(after.id).isNotNull();
	}
```
**关键断言**:
- assertThat(before.id).isNull();
- assertThat(after.id).isNotNull();
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `cantSaveNewAggregateWithPresetId`
**核心目的**:
- 数据保存
- 数据更新
- 断言校验
**完整代码**:
```java
	void cantSaveNewAggregateWithPresetId() {

		Minion before = new Minion("Stuart");
		before.id = 42L;

		// We can't save this because Spring Data JDBC thinks it has to do an update.
		assertThatThrownBy(() -> minions.save(before)).isInstanceOf(IncorrectUpdateSemanticsDataAccessException.class);
	}
```
**关键断言**:
- assertThatThrownBy(() -> minions.save(before)).isInstanceOf(IncorrectUpdateSemanticsDataAccessException.class);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
4. 检查保存前后的实体状态，确认ID写入等情况
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `insertNewAggregateWithPresetIdUsingTemplate`
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void insertNewAggregateWithPresetIdUsingTemplate() {

		Minion before = new Minion("Stuart");
		before.id = 42L;

		template.insert(before);

		Minion reloaded = minions.findById(42L).get();
		assertThat(reloaded.name).isEqualTo("Stuart");
	}
```
**关键断言**:
- assertThat(reloaded.name).isEqualTo("Stuart");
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

#### 测试方法 `idByCallBack`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void idByCallBack() {

		StringIdMinion before = new StringIdMinion("Kevin");

		stringions.save(before);

		assertThat(before.id).isNotNull();

		StringIdMinion reloaded = stringions.findById(before.id).get();
		assertThat(reloaded.name).isEqualTo("Kevin");
	}
```
**关键断言**:
- assertThat(before.id).isNotNull();
- assertThat(reloaded.name).isEqualTo("Kevin");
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

#### 测试方法 `determineIsNewPerVersion`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void determineIsNewPerVersion() {

		VersionedMinion before = new VersionedMinion(23L, "Bob");

		assertThat(before.id).isNotNull();

		versionedMinions.save(before);

		// It's saved!
		VersionedMinion reloaded = versionedMinions.findById(before.id).get();
		assertThat(reloaded.name).isEqualTo("Bob");
	}
```
**关键断言**:
- assertThat(before.id).isNotNull();
- assertThat(reloaded.name).isEqualTo("Bob");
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

#### 测试方法 `determineIsNewPerPersistable`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void determineIsNewPerPersistable() {

		PersistableMinion before = new PersistableMinion(23L, "Dave");

		persistableMinions.save(before);

		// It's saved!
		PersistableMinion reloaded = persistableMinions.findById(before.id).get();
		assertThat(reloaded.name).isEqualTo("Dave");
	}
```
**关键断言**:
- assertThat(reloaded.name).isEqualTo("Dave");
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