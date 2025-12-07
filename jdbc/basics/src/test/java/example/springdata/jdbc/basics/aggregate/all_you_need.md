# `jdbc/basics/src/test/java/example/springdata/jdbc/basics/aggregate` 测试教程总览

## 目录内测试类一览

1. `AggregateTests` - 文件 `AggregateTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## AggregateTests 教程
- **包路径**: `example.springdata.jdbc.basics.aggregate`
- **文件**: `AggregateTests.java`
- **技术栈**: AssertJ, JDBC, JUnit 5, Spring Boot
### 类注释
```
/**
* Demonstrates various possibilities to customize the behavior of a repository.
*
* @author Jens Schauder
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `exerciseSomewhatComplexEntity` | 针对 `exerciseSomewhatComplexEntity` 的业务验证 |
| 2 | `customQueries` | 针对 `customQueries` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JDBC**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
### 测试方法详解
#### 测试方法 `exerciseSomewhatComplexEntity`
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
**完整代码**:
```java
	void exerciseSomewhatComplexEntity() {

		var smallCar = createLegoSet("Small Car 01", 5, 12);
		smallCar.setManual(new Manual("Just put all the pieces together in the right order", "Jens Schauder"));
		smallCar.addModel("suv", "SUV with sliding doors.");
		smallCar.addModel("roadster", "Slick red roadster.");

		repository.save(smallCar);
		var legoSets = repository.findAll();
		Output.list(legoSets, "Original LegoSet");
		checkLegoSets(legoSets, "Just put all the pieces together in the right order", 2);

		smallCar.getManual().setText("Just make it so it looks like a car.");
		smallCar.addModel("pickup", "A pickup truck with some tools in the back.");

		repository.save(smallCar);
		legoSets = repository.findAll();
		Output.list(legoSets, "Updated");
		checkLegoSets(legoSets, "Just make it so it looks like a car.", 3);

		smallCar.setManual(new Manual("One last attempt: Just build a car! Ok?", "Jens Schauder"));

		repository.save(smallCar);
		legoSets = repository.findAll();
		Output.list(legoSets, "Manual replaced");
		checkLegoSets(legoSets, "One last attempt: Just build a car! Ok?", 3);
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

#### 测试方法 `customQueries`
**核心目的**:
- 数据保存
- 数据更新
- 数据查询
- 断言校验
**完整代码**:
```java
	void customQueries() {

		var smallCarsSetName = "Small Car - 01";
		var smallCars = createLegoSet(smallCarsSetName, 5, 10);
		smallCars.setManual(new Manual("Just put all the pieces together in the right order", "Jens Schauder"));

		smallCars.addModel("SUV", "SUV with sliding doors.");
		smallCars.addModel("roadster", "Slick red roadster.");

		var f1Racer = createLegoSet("F1 Racer", 6, 15);
		f1Racer.setManual(new Manual("Build a helicopter or a plane", "M. Shoemaker"));
		f1Racer.addModel("F1 Ferrari 2018", "A very fast red car.");

		var constructionVehicles = createLegoSet("Construction Vehicles", 3, 6);
		constructionVehicles.setManual(
				new Manual("Build a Road Roler, a Mobile Crane, a Tracked Dumper, or a Backhoe Loader ", "Bob the Builder"));

		constructionVehicles.addModel("scoop", "A backhoe loader");
		constructionVehicles.addModel("Muck", "Muck is a continuous tracked dump truck with an added bulldozer blade");
		constructionVehicles.addModel("lofty", "A mobile crane");
		constructionVehicles.addModel("roley",
				"A road roller that loves to make up songs and frequently spins his eyes when he is excited.");

		repository.saveAll(Arrays.asList(smallCars, f1Racer, constructionVehicles));

		var report = repository.reportModelForAge(6);
		Output.list(report, "Model Report");

		assertThat(report).hasSize(7)
				.allMatch(m -> m.description() != null && m.modelName() != null && m.setName() != null);

		var updated = repository.lowerCaseMapKeys();
		// SUV, F1 Ferrari 2018 and Muck get updated
		assertThat(updated).isEqualTo(3);

		var legoSetsByName = repository.findByName(smallCarsSetName);
		assertThat(legoSetsByName).hasSize(1);
	}
```
**关键断言**:
- assertThat(report).hasSize(7)
- assertThat(updated).isEqualTo(3);
- assertThat(legoSetsByName).hasSize(1);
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