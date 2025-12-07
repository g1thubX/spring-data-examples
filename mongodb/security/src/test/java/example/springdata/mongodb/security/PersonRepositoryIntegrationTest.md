# PersonRepositoryIntegrationTest（MongoDB 安全）测试说明书

## 概述

本测试类验证了 Spring Data MongoDB 与 Spring Security 的集成，展示了如何基于用户权限过滤查询结果，实现行级别的安全控制。

## 测试目标

| 目标 | 描述 |
|------|------|
| **权限认证** | 验证不同用户的认证 |
| **权限检查** | 验证基于角色的查询过滤 |
| **行级安全** | 验证非管理员只能查看自己的数据 |

## 安全上下文设置

```java
// 设置当前用户
SecurityContextHolder.getContext()
    .setAuthentication(authentication);
```

## 核心测试

### 1. `nonAdminCallingShouldReturnOnlyItSelfAsPerson()` - 普通用户权限

```java
@Test
void nonAdminCallingShouldReturnOnlyItSelfAsPerson() throws Exception {
    // 设置非管理员用户
    SecurityContextHolder.getContext()
        .setAuthentication(
            new UsernamePasswordAuthenticationToken(dave, "x")
        );
    
    var persons = repository.findAllForCurrentUserById();
    
    assertThat(persons).hasSize(1).containsExactly(dave);
}
```

普通用户 Dave 只能看到自己的数据。

### 2. `adminCallingShouldReturnAllUsers()` - 管理员权限

```java
@Test
void adminCallingShouldReturnAllUsers() throws Exception {
    // 设置管理员用户
    var auth = new UsernamePasswordAuthenticationToken(
        admin, "x",
        Collections.singleton(new SimpleGrantedAuthority("ROLE_ADMIN"))
    );
    SecurityContextHolder.getContext().setAuthentication(auth);
    
    var persons = repository.findAllForCurrentUserById();
    
    assertThat(persons).hasSize(4)
        .contains(admin, dave, carter, oliver);
}
```

管理员可以看到所有用户数据。

## 测试数据

```
admin：管理员
dave：普通用户
oliver：普通用户
carter：普通用户
```

## 仓库方法

```java
public interface PersonRepository extends MongoRepository<Person, String> {
    List<Person> findAllForCurrentUserById();
}
```

**实现特点**：
- 获取当前 SecurityContext 中的用户
- 根据用户角色过滤查询结果

## Spring Security 集成

### 认证对象

```java
UsernamePasswordAuthenticationToken token = 
    new UsernamePasswordAuthenticationToken(
        principal,      // 用户对象
        credentials,    // 密码
        authorities     // 权限列表
    );

SecurityContextHolder.getContext().setAuthentication(token);
```

### 权限检查

```java
Authentication auth = SecurityContextHolder.getContext()
    .getAuthentication();

auth.getPrincipal();     // 当前用户
auth.getAuthorities();   // 权限列表
```

## 行级安全（Row Level Security）

查询时根据用户身份过滤：

```javascript
// 生成的 MongoDB 查询示例
db.person.find({
    $or: [
        { _id: userId },        // 自己的数据
        { role: "ADMIN" }       // 或者是管理员
    ]
})
```

## 关键概念

| 概念 | 说明 |
|------|------|
| **SecurityContext** | 当前安全上下文 |
| **Authentication** | 认证信息 |
| **GrantedAuthority** | 权限 |
| **Principal** | 主体（用户） |
| **行级安全** | 基于用户身份的数据过滤 |

## 要点总结

- MongoDB 仓库可与 Spring Security 集成
- 支持基于权限的查询过滤
- 实现行级安全控制
- 保护敏感数据的访问
