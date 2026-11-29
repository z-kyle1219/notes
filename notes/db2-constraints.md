---
title: 约束
tags: [数据库, SQL, 约束, 建表, 外键]
subtitle: 数据库 · 不许存什么
---

# 约束

## 主键：PRIMARY KEY

唯一标识一条记录

- 不能重复，不能为空，一张表只有一个主键约束
- 可单字段也可多字段组成，多字段称复合主键
- 常搭配自增，如 MySQL 的 AUTO_INCREMENT，PostgreSQL 的 SERIAL / IDENTITY

## UNIQUE 唯一约束

即这一字段的值不能重复，如同一邮箱不能再注册第二次，一条订单就对应一条配送记录

复合唯一约束：点赞表

```sql
UNIQUE (user_id, post_id)
```

同一个用户可以点赞多篇不同的帖子，同一篇帖子也可以被多个用户点赞，但同一个用户不能对同一篇帖子点两次赞，选课表同理

UNIQUE 允许存在多个 NULL，比如邮箱字段允许为空时，100 个只用手机号注册的用户，他们的 email 都是 NULL，数据库完全允许；但只要填了邮箱，就不能和别人的重复

## DEFAULT 默认值

插入数据时未指定该字段则自动填充

```sql
status INT DEFAULT 0
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

如果字段允许 NULL 并显式传了 NULL（前端返回 JSON 时，后端框架默认初始化时可能出现 NULL），则默认值 0 不会生效，之后算浏览量等加几始终是 NULL

解决办法：DEFAULT 常常是和 NOT NULL 一起写

## NOT NULL 非空约束

要求该字段最终存进数据库时不能是 NULL

真实业务中大量字段不必去填，如：

```sql
view_count INT NOT NULL DEFAULT 0                  -- 浏览量
status VARCHAR(20) NOT NULL DEFAULT 'pending'      -- 下单状态
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP  -- 创建时间
is_deleted TINYINT NOT NULL DEFAULT 0              -- 软删除标记
```

这些系统自动初始化字段不会出现在前端框架回传的 JSON 里面，也不会被设置成 null，后端插入 INSERT 也不带相关字段，数据库没找到字段的值，就去看默认值，然后填入。NOT NULL 用来保证万一出现不该出现的 NULL，就报错避免脏数据入库

对于选填字段：

建表时直接允许为空

```sql
email VARCHAR(100) UNIQUE
```

用户不填，存进去就是 NULL

对于用户必填字段，建表用 NOT NULL，不设 DEFAULT。漏传或传 NULL 直接报错，强制要求必须有值

对于用户选填，但没填时有兜底展示的场景，如头像，个人简介等，数据库依然写 NOT NULL DEFAULT。前端会传相关字段和 NULL 值，在后端做一次过滤掉 NULL，生成 INSERT 时不带上相关字段，然后再给数据库，发现没找到字段的值，就去看默认值，然后填入。如果过滤有问题出现 NULL，有 NOT NULL 约束也会报错

主键必须不能为空

### 空字符串不等于 NULL

注意：空字符串不等于 NULL，前端表单用户没填昵称，但前端传了一个空字符串 `""` 给后端，后端直接写入数据库——NOT NULL 不会拦截它，解决办法是后端入库前要做校验

## CHECK 限制取值范围

```sql
CHECK (age >= 0 AND age <= 150)
```

## 外键：REFERENCES

一张表里的某个字段，用来指向另一张表中的某条数据

students 表里加一列 class_id，它的值必须指向 classes 表里真实存在的 id

外键的作用：外键存的数据必须存在，且外键会限制被引用记录的删除或修改行为。包含四种选择：

| 行为 | 含义 |
| --- | --- |
| `RESTRICT` / `NO ACTION` | 有关联记录时拒绝删除 |
| `CASCADE` | 删除主记录时，关联记录也删除 |
| `SET NULL` | 删除主记录时，外键设为 NULL（前提：该外键列允许为 NULL） |
| `SET DEFAULT` | 删除主记录时，外键设为默认值（注意：MySQL InnoDB 引擎不支持） |

## 表关系：一对多与多对多

一张表只能有一个主键，具有唯一标识一条记录的作用，外键是指向另一张表的字段，当出现一对多关系时，一般会让多的一方来保留外键，存少的一方的主键或带有 UNIQUE 约束的列，如 posts 表中有 user_id，其他的字段就是普通字段。

多对多关系如学生选课时，需要一张中间表 enrollments，里面放 student_id 和 course_id 两个外键，再配合

```sql
PRIMARY KEY (student_id, course_id)
```

（或 UNIQUE）防止重复选课

## 用户-课程-选课中间表

```sql
-- 1. 用户表（父表）
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,               -- 自增主键
    nickname VARCHAR(50) NOT NULL,                      -- 非空
    email VARCHAR(100) UNIQUE,                          -- 唯一，但允许多个 NULL（如仅手机注册）
    age INT CHECK (age >= 0 AND age <= 150),            -- 检查约束
    status TINYINT NOT NULL DEFAULT 1,                  -- 默认值 + 非空搭配
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 2. 课程表（父表）
CREATE TABLE courses (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00 CHECK (price >= 0) -- 价格不能为负
);

-- 3. 选课表（多对多中间表）
CREATE TABLE enrollments (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL ,
    course_id BIGINT NOT NULL,
    enrolled_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- 复合唯一：同一用户不能重复选同一门课
    UNIQUE (user_id, course_id),

    -- 外键1：用户删除时，自动删除该用户的所有选课记录
    FOREIGN KEY (user_id) REFERENCES users(id)  -- 本表的 user_id 字段是一个外键，里面填的数字必须在 users 表的 id 列里真实存在
        ON DELETE  CASCADE
        ON UPDATE CASCADE,  --如果 users 表里某个用户的 id 被修改了（比如从 10 改成了 99），本表里所有 user_id = 10 的记录也跟着自动改成 99

    -- 外键2：课程还有学生选时，拒绝直接删除课程
    FOREIGN KEY (course_id) REFERENCES courses(id)
        ON DELETE RESTRICT
);
```
