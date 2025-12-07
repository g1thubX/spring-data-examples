# `jdbc/howto/selectiveupdate/src/test/java/example/springdata/jdbc/howto/selectiveupdate` 测试教程总览

## 目录内测试类一览

1. `SelectiveUpdateApplicationTests` - 文件 `SelectiveUpdateApplicationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## SelectiveUpdateApplicationTests 教程
- **包路径**: `example.springdata.jdbc.howto.selectiveupdate`
- **文件**: `SelectiveUpdateApplicationTests.java`
- **技术栈**: AssertJ, JDBC, JUnit 5, Spring Transactions
### 类注释
```
/**
* Tests demonstrating various was for partial updates of an aggregate.
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `renameWithReducedView` | 针对 `renameWithReducedView` 的业务验证 |
| 2 | `turnPurpleByDirectUpdate` | 针对 `turnPurpleByDirectUpdate` 的业务验证 |
| 3 | `grantPartyHat` | 针对 `grantPartyHat` 的业务验证 |
| 4 | `cannotGrantPartyHatWhenOutOfSync` | 针对 `cannotGrantPartyHatWhenOutOfSync` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JDBC**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Transactions**: `@Transactional` 保证数据隔离，避免测试互相污染
### 测试方法详解
#### 测试方法 `renameWithReducedView`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void renameWithReducedView() {

		Minion bob = new Minion("Bob").addToy(new Toy("Tiger Duck")).addToy(new Toy("Security blanket"));
		minions.save(bob);

		PlainMinion plainBob = plainMinions.findById(bob.id).orElseThrow();
		plainBob.name = "Bob II.";
		plainMinions.save(plainBob);

		Minion bob2 = minions.findById(bob.id).orElseThrow();

		assertThat(bob2.toys).containsExactly(bob.toys.toArray(new Toy[] {}));
		assertThat(bob2.name).isEqualTo("Bob II.");
		assertThat(bob2.color).isEqualTo(Color.YELLOW);
	}
```
**关键断言**:
- assertThat(bob2.toys).containsExactly(bob.toys.toArray(new Toy[] {}));
- assertThat(bob2.name).isEqualTo("Bob II.");
- assertThat(bob2.color).isEqualTo(Color.YELLOW);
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

#### 测试方法 `turnPurpleByDirectUpdate`
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void turnPurpleByDirectUpdate() {

		Minion bob = new Minion("Bob").addToy(new Toy("Tiger Duck")).addToy(new Toy("Security blanket"));
		minions.save(bob);

		minions.turnPurple(bob.id);

		Minion bob2 = minions.findById(bob.id).orElseThrow();

		assertThat(bob2.toys).containsExactlyElementsOf(bob.toys);
		assertThat(bob2.name).isEqualTo("Bob");
		assertThat(bob2.color).isEqualTo(Color.PURPLE);
	}
```
**关键断言**:
- assertThat(bob2.toys).containsExactlyElementsOf(bob.toys);
- assertThat(bob2.name).isEqualTo("Bob");
- assertThat(bob2.color).isEqualTo(Color.PURPLE);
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

#### 测试方法 `grantPartyHat`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void grantPartyHat() {

		Minion bob = new Minion("Bob").addToy(new Toy("Tiger Duck")).addToy(new Toy("Security blanket"));
		minions.save(bob);

		minions.addPartyHat(bob);

		Minion bob2 = minions.findById(bob.id).orElseThrow();

		assertThat(bob2.toys).extracting("name").containsExactlyInAnyOrder("Tiger Duck", "Security blanket", "Party Hat");
		assertThat(bob2.name).isEqualTo("Bob");
		assertThat(bob2.color).isEqualTo(Color.YELLOW);
		assertThat(bob2.version).isEqualTo(bob.version + 1);

		assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> minions.addPartyHat(bob));
	}
```
**关键断言**:
- assertThat(bob2.toys).extracting("name").containsExactlyInAnyOrder("Tiger Duck", "Security blanket", "Party Hat");
- assertThat(bob2.name).isEqualTo("Bob");
- assertThat(bob2.color).isEqualTo(Color.YELLOW);
- assertThat(bob2.version).isEqualTo(bob.version + 1);
- assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> minions.addPartyHat(bob));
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

#### 测试方法 `cannotGrantPartyHatWhenOutOfSync`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void cannotGrantPartyHatWhenOutOfSync() {

		Minion bob = new Minion("Bob").addToy(new Toy("Tiger Duck")).addToy(new Toy("Security blanket"));
		minions.save(bob);
		minions.turnPurple(bob.id);

		assertThat(bob.color).isEqualTo(Color.YELLOW);
		assertThat(bob.version).isOne();
		assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> minions.addPartyHat(bob));

		Minion bob2 = minions.findById(bob.id).orElseThrow();

		assertThat(bob2.name).isEqualTo("Bob");
		assertThat(bob2.color).isEqualTo(Color.PURPLE);
		assertThat(bob2.version).isEqualTo(bob.version + 1);
		assertThat(bob2.toys).extracting("name").containsExactlyInAnyOrder("Tiger Duck", "Security blanket");
	}
```
**关键断言**:
- assertThat(bob.color).isEqualTo(Color.YELLOW);
- assertThat(bob.version).isOne();
- assertThatExceptionOfType(OptimisticLockingFailureException.class).isThrownBy(() -> minions.addPartyHat(bob));
- assertThat(bob2.name).isEqualTo("Bob");
- assertThat(bob2.color).isEqualTo(Color.PURPLE);
- assertThat(bob2.version).isEqualTo(bob.version + 1);
- assertThat(bob2.toys).extracting("name").containsExactlyInAnyOrder("Tiger Duck", "Security blanket");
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