# `jpa/example/src/test/java/example/springdata/jpa/pagination` 测试教程总览

## 目录内测试类一览

1. `PaginationTests` - 文件 `PaginationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## PaginationTests 教程
- **包路径**: `example.springdata.jpa.pagination`
- **文件**: `PaginationTests.java`
- **技术栈**: AssertJ, JPA, JUnit 5
### 类注释
```
/**
* Show different types of paging styles using {@link Page}, {@link Slice} and {@link Window}.
*
* @author Christoph Strobl
* @author Mark Paluch
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `pageThroughResultsWithSkipAndLimit` | 针对 `pageThroughResultsWithSkipAndLimit` 的业务验证 |
| 2 | `pageThroughResultsWithSpecificationAndProjectionUsingSkipAndLimit` | 针对 `pageThroughResultsWithSpecificationAndProjectionUsingSkipAndLimit` 的业务验证 |
| 3 | `sliceThroughResultsWithSkipAndLimit` | 针对 `sliceThroughResultsWithSkipAndLimit` 的业务验证 |
| 4 | `scrollThroughResultsWithSkipAndLimit` | 针对 `scrollThroughResultsWithSkipAndLimit` 的业务验证 |
| 5 | `scrollThroughResultsUsingWindowIteratorWithSkipAndLimit` | 针对 `scrollThroughResultsUsingWindowIteratorWithSkipAndLimit` 的业务验证 |
| 6 | `scrollThroughResultsWithKeyset` | 针对 `scrollThroughResultsWithKeyset` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JPA**: 针对该技术的核心用法与断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
### 测试方法详解
#### 测试方法 `pageThroughResultsWithSkipAndLimit`
**官方注释**:
```
/**
* Page through the results using an offset/limit approach where the server skips over the number of results specified
* via {@link Pageable#getOffset()}. The {@link Page} return type will run an additional {@literal count} query to
* read the total number of matching rows on each request.
*/
```
**核心目的**:
- 分页/切片查询
- 数据查询
- 断言校验
**完整代码**:
```java
	void pageThroughResultsWithSkipAndLimit() {

		Page<Book> page;
		Pageable pageRequest = PageRequest.of(0, 2);

		do {

			page = books.findByTitleContainsOrderByPublicationDate("the", pageRequest);
			assertThat(page.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);

			pageRequest = page.nextPageable();
		} while (page.hasNext());
	}
```
**关键断言**:
- assertThat(page.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);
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

#### 测试方法 `pageThroughResultsWithSpecificationAndProjectionUsingSkipAndLimit`
**官方注释**:
```
/**
* Page through the results using an offset/limit approach where the server skips over the number of results specified
* via {@link Pageable#getOffset()}. The {@link Page} return type will run an additional {@literal count} query to
* read the total number of matching rows on each request using a book projection.
*/
```
**核心目的**:
- 分页/切片查询
- 排序
- 数据查询
- 断言校验
**完整代码**:
```java
	void pageThroughResultsWithSpecificationAndProjectionUsingSkipAndLimit() {

		Page<BookProjection> page;
		Pageable pageRequest = PageRequest.of(0, 2, Sort.by("publicationDate"));

		do {
			Pageable pageRequestToUse = pageRequest;
			page = books.findBy((from, cb) -> cb.like(from.get("title"), "%the%"),
					it -> it.as(BookProjection.class).page(pageRequestToUse));
			assertThat(page.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);

			pageRequest = page.nextPageable();
		} while (page.hasNext());
	}
```
**关键断言**:
- assertThat(page.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);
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

#### 测试方法 `sliceThroughResultsWithSkipAndLimit`
**官方注释**:
```
/**
* Run through the results using an offset/limit approach where the server skips over the number of results specified
* via {@link Pageable#getOffset()}. No additional {@literal count} query to read the total number of matching rows is
* issued. Still {@link Slice} requests, but does not emit, one row more than specified via {@link Page#getSize()} to
* feed {@link Slice#hasNext()}
*/
```
**核心目的**:
- 分页/切片查询
- 数据查询
- 断言校验
**完整代码**:
```java
	void sliceThroughResultsWithSkipAndLimit() {

		Slice<Book> slice;
		Pageable pageRequest = PageRequest.of(0, 2);

		do {

			slice = books.findBooksByTitleContainsOrderByPublicationDate("the", pageRequest);
			assertThat(slice.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);

			pageRequest = slice.nextPageable();
		} while (slice.hasNext());
	}
```
**关键断言**:
- assertThat(slice.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);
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

#### 测试方法 `scrollThroughResultsWithSkipAndLimit`
**官方注释**:
```
/**
* Scroll through the results using an offset/limit approach where the server skips over the number of results
* specified via {@link OffsetScrollPosition#getOffset()}.
* <p>
* This approach is similar to the {@link #sliceThroughResultsWithSkipAndLimit() slicing one}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void scrollThroughResultsWithSkipAndLimit() {

		Window<Book> window;
		ScrollPosition scrollPosition = ScrollPosition.offset();

		do {

			window = books.findTop2ByTitleContainsOrderByPublicationDate("the", scrollPosition);
			assertThat(window.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);

			scrollPosition = window.positionAt(window.getContent().size() - 1);
		} while (window.hasNext());
	}
```
**关键断言**:
- assertThat(window.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);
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

#### 测试方法 `scrollThroughResultsUsingWindowIteratorWithSkipAndLimit`
**官方注释**:
```
/**
* Scroll through the results using an offset/limit approach where the server skips over the number of results
* specified via {@link OffsetScrollPosition#getOffset()} using {@link WindowIterator}.
* <p>
* This approach is similar to the {@link #sliceThroughResultsWithSkipAndLimit() slicing one}.
*/
```
**核心目的**:
- 数据查询
- 断言校验
- 流式处理
**完整代码**:
```java
	void scrollThroughResultsUsingWindowIteratorWithSkipAndLimit() {

		WindowIterator<Book> iterator = WindowIterator
				.of(scrollPosition -> books.findTop2ByTitleContainsOrderByPublicationDate("the-crazy-book-", scrollPosition))
				.startingAt(ScrollPosition.offset());

		List<Book> allBooks = Streamable.of(() -> iterator).stream().toList();
		assertThat(allBooks).hasSize(50);
	}
```
**关键断言**:
- assertThat(allBooks).hasSize(50);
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

#### 测试方法 `scrollThroughResultsWithKeyset`
**官方注释**:
```
/**
* Scroll through the results using an index based approach where the {@link KeysetScrollPosition#getKeys() keyset}
* keeps track of already seen values to resume scrolling by altering the where clause to only return rows after the
* values contained in the keyset. Set {@literal logging.level.org.hibernate.SQL=debug} to show the modified query in
* the log.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void scrollThroughResultsWithKeyset() {

		Window<Book> window;
		ScrollPosition scrollPosition = ScrollPosition.keyset();
		do {

			window = books.findTop2ByTitleContainsOrderByPublicationDate("the", scrollPosition);
			assertThat(window.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);

			scrollPosition = window.positionAt(window.getContent().size() - 1);
		} while (window.hasNext());
	}
```
**关键断言**:
- assertThat(window.getContent().size()).isGreaterThanOrEqualTo(1).isLessThanOrEqualTo(2);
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