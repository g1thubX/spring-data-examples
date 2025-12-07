# `mongodb/aggregation/src/test/java/example/springdata/mongodb/aggregation` 测试教程总览

## 目录内测试类一览

1. `OrderRepositoryIntegrationTests` - 文件 `OrderRepositoryIntegrationTests.java`
2. `SpringBooksIntegrationTests` - 文件 `SpringBooksIntegrationTests.java`

## 快速上手指南
1. 使用 IDEA / VS Code 打开该模块，确保依赖下载完成
2. 在测试类右键选择 `Run Tests` 或 `Debug Tests`
3. 如依赖容器（Testcontainers），需本地安装 Docker 并保持运行
4. 推荐遵循 AAA（Arrange-Act-Assert）模式理清测试逻辑

---
## OrderRepositoryIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.aggregation`
- **文件**: `OrderRepositoryIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Spring Boot, Testcontainers
### 类注释
```
/**
* Integration tests for {@link OrderRepository}.
*
* @author Thomas Darimont
* @author Oliver Gierke
* @author Christoph Strobl
* @author Divya Srivastava
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `createsInvoiceViaProgrammaticAggregation` | 针对 `createsInvoiceViaProgrammaticAggregation` 的业务验证 |
| 2 | `createsInvoiceViaDeclarativeAggregation` | 针对 `createsInvoiceViaDeclarativeAggregation` 的业务验证 |
| 3 | `declarativeAggregationWithSort` | 针对 `declarativeAggregationWithSort` 的业务验证 |
| 4 | `multiStageDeclarativeAggregation` | 针对 `multiStageDeclarativeAggregation` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `createsInvoiceViaProgrammaticAggregation`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void createsInvoiceViaProgrammaticAggregation() {

		var order = new Order("c42", new Date()).//
				addItem(product1).addItem(product2).addItem(product3);
		order = repository.save(order);

		var invoice = repository.getInvoiceFor(order);

		assertThat(invoice).isNotNull();
		assertThat(invoice.orderId()).isEqualTo(order.getId());
		assertThat(invoice.netAmount()).isCloseTo(8.3D, offset(0.00001));
		assertThat(invoice.taxAmount()).isCloseTo(1.577D, offset(0.00001));
		assertThat(invoice.totalAmount()).isCloseTo(9.877, offset(0.00001));
	}
```
**关键断言**:
- assertThat(invoice).isNotNull();
- assertThat(invoice.orderId()).isEqualTo(order.getId());
- assertThat(invoice.netAmount()).isCloseTo(8.3D, offset(0.00001));
- assertThat(invoice.taxAmount()).isCloseTo(1.577D, offset(0.00001));
- assertThat(invoice.totalAmount()).isCloseTo(9.877, offset(0.00001));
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

#### 测试方法 `createsInvoiceViaDeclarativeAggregation`
**核心目的**:
- 数据保存
- 数据查询
- 断言校验
**完整代码**:
```java
	void createsInvoiceViaDeclarativeAggregation() {

		var order = new Order("c42", new Date()).//
				addItem(product1).addItem(product2).addItem(product3);
		order = repository.save(order);

		var invoice = repository.aggregateInvoiceForOrder(order.getId());

		assertThat(invoice).isNotNull();
		assertThat(invoice.orderId()).isEqualTo(order.getId());
		assertThat(invoice.netAmount()).isCloseTo(8.3D, offset(0.00001));
		assertThat(invoice.taxAmount()).isCloseTo(1.577D, offset(0.00001));
		assertThat(invoice.totalAmount()).isCloseTo(9.877, offset(0.00001));
	}
```
**关键断言**:
- assertThat(invoice).isNotNull();
- assertThat(invoice.orderId()).isEqualTo(order.getId());
- assertThat(invoice.netAmount()).isCloseTo(8.3D, offset(0.00001));
- assertThat(invoice.taxAmount()).isCloseTo(1.577D, offset(0.00001));
- assertThat(invoice.totalAmount()).isCloseTo(9.877, offset(0.00001));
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

#### 测试方法 `declarativeAggregationWithSort`
**核心目的**:
- 排序
- 数据保存
- 断言校验
**完整代码**:
```java
	void declarativeAggregationWithSort() {

		repository.save(new Order("c42", new Date()).addItem(product1));
		repository.save(new Order("c42", new Date()).addItem(product2));
		repository.save(new Order("c42", new Date()).addItem(product3));

		repository.save(new Order("b12", new Date()).addItem(product1));
		repository.save(new Order("b12", new Date()).addItem(product1));

		assertThat(repository.totalOrdersPerCustomer(Sort.by(Sort.Order.desc("total")))) //
				.containsExactly( //
						new OrdersPerCustomer("c42", 3L), new OrdersPerCustomer("b12", 2L) //
				);
	}
```
**关键断言**:
- assertThat(repository.totalOrdersPerCustomer(Sort.by(Sort.Order.desc("total")))) //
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

#### 测试方法 `multiStageDeclarativeAggregation`
**核心目的**:
- 数据保存
- 断言校验
**完整代码**:
```java
	void multiStageDeclarativeAggregation() {

		repository.save(new Order("c42", new Date()).addItem(product1));
		repository.save(new Order("c42", new Date()).addItem(product2));
		repository.save(new Order("c42", new Date()).addItem(product3));

		repository.save(new Order("b12", new Date()).addItem(product1));
		repository.save(new Order("b12", new Date()).addItem(product1));

		assertThat(repository.totalOrdersForCustomer("c42")).isEqualTo(3);
	}
```
**关键断言**:
- assertThat(repository.totalOrdersForCustomer("c42")).isEqualTo(3);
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


---

## SpringBooksIntegrationTests 教程
- **包路径**: `example.springdata.mongodb.aggregation`
- **文件**: `SpringBooksIntegrationTests.java`
- **技术栈**: AssertJ, JUnit 5, MongoDB, Spring Boot, Testcontainers
### 类注释
```
/**
* Examples for Spring Books using the MongoDB Aggregation Framework. Data originates from Google's Book search.
*
* @author Mark Paluch
* @author Oliver Gierke
* @see <a href=
*      "https://www.googleapis.com/books/v1/volumes?q=intitle:spring+framework">https://www.googleapis.com/books/v1/volumes?q=intitle:spring+framework</a>
* @see <a href="/books.json>books.json</a>
*/
```
### 测试意图速览
| 序号 | 测试方法 | 目标 |
| ---- | -------- | ---- |
| 1 | `shouldRetrieveOrderedBookTitles` | 针对 `shouldRetrieveOrderedBookTitles` 的业务验证 |
| 2 | `shouldRetrieveBooksPerPublisher` | 针对 `shouldRetrieveBooksPerPublisher` 的业务验证 |
| 3 | `shouldRetrieveBooksPerPublisherWithTitles` | 针对 `shouldRetrieveBooksPerPublisherWithTitles` 的业务验证 |
| 4 | `shouldRetrieveDataRelatedBooks` | 针对 `shouldRetrieveDataRelatedBooks` 的业务验证 |
| 5 | `shouldRetrievePagesPerAuthor` | 针对 `shouldRetrievePagesPerAuthor` 的业务验证 |
| 6 | `shouldCategorizeBooksInBuckets` | 针对 `shouldCategorizeBooksInBuckets` 的业务验证 |
| 7 | `shouldCategorizeInMultipleFacetsByPriceAndAuthor` | 针对 `shouldCategorizeInMultipleFacetsByPriceAndAuthor` 的业务验证 |
### 技术点拆解
- **AssertJ**: 提供可读性更强的链式断言
- **JUnit 5**: 通过 `@Test`, `@BeforeEach` 组织测试生命周期
- **MongoDB**: 针对该技术的核心用法与断言
- **Spring Boot**: 使用 `@SpringBootTest` 启动完整上下文，确保与生产环境一致
- **Testcontainers**: 借助容器获得与真实数据库一致的环境
### 测试方法详解
#### 测试方法 `shouldRetrieveOrderedBookTitles`
**官方注释**:
```
/**
* Project Book titles.
*/
```
**核心目的**:
- 排序
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldRetrieveOrderedBookTitles() {

		record BookTitle(String title) {
		}

		var aggregation = newAggregation( //
				sort(Direction.ASC, "volumeInfo.title"), //
				project().and("volumeInfo.title").as("title"));

		var result = operations.aggregate(aggregation, "books", BookTitle.class);

		assertThat(result.getMappedResults())//
				.extracting("title")//
				.containsSequence("Aprende a Desarrollar con Spring Framework", "Beginning Spring", "Beginning Spring 2");
	}
```
**关键断言**:
- assertThat(result.getMappedResults())//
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

#### 测试方法 `shouldRetrieveBooksPerPublisher`
**官方注释**:
```
/**
* Get number of books that were published by the particular publisher.
*/
```
**核心目的**:
- 排序
- 断言校验
**完整代码**:
```java
	void shouldRetrieveBooksPerPublisher() {

		var aggregation = newAggregation( //
				group("volumeInfo.publisher") //
						.count().as("count"), //
				sort(Direction.DESC, "count"), //
				project("count").and("_id").as("publisher"));

		var result = operations.aggregate(aggregation, "books", BooksPerPublisher.class);

		assertThat(result).hasSize(27);
		assertThat(result).extracting("publisher").containsSequence("Apress", "Packt Publishing Ltd");
		assertThat(result).extracting("count").containsSequence(26, 22, 11);
	}
```
**关键断言**:
- assertThat(result).hasSize(27);
- assertThat(result).extracting("publisher").containsSequence("Apress", "Packt Publishing Ltd");
- assertThat(result).extracting("count").containsSequence(26, 22, 11);
**调试步骤**:
1. 在方法第一行设置断点
2. 以调试模式运行该测试
3. 观察准备数据（Arrange）、执行操作（Act）、断言结果（Assert）
6. 逐条验证断言期望值与实际值
**排查建议**:
- 确认测试数据初始化是否正确
- 若出现 LazyInitializationException，检查事务或会话范围
- 如遇连接问题，确认数据库/Testcontainer 已启动
- 断言失败时，通过调试器查看实际值

#### 测试方法 `shouldRetrieveBooksPerPublisherWithTitles`
**官方注释**:
```
/**
* Get number of books that were published by the particular publisher with their titles.
*/
```
**核心目的**:
- 排序
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldRetrieveBooksPerPublisherWithTitles() {

		var aggregation = newAggregation( //
				group("volumeInfo.publisher") //
						.count().as("count") //
						.addToSet("volumeInfo.title").as("titles"), //
				sort(Direction.DESC, "count"), //
				project("count", "titles").and("_id").as("publisher"));

		var result = operations.aggregate(aggregation, "books", BooksPerPublisher.class);

		var booksPerPublisher = result.getMappedResults().get(0);

		assertThat(booksPerPublisher.publisher()).isEqualTo("Apress");
		assertThat(booksPerPublisher.count()).isEqualTo(26);
		assertThat(booksPerPublisher.titles()).contains("Expert Spring MVC and Web Flow", "Pro Spring Boot");
	}
```
**关键断言**:
- assertThat(booksPerPublisher.publisher()).isEqualTo("Apress");
- assertThat(booksPerPublisher.count()).isEqualTo(26);
- assertThat(booksPerPublisher.titles()).contains("Expert Spring MVC and Web Flow", "Pro Spring Boot");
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

#### 测试方法 `shouldRetrieveDataRelatedBooks`
**官方注释**:
```
/**
* Filter for Data-related books in their title and output the title and authors.
*/
```
**核心目的**:
- 排序
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldRetrieveDataRelatedBooks() {

		var aggregation = newAggregation( //
				match(Criteria.where("volumeInfo.title").regex("data", "i")), //
				replaceRoot("volumeInfo"), //
				project("title", "authors"), //
				sort(Direction.ASC, "title"));

		var result = operations.aggregate(aggregation, "books", BookAndAuthors.class);

		var bookAndAuthors = result.getMappedResults().get(1);

		assertThat(bookAndAuthors.title()).isEqualTo("Spring Data");
		assertThat(bookAndAuthors.authors()).contains("Mark Pollack", "Oliver Gierke", "Thomas Risberg", "Jon Brisbin",
				"Michael Hunger");
	}
```
**关键断言**:
- assertThat(bookAndAuthors.title()).isEqualTo("Spring Data");
- assertThat(bookAndAuthors.authors()).contains("Mark Pollack", "Oliver Gierke", "Thomas Risberg", "Jon Brisbin",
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

#### 测试方法 `shouldRetrievePagesPerAuthor`
**官方注释**:
```
/**
* Retrieve the number of pages per author (and divide the number of pages by the number of authors).
*/
```
**核心目的**:
- 分页/切片查询
- 排序
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldRetrievePagesPerAuthor() {

		record PagesPerAuthor(@Id String author, int totalPageCount, int approxWritten) {
		}

		var aggregation = newAggregation( //
				match(Criteria.where("volumeInfo.authors").exists(true)), //
				replaceRoot("volumeInfo"), //
				project("authors", "pageCount") //
						.and(ArithmeticOperators.valueOf("pageCount") //
								.divideBy(ArrayOperators.arrayOf("authors").length()))
						.as("pagesPerAuthor"),
				unwind("authors"), //
				group("authors") //
						.sum("pageCount").as("totalPageCount") //
						.sum("pagesPerAuthor").as("approxWritten"), //
				sort(Direction.DESC, "totalPageCount"));

		var result = operations.aggregate(aggregation, "books", PagesPerAuthor.class);

		var pagesPerAuthor = result.getMappedResults().get(0);

		assertThat(pagesPerAuthor.author()).isEqualTo("Josh Long");
		assertThat(pagesPerAuthor.totalPageCount()).isEqualTo(1892);
		assertThat(pagesPerAuthor.approxWritten()).isEqualTo(573);
	}
```
**关键断言**:
- assertThat(pagesPerAuthor.author()).isEqualTo("Josh Long");
- assertThat(pagesPerAuthor.totalPageCount()).isEqualTo(1892);
- assertThat(pagesPerAuthor.approxWritten()).isEqualTo(573);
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

#### 测试方法 `shouldCategorizeBooksInBuckets`
**官方注释**:
```
/**
* Categorize books by their page count into buckets.
*/
```
**核心目的**:
- 分页/切片查询
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldCategorizeBooksInBuckets() {

		var aggregation = newAggregation( //
				replaceRoot("volumeInfo"), //
				match(Criteria.where("pageCount").exists(true)),
				bucketAuto("pageCount", 10) //
						.withGranularity(Granularities.SERIES_1_2_5) //
						.andOutput("title").push().as("titles") //
						.andOutput("titles").count().as("count"));

		var result = operations.aggregate(aggregation, "books", BookFacetPerPage.class);

		var mappedResults = result.getMappedResults();

		var facet_20_to_100_pages = mappedResults.get(0);
		assertThat(facet_20_to_100_pages.id().min()).isEqualTo(20);
		assertThat(facet_20_to_100_pages.id().max()).isEqualTo(100);
		assertThat(facet_20_to_100_pages.count()).isEqualTo(12);

		var facet_100_to_500_pages = mappedResults.get(1);
		assertThat(facet_100_to_500_pages.id().min()).isEqualTo(100);
		assertThat(facet_100_to_500_pages.id().max()).isEqualTo(500);
		assertThat(facet_100_to_500_pages.count()).isEqualTo(63);
		assertThat(facet_100_to_500_pages.titles()).contains("Spring Data");
	}
```
**关键断言**:
- assertThat(facet_20_to_100_pages.id().min()).isEqualTo(20);
- assertThat(facet_20_to_100_pages.id().max()).isEqualTo(100);
- assertThat(facet_20_to_100_pages.count()).isEqualTo(12);
- assertThat(facet_100_to_500_pages.id().min()).isEqualTo(100);
- assertThat(facet_100_to_500_pages.id().max()).isEqualTo(500);
- assertThat(facet_100_to_500_pages.count()).isEqualTo(63);
- assertThat(facet_100_to_500_pages.titles()).contains("Spring Data");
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

#### 测试方法 `shouldCategorizeInMultipleFacetsByPriceAndAuthor`
**官方注释**:
```
/**
* Run a multi-faceted aggregation to get buckets by price (1-10, 10-50, 50-100 EURO) and by the first letter of the
* author name.
*/
```
**核心目的**:
- 数据查询
- 断言校验
**完整代码**:
```java
	void shouldCategorizeInMultipleFacetsByPriceAndAuthor() {

		var aggregation = newAggregation( //
				match(Criteria.where("volumeInfo.authors").exists(true).and("volumeInfo.publisher").exists(true)),
				facet() //
						.and(match(Criteria.where("saleInfo.listPrice").exists(true)), //
								replaceRoot("saleInfo"), //
								bucket("listPrice.amount") //
										.withBoundaries(1, 10, 50, 100))
						.as("prices") //

						.and(unwind("volumeInfo.authors"), //
								replaceRoot("volumeInfo"), //
								match(Criteria.where("authors").not().size(0)), //
								project() //
										.andExpression("substrCP(authors, 0, 1)").as("startsWith") //
										.and("authors").as("author"), //
								bucketAuto("startsWith", 10) //
										.andOutput("author").push().as("authors") //
						).as("authors"));

		var result = operations.aggregate(aggregation, "books", Document.class);

		var uniqueMappedResult = result.getUniqueMappedResult();

		assertThat((List<Object>) uniqueMappedResult.get("prices")).hasSize(3);
		assertThat((List<Object>) uniqueMappedResult.get("authors")).hasSize(8);
	}
```
**关键断言**:
- assertThat((List<Object>) uniqueMappedResult.get("prices")).hasSize(3);
- assertThat((List<Object>) uniqueMappedResult.get("authors")).hasSize(8);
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
*共收录 2 个测试类，建议逐个练习以掌握对应技术点*