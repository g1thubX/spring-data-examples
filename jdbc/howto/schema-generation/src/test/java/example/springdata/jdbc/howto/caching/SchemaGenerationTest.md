# SchemaGenerationTest 测试说明书

## 概述

本测试类展示了 Spring Data JDBC 的模式生成（Schema Generation）功能，通过 Liquibase 的变更集生成器自动从 Java 实体生成数据库模式定义。它验证了三种不同的使用场景：基础代码生成、与现有模式比对、以及自定义类型映射。

## 测试目标

| 目标 | 描述 |
|------|------|
| **基础生成** | 验证从 Java 实体自动生成 Liquibase 变更集 |
| **模式差异检测** | 验证与现有数据库 schema 的差异识别能力 |
| **类型映射自定义** | 验证自定义 SQL 类型映射的功能 |
| **注解驱动映射** | 验证基于注解的类型映射规则 |

## 技术栈

### 核心框架
- **Spring Data JDBC**：关系数据库抽象
- **Spring Data Relational**：关系映射上下文
- **Liquibase**：数据库版本控制工具
- **HSQL Database**：测试用数据库
- **Schema Generation API**：自动 schema 生成

### 主要依赖

| 库 | 作用 |
|----|------|
| `RelationalMappingContext` | JDBC 映射上下文，包含实体元数据 |
| `LiquibaseChangeSetWriter` | Liquibase 变更集生成器 |
| `DefaultSqlTypeMapping` | 默认 SQL 类型映射器 |
| `SqlTypeMapping` | 自定义类型映射接口 |

## 测试类结构

### 资源注入

```java
@Autowired RelationalMappingContext context;  // 映射上下文，包含实体信息
@Autowired DataSource ds;                     // 数据源，用于数据库访问
```

### 前置准备

所有测试方法使用 `@DataJdbcTest` 注解，自动配置：
- 内存数据库（HSQL）
- 必要的 Spring Data JDBC beans
- 事务管理

## 核心测试用例

### 1. `minimumExample()` - 基础代码生成示例

**测试目标**：演示如何从 Java 实体生成 Liquibase 变更集文件

**操作步骤**：
```java
void minimumExample() throws IOException {
    // 1. 删除旧的变更集文件（如果存在）
    new File("cs-minimum.yaml").delete();
    
    // 2. 配置映射上下文，只包含 Minion 实体
    context.setInitialEntitySet(Collections.singleton(Minion.class));
    
    // 3. 创建 Liquibase 变更集生成器
    LiquibaseChangeSetWriter writer = new LiquibaseChangeSetWriter(context);
    
    // 4. 生成变更集文件
    writer.writeChangeSet(new FileSystemResource("cs-minimum.yaml"));
}
```

**生成的变更集示例**：
```yaml
databaseChangeLog:
  - changeSet:
      id: "1"
      author: "auto"
      changes:
        - createTable:
            tableName: minion
            columns:
              - column:
                  name: id
                  type: INTEGER
                  constraints:
                    primaryKey: true
              - column:
                  name: special
                  type: VARCHAR(255)
```

**关键点**：
- 使用 `setInitialEntitySet()` 指定要生成的实体
- `writeChangeSet()` 生成 YAML 格式的变更集
- 自动识别主键、字段类型

---

### 2. `diffing()` - 与现有 Schema 比对

**测试目标**：验证生成变更集时与现有数据库 schema 的差异检测

**操作步骤**：
```java
void diffing() {
    // 1. 清理旧文件
    new File("cs-diff.yaml").delete();
    
    // 2. 配置实体映射
    context.setInitialEntitySet(Collections.singleton(Minion.class));
    LiquibaseChangeSetWriter writer = new LiquibaseChangeSetWriter(context);
    
    // 3. 定义 drop 列过滤器（只保留 "special" 列）
    writer.setDropColumnFilter((table, column) -> !column.equalsIgnoreCase("special"));
    
    // 4. 打开数据库连接并获取元数据
    try (Database db = new HsqlDatabase()) {
        db.setConnection(new JdbcConnection(ds.getConnection()));
        
        // 5. 与现有 schema 对比生成差异变更集
        writer.writeChangeSet(new FileSystemResource("cs-diff.yaml"), db);
    } catch (IOException | SQLException | LiquibaseException e) {
        throw new RuntimeException("Changeset generation failed", e);
    }
}
```

**核心机制**：

```
步骤 1：读取当前数据库 schema
    ↓ Database 对象获取元数据
    ↓
步骤 2：获取 Java 实体定义的预期 schema
    ↓ RelationalMappingContext 分析实体
    ↓
步骤 3：比对差异
    ├─ 新增表、列 → CREATE/ADD COLUMN
    ├─ 删除列 → DROP COLUMN（受过滤器控制）
    └─ 修改列 → MODIFY COLUMN
    ↓
步骤 4：生成差异变更集
```

**关键特性**：
- `setDropColumnFilter()`：控制是否生成 DROP COLUMN 语句
- 本例中只保留 "special" 列，其他未定义的列将被删除
- 差异检测支持完整的数据库元数据比对

---

### 3. `customizingTypes()` - 自定义类型映射

**测试目标**：验证通过自定义映射器覆盖默认的 SQL 类型映射

**操作步骤**：
```java
void customizingTypes() throws IOException {
    new File("cs-custom.yaml").delete();
    
    context.setInitialEntitySet(Collections.singleton(Minion.class));
    LiquibaseChangeSetWriter writer = new LiquibaseChangeSetWriter(context);
    
    // 创建自定义类型映射
    writer.setSqlTypeMapping(
        // Lambda 实现 SqlTypeMapping 接口
        ((SqlTypeMapping) property -> {
            // 如果是 "name" 字段，指定为 VARCHAR(500)
            if (property.getName().equalsIgnoreCase("name")) {
                return "VARCHAR(500)";
            }
            // 其他字段返回 null，使用默认映射
            return null;
        })
        // 链接默认映射处理
        .and(new DefaultSqlTypeMapping())
    );
    
    writer.writeChangeSet(new FileSystemResource("cs-custom.yaml"));
}
```

**类型映射链**：
```
字段 "name"：VARCHAR(500)（自定义）
字段 "special"：VARCHAR(255)（默认）
```

**工作原理**：
1. 自定义映射器先检查字段名
2. 如果匹配，返回自定义的 SQL 类型
3. 不匹配时返回 null，链接到 `DefaultSqlTypeMapping`
4. 默认映射器根据 Java 类型推导 SQL 类型

**类型映射示例**：
```
String 类型    → VARCHAR(255)（默认）
String 类型    → VARCHAR(500)（name 字段自定义）
Integer 类型   → INTEGER
Long 类型      → BIGINT
LocalDate 类型 → DATE
```

---

### 4. `customizingTypesUsingAnnotations()` - 基于注解的类型映射

**测试目标**：验证使用自定义注解驱动的类型映射

**操作步骤**：
```java
void customizingTypesUsingAnnotations() throws IOException {
    new File("cs-annotation.yaml").delete();
    
    context.setInitialEntitySet(Collections.singleton(Minion.class));
    LiquibaseChangeSetWriter writer = new LiquibaseChangeSetWriter(context);
    
    // 基于注解的类型映射
    writer.setSqlTypeMapping(
        ((SqlTypeMapping) property -> {
            // 只处理 String 类型
            if (!property.getType().equals(String.class)) {
                return null;
            }
            
            // 查找 @Varchar 注解（含元注解扫描）
            Varchar varchar = property.findAnnotation(Varchar.class);
            if (varchar == null) {
                return null;
            }
            
            // 从注解中获取长度信息
            int value = varchar.value();
            
            // 生成类型定义
            return "VARCHAR(" + varchar.value() + ")";
        })
        .and(new DefaultSqlTypeMapping())
    );
    
    writer.writeChangeSet(new FileSystemResource("cs-annotation.yaml"));
}
```

**注解使用示例**：
```java
@Entity
public class Minion {
    @Id
    Long id;
    
    @Varchar(100)
    String name;
    
    @Varchar(500)
    String description;
}

// 自定义注解
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Varchar {
    int value();  // 字符串长度
}
```

**代码生成流程**：
```
字段分析
    ↓
查找 @Varchar 注解
    ↓ 找到
    ↓
提取 value（如 100）
    ↓
生成 VARCHAR(100)
```

**优势**：
- 在实体类中直接定义数据库字段属性
- 自动化从注解生成 SQL
- 类型安全和明确性

## 实体结构

### Minion 实体
```java
@Entity
@Table(name = "minion")
public class Minion {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    
    @Column(name = "special")
    String special;
    
    @Column(name = "name")
    String name;
    
    // 其他字段...
}
```

### @Varchar 注解
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Varchar {
    int value();  // VARCHAR 的长度参数
}
```

## 关键 API

### LiquibaseChangeSetWriter

```java
// 基础生成
writer.writeChangeSet(FileSystemResource changeSetFile)

// 与数据库对比
writer.writeChangeSet(FileSystemResource changeSetFile, Database existingDb)

// 设置删除列过滤
writer.setDropColumnFilter(BiPredicate<String, String> filter)

// 设置类型映射
writer.setSqlTypeMapping(SqlTypeMapping typeMapping)
```

### SqlTypeMapping 接口

```java
@FunctionalInterface
public interface SqlTypeMapping {
    String map(PersistentProperty property);  // 返回 SQL 类型或 null
    
    // 链接其他映射器
    default SqlTypeMapping and(SqlTypeMapping other) {
        return property -> {
            String result = this.map(property);
            return result != null ? result : other.map(property);
        };
    }
}
```

## Liquibase 变更集格式

### YAML 格式示例

```yaml
databaseChangeLog:
  - changeSet:
      id: "1-create-minion-table"
      author: "spring-data"
      changes:
        - createTable:
            tableName: minion
            columns:
              - column:
                  name: id
                  type: BIGINT
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: name
                  type: VARCHAR(500)
              - column:
                  name: special
                  type: VARCHAR(255)
```

## 工作流示例

### 最小示例流程

```
1. 删除旧生成文件
    ↓
2. 配置实体（Minion.class）
    ↓
3. 创建生成器
    ↓
4. 分析实体元数据
    ↓
5. 生成 YAML 变更集
    ↓
6. 写入文件
```

### 差异对比流程

```
1. 读取数据库 schema
    ├─ 现有表和列
    └─ 约束和索引
    ↓
2. 读取实体定义
    ├─ 新表和列
    └─ 主键约束
    ↓
3. 比对差异
    ├─ 新增表 → CREATE TABLE
    ├─ 新增列 → ALTER TABLE ADD COLUMN
    ├─ 删除列 → DROP COLUMN（if allowed）
    └─ 修改定义 → ALTER TABLE MODIFY
    ↓
4. 生成差异变更集
```

## 使用场景

### 场景 1：初始项目设置
```
使用 minimumExample() 生成初始 schema
    ↓
人工审查生成的 YAML
    ↓
提交到版本控制
    ↓
Liquibase 执行初始化
```

### 场景 2：实体变更跟踪
```
修改 Java 实体定义
    ↓
运行 diffing() 检测变更
    ↓
自动生成迁移脚本
    ↓
审查并执行迁移
```

### 场景 3：字段长度精细控制
```
使用 @Varchar 注解标记字段
    ↓
运行 customizingTypesUsingAnnotations()
    ↓
生成精确的 VARCHAR(N) 定义
```

## 文件生成

### 输出文件
- `cs-minimum.yaml`：基础生成的变更集
- `cs-diff.yaml`：与现有数据库的差异
- `cs-custom.yaml`：自定义类型映射结果
- `cs-annotation.yaml`：基于注解的映射结果

### YAML 格式
- 标准 Liquibase 变更集格式
- 可被 Liquibase 命令行工具处理
- 可手动编辑调整

## 执行环境

- **数据库**：HSQL（内存数据库）
- **测试框架**：JUnit 5 + `@DataJdbcTest`
- **Spring Boot**：自动配置支持

## 要点总结

1. **自动 Schema 生成**：从 Java 实体自动生成数据库模式
2. **Liquibase 集成**：生成标准化的变更集文件
3. **差异检测**：支持与现有 schema 的对比
4. **灵活类型映射**：支持默认和自定义类型映射
5. **注解驱动**：可通过注解精细控制字段定义

## 扩展知识

- **Liquibase**：开源数据库版本控制工具
- **变更集**：描述数据库变更的最小单位
- **YAML vs XML**：Liquibase 支持多种格式
- **前置条件**：变更集可包含执行前置条件检查
