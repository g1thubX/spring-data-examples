# ImmutableEntityIntegrationTest 测试说明书

## 概述

本测试类验证了 MongoDB 对不可变实体的支持，展示了使用不可变对象（如 Java records）和自定义回调来自动填充字段的功能。

## 测试目标

| 目标 | 描述 |
|------|------|
| **不可变实体** | 验证 ImmutablePerson 类的不可变性 |
| **自动字段填充** | 验证通过 BeforeConvert 回调自动设置值 |
| **Record 支持** | 验证 Java records 作为实体的支持 |

## 核心测试

### 1. `setsRandomNumberOnSave()` - 类对象不可变性

```java
@Test
void setsRandomNumberOnSave() {
    var unsaved = new ImmutablePerson();
    assertThat(unsaved.getRandomNumber()).isZero();
    
    var saved = operations.save(unsaved);
    
    assertThat(saved.getId()).isNotNull();
    assertThat(saved.getRandomNumber()).isNotZero();
}
```

在保存前通过 `BeforeConvertCallback` 设置随机数。

### 2. `setsRandomNumberOnSaveRecord()` - Record 不可变性

```java
@Test
void setsRandomNumberOnSaveRecord() {
    var unsaved = new ImmutableRecord(null, 0);
    
    var saved = operations.save(unsaved);
    
    assertThat(saved.id()).isNotNull();
    assertThat(saved.randomNumber()).isNotZero();
}
```

验证 record 类型的不可变实体支持。

## 实体结构

### ImmutablePerson

```java
@Document
public class ImmutablePerson {
    @Id private String id;
    private int randomNumber;
}
```

### ImmutableRecord

```java
public record ImmutableRecord(String id, int randomNumber) {}
```

## BeforeConvertCallback 机制

```java
@Bean
BeforeConvertCallback<ImmutablePerson> beforeConvertCallback() {
    return (entity, collection) -> {
        if (entity.getRandomNumber() == 0) {
            entity.setRandomNumber(ThreadLocalRandom.current().nextInt());
        }
        return entity;
    };
}
```

在将实体保存到 MongoDB 前执行回调。

## 关键概念

| 概念 | 说明 |
|------|------|
| **不可变实体** | 创建后不可修改的对象 |
| **BeforeConvertCallback** | 保存前的拦截器 |
| **Record** | Java 14+ 的简洁不可变数据类 |

## 要点总结

- MongoDB 支持 Java records 作为实体
- BeforeConvertCallback 提供保存前的处理钩子
- 不可变实体有利于线程安全和数据一致性
