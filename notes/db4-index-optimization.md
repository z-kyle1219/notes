---
title: 索引与查询优化
tags: [数据库, 索引, B+Tree, 聚簇索引, 查询优化, EXPLAIN, 分页]
subtitle: 数据库 · 用空间和写入换查询
---

# 索引与查询优化

## 索引是什么

如查询 `user_id = 1001` 的订单，无索引时逐行检查可能会扫描全表。建立索引来快速定位

**本质：** 用额外的空间和写入时多排几次序的代价，去换取查询时不用临时排序和全表扫描

## 索引的分类：按数据结构 · B+Tree

多叉树

- 根和枝节点只存纯路标，不存数据，所有数据/指针全沉到底部的叶子节点
- 所有叶子节点用双向链表串在一起
- 遵循最左前缀原则，顺序从左到右
- 一般 2~4 层多叉树，前面几层是根、枝节点，每层可分出近千个叉做路标，最后一层叶子节点存数据

`100 <= user_id <= 200` 范围查询时，顺着树找到 100 之后，直接顺着叶子链表往后一路扫到 200 就行，效率极高

如以 `user_id, created_at DESC` 做索引，那从左到右是严格按 `user_id` 从小到大排序，`user_id` 内部的数据再做按时间降序排序

## 索引的分类：按数据结构 · Hash

对索引列做哈希运算映射到桶（储物格）中，等值查询（`=`、`IN`）理论时间复杂度 O(1)

在关系型数据库（MySQL / PostgreSQL）中，极少手动创建 Hash 索引，95% 以上的场景都用 B+Tree

**局限：** 不支持范围查询（`>`、`<`、`BETWEEN`）、不支持 `ORDER BY` 排序、不支持最左前缀匹配、不支持模糊前缀匹配，存在哈希冲突问题

**哈希冲突：** 多条数据撞车一个桶（位置），桶内挂链表，先查找到对应桶，再顺着桶里链表对比取数据

## 索引的分类：按存储方式 · MySQL InnoDB 的聚簇索引

- 索引和整行数据绑在一起存。这棵 B+Tree 的叶子节点里，直接放的就是完整的整行数据，聚簇索引就是表本身
- 一张表只能有 1 个聚簇索引
- 默认主键索引是聚簇索引，如订单表的主键 `order_id`

## 索引的分类：按存储方式 · MySQL InnoDB 的二级索引

除聚簇索引外，手动建的其他所有索引，会额外建立一颗新树

- 叶子节点不存整行数据，只存指定要建索引的列 + 主键 `order_id`
- 如按 `user_id, created_at DESC` 的索引就建 `user_id, created_at, order_id` 二级索引树
- 一张表可以建多个二级索引

### 索引命中时

```sql
SELECT * FROM orders WHERE user_id = 100 ORDER BY created_at DESC LIMIT 10;
```

先查二级索引树，定位到 `user_id = 100` 的最开头位置，直接顺着叶子节点往后拿前 10 条，瞬间拿到这 10 单的 `order_id`。再回表查聚簇索引即可

---

## 索引的分类：按存储方式 · PostgreSQL 的堆表与 ctid

表数据和索引是各自独立的文件

堆表（Heap Table）+ 物理地址指针（`ctid`）来实现 B+Tree 的存储、命中和回表

### 堆表

一张表的数据存放在独立的堆文件里

数据不按主键排序，新插入的行哪里有空位就往哪塞

每一行数据在堆表里都有一个唯一的物理坐标，叫做 `ctid`，格式是 (页号, 页内槽位号)。比如 (42, 3) 就代表：第 42 号数据页里的第 3 条记录

### 索引

主键索引和普通索引结构完全一样，根和枝节点依然只存纯路标，叶子节点直接存行数据在堆里的门牌号 `ctid` + 索引列的值

### 索引命中

```sql
SELECT * FROM orders WHERE user_id = 100 ORDER BY created_at DESC LIMIT 10;
```

建 `(user_id, created_at DESC)` 索引

1. 从这棵 B+Tree 的根节点一路向下，定位到 `user_id = 100` 开头的位置。顺着叶子节点的双向链表往后拿前 10 条，瞬间拿到 10 个 `ctid`
2. 直接拿着 `ctid = (42, 3)`，O(1) 定位到堆表的第 42 号页、第 3 个槽位，把整行数据读出来

## 索引的分类：按字段数 · 单列与复合

- **单列索引：** 一个索引只包含一个字段
- **复合索引：** 一个索引包含多个字段，遵循最左前缀原则（B+Tree 复合索引前提下）

## 哪些字段应该建索引

索引并非越多越好，增加、修改、删除数据时都要考虑维护索引。所以要结合业务做有实际查询需求的索引

规范：

1. 索引优先建在高区分度、重复值少的列上，如 `user_id`、订单号等
2. 用复合索引代替多个单列索引，把区分度高的列、等值查询（`=`）的列放在前面，把范围查询（`>`、`<`、`BETWEEN`）的列放在后面（B+Tree）
3. **覆盖索引：** 如果业务经常只查某几个字段（如 `SELECT status FROM orders WHERE user_id = 100`），把 `(user_id, status)` 建成复合索引，数据库直接从索引树就能拿到结果，不用回表查整行数据
4. 给实际查询条件覆盖的列优先建索引

## 补充知识：JOIN、GROUP BY、ORDER BY

以外卖平台订单表 orders 和商家表 shops 为例

### JOIN：拼表

订单表里为了省空间，通常只存了 商家ID = 101，没存店名。想看每笔订单具体是在哪家店买的，就需要用 JOIN，通过共同的 商家ID，把订单表和商家表横向拼成一张大表

```sql
SELECT orders.订单号, shops.店名, orders.金额
FROM orders
JOIN shops ON orders.商家ID = shops.商家ID;
```

### GROUP BY：分组

想知道每家店一共卖了多少钱，而不是一条条看流水。GROUP BY 会把属于同一家店的订单归成一组，再配合 SUM（求和）、COUNT（计数）把结果算出来

```sql
SELECT 商家ID, SUM(金额) AS 总销售额
FROM orders
GROUP BY 商家ID;
```

### ORDER BY：排序

查出来的数据默认是乱序的。想看最贵的订单排在最前面或者按销售额从高到低给商家排榜单，就用 ORDER BY（DESC 降序，ASC 升序）

```sql
SELECT 订单号, 金额
FROM orders
ORDER BY 金额 DESC;
```

商家销售额排行榜：

```sql
SELECT shops.店名, SUM(orders.金额) AS 总销售额
FROM orders
JOIN shops ON orders.商家ID = shops.商家ID
GROUP BY shops.店名
ORDER BY 总销售额 DESC;
```

### 四类条件怎么建索引

| 条件类型 | SQL | 建索引 |
| --- | --- | --- |
| WHERE 过滤条件 | `SELECT * FROM orders WHERE user_id = 1001 AND status = 1;` | `(user_id, status)` |
| JOIN 关联条件 | `SELECT * FROM orders o JOIN order_items i ON o.order_id = i.order_id WHERE o.order_id = 'ORD999';` | 建索引 |
| ORDER BY 排序条件 | `SELECT * FROM orders WHERE user_id = 1001 ORDER BY create_time DESC LIMIT 20;` | `(user_id, create_time)` |
| GROUP BY 分组统计 | `SELECT merchant_id, COUNT(*) FROM orders WHERE create_time >= '2026-11-01' GROUP BY merchant_id;` | 建索引（见下方两难） |

### 范围查询 + GROUP BY 的两难

注意：当 WHERE 是范围查询（`>=`），而 GROUP BY 是另一个字段时，B+Tree 索引陷入了两难

- 按时间排序，建索引 `(create_time, merchant_id)`，`create_time` 在前，好处是 WHERE 极快，坏处是 GROUP BY 没法直接用，查询结果商家是乱排的，只能在内存/磁盘建个临时表，把散落在各处的 商家A 重新凑到一起算总数
- 按商家排，建索引 `(merchant_id, create_time)`，好处 GROUP BY 极快，坏处 WHERE 过滤不干脆

实际权衡，看哪个条件过滤的多就哪个条件放前面

或者可改成

```sql
SELECT * FROM orders
WHERE merchant_id = '商家A' AND create_time >= '2026-11-01';
```

即使是创建时间更容易过滤也还是等值查询放前面，范围放后面，因为等值查询后，后面自然同一商家排好序，直接索引查询即可，跳过历史数据

而先范围查询的话，筛选的时间里面有商家A,B..的，没办法索引跳过无效数据和连续查询

### 不建索引的列

而对无业务查询需求的列，如 `remark`（备注）和 `delivery_address`（详细地址）则不考虑建索引

## 常见场景

### 用户查看自己的订单

```sql
CREATE INDEX idx_orders_user_created
ON orders(user_id, created_at DESC);
```

在 orders 表上创建一个索引，索引按照 `user_id` 排序，再按照 `created_at` 降序排列。注意顺序从左到右，先按用户筛选，再按时间排序

### 商家查看待处理订单

```sql
CREATE INDEX idx_orders_merchant_status_created
ON orders(merchant_id, status, created_at);
```

### 骑手查看待配送订单

```sql
CREATE INDEX idx_orders_status_created
ON orders(status, created_at);
```

## 部分索引

普通索引是对整张表的所有行都建索引；部分索引是加了一个 WHERE 条件，只对满足条件的那一小部分行建索引（目前 PostgreSQL 原生支持，MySQL 暂不原生支持）

如只索引满足条件（待骑手接单）的订单，而忽略已完成和已取消的订单

```sql
CREATE INDEX idx_orders_pending_rider
ON orders(created_at)
WHERE status = 1;
```

好处是减小索引树的体积，自动动态维护

**MySQL 的解决办法：** 冷热表分离（把进行中的订单放一张小表或 Redis，完成后归档到历史大表）

## 查询优化：SELECT * 与 EXPLAIN

查询优化：让数据库以更低的资源成本，完成相同的业务查询

### 不要无意义地 SELECT *

| 关键字 | 作用 |
| --- | --- |
| `SELECT` | 对列筛选 |
| `FROM` | 对表筛选 |
| `WHERE` | 对行筛选 |

`SELECT *` 表示查询所有列

### 使用 EXPLAIN 分析查询计划

EXPLAIN 在执行 SQL 之前，查看数据库打算如何执行这条 SQL

假设有订单表：

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    created_at DATETIME NOT NULL,
    amount DECIMAL(10, 2)
) ENGINE = InnoDB;
```

创建联合索引：

```sql
CREATE INDEX idx_user_created
ON orders(user_id, created_at DESC);
```

```sql
EXPLAIN
SELECT *
FROM orders
WHERE user_id = 100
ORDER BY created_at DESC
LIMIT 10;
```

MySQL 返回横表，执行结果重点关注：

**key** 实际使用了哪个索引

- `key = idx_user_created`
- `key = NULL` 代表实际没有选择索引

**Extra**

| 值 | 含义 |
| --- | --- |
| `Using index` | 命中覆盖索引，不用回表，速度最快 |
| `Using index condition` | 触发索引下推（ICP），在索引树里顺便把部分条件过滤了，大幅减少回表次数 |
| `Using where` | 表示存储引擎把数据拿出来后，MySQL 服务层又按 WHERE 条件过滤了一遍，属于正常现象，不算好也不算坏 |
| `Using filesort` | 文件排序，说明 ORDER BY 没用上索引的顺序，数据捞出来后还得在内存/磁盘里重排一次（比如按 `amount` 排序但 `amount` 没索引） |
| `Using temporary` | 使用临时表，常见于 GROUP BY 或 DISTINCT 没走索引，数据库不得不建张临时表来凑统计结果，非常耗资源 |

**type** 数据库采用什么访问方式

| 值 | 含义 |
| --- | --- |
| `ALL` | 全表扫描 |
| `ref` / `range` | 利用索引进行查找或扫描 |

**rows** 预计检查约多少行

而 EXPLAIN ANALYZE 实际执行查询，并展示真实执行情况

### PostgreSQL 的 EXPLAIN ANALYZE

PostgreSQL 返回缩进的树

```text
Index Scan using idx_user_created on orders  (cost=0.43..12.85 rows=10 width=64) (actual time=0.045..0.066 rows=10 loops=1)
  Index Cond: (user_id = 100)
  Filter: (status = 1)
  Rows Removed by Filter: 90
  Buffers: shared hit=4 read=1
```

| 节点 | 含义 |
| --- | --- |
| `Seq Scan` | 全表扫描 |
| `Index Scan` | 走 B+Tree 索引 + 回堆表拿整行 |
| `Index Only Scan` | 覆盖索引扫描，不用回堆表（最快） |

两组 rows：

- 前面 cost 括号里的 `rows`：优化器猜会返回多少行
- 后面 actual time 括号里的 `rows`：实际返回了多少行

`actual time` 单次平均值耗时，`loops=N` 这个节点被重复执行了 N 次

`Index Cond` 是真正用上索引精准定位的条件，`Filter` 是拿到数据后再逐行过滤的条件（没用上索引）

`Rows Removed by Filter: 90` 表示白白读了 90 行出来又被过滤扔掉了。如果这个数字巨大（比如几万、几十万），说明索引缺字段，该建联合索引把 Filter 变成 Index Cond

## 分页优化

分页：控制一次需要多少数据

把一次性获取大量数据，拆分成多次、每次获取少量数据

**`OFFSET` 偏移量**

- `OFFSET 100000`：跳过前 100,000 条结果，从第 100,001 条开始取数据
- `LIMIT 20` 最多返回多少条数据

### 有索引 vs 无索引

对于千万级的 order 订单表，用户 `user_id = 1001` 下了 12 万单，有联合索引 `(user_id, created_at DESC)`，现在执行：

```sql
SELECT * FROM orders
WHERE user_id = 1001
ORDER BY created_at DESC
LIMIT 100000, 20;
```

| 对比维度 | 无索引（普通全表扫描） | 有索引 `(user_id, created_at DESC)` |
| --- | --- | --- |
| 1. 找 `user_id = 1001` | 把全表 1000 万条从头扫到尾，逐行检查是不是 1001 | 看路标走 3~4 步，直接空降到 1001 的开头，另外 988 万条跳过不看 |
| 2. 按时间排序 | 挑出来的 12 万条是乱序的，必须进内存/磁盘临时文件重新排序 | 叶子节点里天生已经排好序了，直接用，0 排序成本 |
| 3. 跳过前 10 万条 | 排完序后数 10 万条扔掉 | 在已经定位到的 1001 链表里数 10 万条扔掉，如果 `SELECT *` 会顺便回表 10 万次 |

### 分页优化两个巨大的浪费

1. 消除无意义的 10 万次回表 I/O
2. 尽量连从第 1 条数到第 10 万条这个动作都省掉

### 方案 1：游标分页（对应 APP 下滑，加载更多）

顾客打开外卖 App 的 历史订单 页面，一页显示 20 单。手机上没有第 1 页、第 2 页…… 第 500 页的页码按钮，顾客只能不断往下滑加载下一页

**核心思路：** 不告诉数据库跳过 10 万条，而是告诉它从上一页最后那条记录的后面开始拿 20 条

第一次打开页面：查最新 20 条

```sql
SELECT order_id, merchant_id, amount, status, created_at
FROM orders
WHERE user_id = 1001
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

假设最后一条（第 20 条）是：下单时间 `'2026-12-01 18:30:00'`，订单号 9527

下一页：

```sql
SELECT order_id, merchant_id, amount, status, created_at
FROM orders
WHERE user_id = 1001
  AND (created_at, order_id) < ('2026-12-01 18:30:00', 9527)
ORDER BY created_at DESC, order_id DESC
LIMIT 20;
```

这样顾客下滑到第 10 万单，数据库只需用上一页末尾数据，在 B+Tree 索引树上走 3~4 步路标，直接空降到第 100,001 条记录，往后拿 20 条，只回表 20 次

### 方案 2：延迟关联（有页码功能，可跳页）

**核心思路：** 先只在二级索引里数数，拿到目标 20 行的主键 `order_id`，最后只对这 20 个 `order_id` 回表

```sql
SELECT o.*
FROM orders o
JOIN (
    -- 第 1 步（子查询）：只查 order_id
    SELECT order_id
    FROM orders
    WHERE user_id = 1001
    ORDER BY created_at DESC
    LIMIT 100000, 20
) t ON o.order_id = t.order_id; -- 第 2 步外层 JOIN 回表 20 次，用子查询的 20 个 order_id 去 orders 主表精确查出 o.* 整行数据
```
