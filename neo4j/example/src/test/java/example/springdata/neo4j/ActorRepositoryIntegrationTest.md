# ActorRepositoryIntegrationTest 测试说明书

## 概述

本测试类验证了 Spring Data Neo4j 的图数据库功能，展示了实体图映射、关系管理以及复杂路径查询。通过 Testcontainers 提供真实的 Neo4j 环境。

## 测试目标

| 目标 | 描述 |
|------|------|
| **图数据保存** | 验证节点和关系的保存 |
| **级联保存** | 验证级联保存关联实体 |
| **关系查询** | 验证通过关系属性的复杂查询 |
| **嵌套结构** | 验证深层次的实体嵌套 |

## 技术栈

- **Spring Data Neo4j**：Neo4j 仓库
- **Neo4j**：图数据库
- **Cypher**：Neo4j 查询语言

## 测试环境配置

```java
@SpringBootTest
class ActorRepositoryIntegrationTest {
    
    private static Neo4jContainer container;
    
    @BeforeAll
    static void stopNeo4j() {
        container = new Neo4jContainer("neo4j:5.26.12");
        container.start();
    }
    
    @DynamicPropertySource
    static void neo4jProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.neo4j.uri", container::getBoltUrl);
        registry.add("spring.neo4j.authentication.username", () -> "neo4j");
        registry.add("spring.neo4j.authentication.password", container::getAdminPassword);
    }
}
```

## 核心测试

### 1. `shouldBeAbleToSaveAndLoadActor()` - 基本保存和加载

```java
@Test
void shouldBeAbleToSaveAndLoadActor() {
    var goblet = new Movie("Harry Potter and the Goblet of Fire");
    
    var daniel = new Actor("Daniel Radcliffe");
    daniel.actedIn(goblet, Collections.singletonList("Harry Potter"));
    
    actorRepository.save(daniel);  // 级联保存 Actor 和 Movie
    
    assertThat(actorRepository.findById(daniel.getId()))
        .hasValueSatisfying(actor -> {
            assertThat(actor.getName()).isEqualTo(daniel.getName());
            assertThat(actor.getRoles()).hasSize(1)
                .satisfies(roles -> 
                    assertThat(roles)
                        .flatExtracting(Roles::getRoles)
                        .hasSize(1)
                        .first()
                        .isEqualTo("Harry Potter")
                );
        });
}
```

**执行流程**：
```
创建 Actor 和 Movie 节点
    ↓
建立 ACTED_IN 关系
    ↓
保存整个图
    ↓
查询并验证结构
```

### 2. `shouldBeAbleToHandleNestedProperties()` - 嵌套属性处理

```java
@Test
void shouldBeAbleToHandleNestedProperties() {
    var theParentTrap = new Movie("The Parent Trap");
    var iKnowWhoKilledMe = new Movie("I Know Who Killed Me");
    
    var lindsayLohan = new Actor("Lindsay Lohan");
    
    // 一个演员演多部电影，每部电影多个角色
    lindsayLohan.actedIn(theParentTrap, 
        Arrays.asList("Hallie Parker", "Annie James"));
    lindsayLohan.actedIn(iKnowWhoKilledMe, 
        Arrays.asList("Aubrey Fleming", "Dakota Moss"));
    actorRepository.save(lindsayLohan);
    
    var nealMcDonough = new Actor("Neal McDonough");
    nealMcDonough.actedIn(iKnowWhoKilledMe, 
        Collections.singletonList("Daniel Fleming"));
    actorRepository.save(nealMcDonough);
    
    // 复杂查询：通过电影标题找到所有演员
    assertThat(actorRepository.findAllByRolesMovieTitle(
        iKnowWhoKilledMe.getTitle()
    )).hasSize(2)
        .satisfies(actors -> 
            assertThat(actors)
                .extracting(Actor::getName)
                .contains(lindsayLohan.getName(), nealMcDonough.getName())
        )
        .allSatisfy(actor -> {
            if (actor.getName().equals(nealMcDonough.getName())) {
                assertThat(actor.getRoles())
                    .allSatisfy((r) -> 
                        assertThat(r.getRoles())
                            .containsOnly("Daniel Fleming")
                    );
            } else if (actor.getName().equals(lindsayLohan.getName())) {
                assertThat(actor.getRoles())
                    .allSatisfy((r) -> 
                        assertThat(r.getRoles())
                            .containsOnly("Aubrey Fleming", "Dakota Moss")
                    );
            }
        });
}
```

**图结构**：
```
Actor(Lindsay) -ACTED_IN-> Movie(Parent Trap)
    |                       └─ roles: [Hallie, Annie]
    └─ ACTED_IN -> Movie(I Know)
                   └─ roles: [Aubrey, Dakota]

Actor(Neal) -ACTED_IN-> Movie(I Know)
    └─ roles: [Daniel]
```

## 实体结构

### Actor 实体

```java
@Node("Actor")
public class Actor {
    @Id
    private Long id;
    
    private String name;
    
    @Relationship(type = "ACTED_IN", direction = Direction.OUTGOING)
    private Set<Roles> roles = new HashSet<>();
    
    public void actedIn(Movie movie, List<String> roleList) {
        roles.add(new Roles(movie, roleList));
    }
}
```

### Movie 实体

```java
@Node("Movie")
public class Movie {
    @Id
    private Long id;
    
    private String title;
}
```

### Roles 关系

```java
@RelationshipProperties
public class Roles {
    @TargetNode
    private Movie movie;
    
    private List<String> roles;
}
```

## Neo4j 特性

### 节点（Node）

```
(:Actor {name: "Daniel Radcliffe"})
(:Movie {title: "Harry Potter and the Goblet of Fire"})
```

### 关系（Relationship）

```
(actor)-[ACTED_IN {roles: ["Harry Potter"]}]->(movie)
```

### 查询方法

```java
public interface ActorRepository extends Neo4jRepository<Actor, Long> {
    List<Actor> findAllByRolesMovieTitle(String movieTitle);
}
```

**Cypher 等价查询**：
```cypher
MATCH (a:Actor)-[r:ACTED_IN]->(m:Movie)
WHERE m.title = $movieTitle
RETURN a
```

## 关键概念

| 概念 | 说明 |
|------|------|
| **节点** | 图数据库中的实体 |
| **关系** | 连接两个节点的边 |
| **路径** | 一系列连接的节点和关系 |
| **属性** | 节点或关系上的数据 |

## 图遍历

```
查询：找出电影 "I Know Who Killed Me" 的所有演员及其角色

遍历步骤：
1. 定位电影节点
2. 找出所有指向它的 ACTED_IN 关系
3. 获取关系对端的演员节点
4. 提取关系上的 roles 属性
```

## 执行环境

- **数据库**：Neo4j 5.26.12（Testcontainers）
- **协议**：Bolt
- **认证**：用户名/密码

## 与关系数据库对比

| 特性 | 关系 | 图 |
|------|------|-----|
| 多对多 | 需要关联表 | 直接关系 |
| 深层关系 | 多次 JOIN | 直接遍历 |
| 路径查询 | 复杂 | 简洁 |
| 推荐引擎 | 困难 | 高效 |

## 要点总结

- Neo4j 天然适合关系复杂的数据
- 级联保存简化了图数据的操作
- 关系可以有属性（如演员的角色列表）
- 复杂的路径查询相比SQL更简洁
- 图的导航效率比关系数据库高
