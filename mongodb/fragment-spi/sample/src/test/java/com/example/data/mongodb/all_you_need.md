# `mongodb/fragment-spi/sample/src/test/java/com/example/data/mongodb` 测试教程总览

## 目录内测试类一览

1. `MovieRepositoryTests` - 文件 `MovieRepositoryTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## MovieRepositoryTests 教程
- **包路径**: `com.example.data.mongodb`
- **文件**: `MovieRepositoryTests.java`
- **技术栈**: JUnit 5, MongoDB, Spring Boot, Testcontainers
### 类注释
```
/**
* Integration test for MongoDB Atlas Vector Search.
*
* @author Christoph Strobl
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `testVectorSearch` | 针对 `testVectorSearch` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `testVectorSearch`
**核心目的**:
- 流式处理
**完整代码**:
```java
	void testVectorSearch() {

		List<Movie> result = repository.vectorSearch("plot_vector_index", "plot_embedding", List.of(vectors));
		result.stream().map(Objects::toString).forEach(log.atLevel(Level.INFO)::log);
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
*共收录 1 个测试类，建议逐个练习以掌握对应技术点*