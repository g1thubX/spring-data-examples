# `mongodb/text-search/src/test/java/example/springdata/mongodb/textsearch` 测试教程总览

## 目录内测试类一览

1. `TextSearchRepositoryTests` - 文件 `TextSearchRepositoryTests.java`
2. `TextSearchTemplateTests` - 文件 `TextSearchTemplateTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## TextSearchRepositoryTests 教程
- **包路径**: `example.springdata.mongodb.textsearch`
- **文件**: `TextSearchRepositoryTests.java`
- **技术栈**: JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* Integration tests showing the text search functionality using repositories.
*
* @author Christoph Strobl
* @author Oliver Gierke
* @author Thomas Darimont
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findAllBlogPostsWithRelease` | 针对 `findAllBlogPostsWithRelease` 的业务验证 |
| 2 | `findAllBlogPostsWithReleaseButHeyIDoWantTheEngineeringStuff` | 针对 `findAllBlogPostsWithReleaseButHeyIDoWantTheEngineeringStuff` 的业务验证 |
| 3 | `findAllBlogPostsByPhrase` | 针对 `findAllBlogPostsByPhrase` 的业务验证 |
| 4 | `findAllBlogPostsByPhraseSortByScore` | 针对 `findAllBlogPostsByPhraseSortByScore` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `findAllBlogPostsWithRelease`
**官方注释**:
```
/**
* Show how to do simple matching. <br />
* Note that text search is case-insensitive and will also find entries like {@literal releases}.
*/
```
**核心目的**:
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsWithRelease() {

		var criteria = TextCriteria.forDefaultLanguage().matchingAny("release");
		var blogPosts = repo.findAllBy(criteria);

		printResult(blogPosts, criteria);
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

#### 测试方法 `findAllBlogPostsWithReleaseButHeyIDoWantTheEngineeringStuff`
**官方注释**:
```
/**
* Simple matching using negation.
*/
```
**核心目的**:
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsWithReleaseButHeyIDoWantTheEngineeringStuff() {

		var criteria = TextCriteria.forDefaultLanguage().matchingAny("release").notMatching("engineering");
		var blogPosts = repo.findAllBy(criteria);

		printResult(blogPosts, criteria);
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

#### 测试方法 `findAllBlogPostsByPhrase`
**官方注释**:
```
/**
* Phrase matching looks for the whole phrase as one.
*/
```
**核心目的**:
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsByPhrase() {

		var criteria = TextCriteria.forDefaultLanguage().matchingPhrase("release candidate");
		var blogPosts = repo.findAllBy(criteria);

		printResult(blogPosts, criteria);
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

#### 测试方法 `findAllBlogPostsByPhraseSortByScore`
**官方注释**:
```
/**
* Sort by relevance relying on the value marked with {@link TextScore}.
*/
```
**核心目的**:
- 排序
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsByPhraseSortByScore() {

		var criteria = TextCriteria.forDefaultLanguage().matchingPhrase("release candidate");
		var blogPosts = repo.findAllByOrderByScoreDesc(criteria);

		printResult(blogPosts, criteria);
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

## TextSearchTemplateTests 教程
- **包路径**: `example.springdata.mongodb.textsearch`
- **文件**: `TextSearchTemplateTests.java`
- **技术栈**: JUnit 5, MongoDB, Testcontainers
### 类注释
```
/**
* @author Christoph Strobl
* @author Thomas Darimont
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `findAllBlogPostsWithRelease` | 针对 `findAllBlogPostsWithRelease` 的业务验证 |
| 2 | `findAllBlogPostsByPhraseSortByScore` | 针对 `findAllBlogPostsByPhraseSortByScore` 的业务验证 |
### 技术点拆解
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `findAllBlogPostsWithRelease`
**官方注释**:
```
/**
* Show how to do simple matching. Note that text search is case-insensitive and will also find entries like
* {@literal releases}.
*/
```
**核心目的**:
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsWithRelease() {

		var criteria = TextCriteria.forDefaultLanguage().matchingAny("release");
		var blogPosts = operations.find(query(criteria), BlogPost.class);

		printResult(blogPosts, criteria);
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

#### 测试方法 `findAllBlogPostsByPhraseSortByScore`
**官方注释**:
```
/**
* Sort by relevance relying on the value marked with {@link org.springframework.data.mongodb.core.mapping.TextScore}.
*/
```
**核心目的**:
- 排序
- 数据查询
**完整代码**:
```java
	void findAllBlogPostsByPhraseSortByScore() {

		var criteria = TextCriteria.forDefaultLanguage().matchingPhrase("release");

		var query = new TextQuery(criteria);
		query.setScoreFieldName("score");
		query.sortByScore();

		var blogPosts = operations.find(query, BlogPost.class);

		printResult(blogPosts, criteria);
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
*共收录 2 个测试类，建议逐个练习以掌握对应技术点*