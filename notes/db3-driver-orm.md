---
title: 驱动 · 连接池 · 事务 · ORM
tags: [数据库, 驱动, SQLAlchemy, 连接池, 事务, ORM, Alembic, FastAPI]
subtitle: 数据库 · 从驱动到 Session 的一条链路
---

# 驱动 · 连接池 · 事务 · ORM

## 数据库驱动

后端与数据库之间通信协议实现层

后端与数据库是两个独立的系统，在不同进程甚至不同机器上，驱动的作用：建立通路 + 维护通路 + 数据双向转换

1. 协议转换：把 Python dict 等转成 MySQL 或 PostgreSQL 协议格式
2. 网络通信：建立 TCP 连接，发送接收数据包
3. 结果解析：把二进制响应解析成编程语言的数据结构
4. 连接管理：连接池、重连、超时控制

## SQLAlchemy

SQLAlchemy 是数据库工具库，Python 库，不过 ORM + 连接池 + 驱动的思想在所有后端语言都有

包含

- 管理数据库连接的工具（Engine），
- 管理事务，SQL 执行的工具（Session），
- 管理 python 对象和数据库表之间映射关系的工具（ORM）

注意：以异步 asyncpg 数据库驱动为例，asyncpg 才是真正实现后端和数据库通信的工具，SQLAlchemy 的 Engine、Session 都是通信建立好之后的管理数据库连接和会话的工具

## 同步驱动 vs 异步驱动

**同步驱动**：psycopg2、pymysql。查询数据库时会阻塞当前线程。如果 FastAPI 接口用 `async def` 却配了同步驱动，高并发下整个服务会被卡死。

**异步驱动**：asyncpg、aiomysql。配合 AsyncEngine 和 AsyncSession，等待数据库响应时可以切换去处理其他用户的下单请求。

## 连接管理 Connection

### 数据库连接池

因为每一次创建数据库连接都会造成一些时间等的开销，所以创建一批连接放到连接池里面，这样新的访问就可以先在连接池里使用已创建好的连接，用完后再归还连接池，而不是每次访问数据库都重新创建连接。

连接池的重要参数：

- `pool_size`：连接池常驻维持的连接数量
- `max_overflow`：超出 pool_size 后，允许临时额外创建的最大连接数
- `pool_timeout`：连接池满时，等待获取连接的最长秒数
- `pool_pre_ping`：从连接池借出连接前先发一条轻量探测，确认连接没断再用

### 数据库事务

把多个数据库操作打包成一个整体，让他们作为一个完整的业务动作执行

ACID 特性

- **原子性（Atomicity）**：事务是不可分割的最小单元，要么全部执行成功，要么全部失败回滚。
- **一致性（Consistency）**：事务执行前后，数据的完整性约束不被破坏。
- **隔离性（Isolation）**：多个并发事务之间相互隔离，互不干扰。
- **持久性（Durability）**：事务一旦提交，对数据的修改就永久保存在数据库中。

原子性，隔离性等共同实现数据库一致性

### Session 一次数据库操作会话

FastAPI 接收 HTTP 请求，获取 SQLAlchemy Session，Session 从连接池获取数据库连接 Connection，并启动数据库驱动如 asyncpg 与数据库通信，开启数据库事务，执行多个 SQL 操作，COMMIT / ROLLBACK 事务结束，归还数据库连接到连接池，Session 结束关闭

Session 通常不会在创建时就立即占用一个数据库连接，只有当 Session 需要访问数据库时，向连接池申请 Connection

## ORM

python 对象和数据库表之间建立映射关系，可通过操作 python 对象来操作数据库

核心：

1. 表结构映射 静态：表 ↔ 类，行 ↔ 对象
2. 表操作映射 动态：Python 操作 ↔ SQL 语句

**原生 SQL 方式**：在 Python 中直接编写 SQL，通过数据库驱动发送给数据库执行。极度要求性能的 SQL 调优时使用

**ORM 方式**：在 Python 中操作对象，由 ORM 自动生成 SQL，再发送给数据库，数据库返回值也是对象，开发流程是 ORM 为主（建表，建索引，CURD），原生 SQL 兜底

以查询某用户待支付订单为例，ORM：

```python
orders = db.scalars(
    select(Order).where(Order.user_id == 101, Order.status == "unpaid")
).all()
```

SQLAlchemy 自动翻译成原生 SQL 发给数据库

拿到结果后，ORM 还会把每一行数据自动组装成 Python 的 Order 对象的列表

## 建表

1. 定义总基类 Base：

```python
class Base(DeclarativeBase):
    pass
```

2. 定义各张表并继承 Base：`Order(Base)`、`Dish(Base)` 各自写自己的表名，字段，索引

继承的作用：

- A. 自动把表结构登记到 `Base.metadata`，方便统一建表和 Alembic 迁移
- B. 赋予这个 Python 类 ORM 映射能力，与对应数据库表绑定

3. 开发初期表结构频繁修改时，`Base.metadata.create_all(engine)` 改完代码直接删库重跑一遍

```python
class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int]
    status: Mapped[str]
```

SQLAlchemy 自动翻译成 CREATE TABLE 语句并建表

```python
async with engine.begin() as conn:
    await conn.run_sync(Base.metadata.create_all)
```

稳定正式后：把 `Base.metadata` 交给 Alembic，由它生成迁移脚本来建表、改表

## Alembic

1. 初始化，会生成一个 `alembic/` 文件夹和 `alembic.ini` 配置文件
2. 项目关联
   - 在 `alembic.ini` 里填数据库连接字符串
   - 在 `alembic/env.py` 里导入 Base
3. 建数据库版本文件，改完表模型之后，在后端 Base.metadata 读理想中的表结构，连上数据库看现有的表，自动生成迁移脚本
4. 运行脚本翻译成 SQL 语句让数据库执行建表改表，随后存最新版本号
5. 如果想回退可改回上一版本

## 注意：NUMERIC / DECIMAL 与 TIMESTAMPTZ

数据库用 NUMERIC / DECIMAL，对应 Python 的 `decimal.Decimal`，不要用 float 产生精度问题

下单时间建议统一存带时区的 TIMESTAMPTZ（UTC 时间），由前端按用户时区展示

## 参数化查询与防 SQL 注入（驱动层的关键职责）

原生 SQL，绝对不能用字符串拼接（如 f-string）传参，必须用占位符把 SQL 和参数分开传给驱动

ORM 时，SQLAlchemy 底层默认自动就是参数化查询

**错误做法：字符串拼接**

```python
sql = f"SELECT * FROM orders WHERE note = '{note}'"
```

输入 `note = "' OR '1'='1"` 时，拼接后 `SELECT * FROM orders WHERE note = '' OR '1'='1'`，OR 和 = 会被当作语法而非文本，`'1'='1'` 永远为真，会查出全平台所有用户的订单

**参数化查询**

```python
db.execute(text("SELECT * FROM orders WHERE note = :note"), {"note": note})
```

驱动分两步发给数据库

1. 先发 SQL 模板 `SELECT * FROM orders WHERE note = $1`
2. 再传参，这样 OR 和 `1=1` 只会被当作文本解读

## 依赖注入：DI

接口想要查询数据库，需要依赖 Session 提供数据库操作能力，但如果每个接口都自己创建 Session、关闭 Session，那么代码就会重复。

依赖注入：把创建和管理 Session 的工作交给一个独立函数 `get_db()`，`get_db()` 把 Session 提供给需要它的接口，接口执行结束后，关闭 Session

真实业务中，FastAPI 用依赖注入管理 Session：写一个统一的 get_db 函数 + 在接口里用 `Depends(get_db)` 注入

独立函数：专门负责创建和关闭 Session

```python
def get_db():
    db = SessionLocal()      # 从会话工厂创建一个 Session（此时还没占连接）
    try:
        yield db             # 把 db 交给接口使用，程序暂停在这里等待接口跑完
    finally:
        # 无论接口成功返回还是中途报错，finally 一定会执行：归还连接并关闭 Session
        db.close()
```

```python
@app.get("/orders/unpaid")
def get_unpaid_orders(user_id: int, db: Session = Depends(get_db)):
    stmt = select(Order).where(Order.user_id == user_id, Order.status == "unpaid")
    return db.scalars(stmt).all()
```

1. FastAPI 会根据网址自动匹配路径和对应的接口函数
2. 按照函数参数的类型要求，从网址/请求体里取出 `user_id` 等参数传给对应函数
3. 读到 `Depends(get_db)`，就先去运行 `get_db()` 拿到 Session，一起传给接口函数；等接口跑完，再回 `get_db` 收尾关闭 Session。

## Engine 与 Session 工厂

```python
engine = create_async_engine("postgresql+asyncpg://user:pwd@localhost/delivery")
```

建立好 Engine 来管连接池，再建立 Session 工厂并把 Engine 绑定到上面

```python
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)
```

然后接口调用时用 `get_db` 创建一个 Session，并由 Session 实例来管理会话，因为它绑定了 engine，这个 db 天生就知道去 engine 的连接池里借连接。Engine 只需创建一次即可，在内存运行管理连接池，由 Session 向它借连接、还连接。而 ORM 映射的 python 操作已变成 db 实例的方法

## 常见 db 方法

### 查询类

`await db.get(模型, 主键)` 按主键 ID 查单条记录

```python
order = await db.get(Order, 10086)
```

`await db.scalars(stmt)`：查多条加 `.all()`

```python
orders = (await db.scalars(select(Order).where(Order.user_id == 101))).all()
# 返回：[Order对象1, Order对象2, Order对象3]
```

只查第一条加 `.first()`

```python
order = (await db.scalars(select(Order).where(Order.id == 10086))).first()
# 返回：Order对象1（没找到就是 None）
```

`db.scalar(stmt)`

```python
# 查一个字段
status = await db.scalar(select(Order.status).where(Order.id == 10086))

# 查一个对象
order = await db.scalar(select(Order).where(Order.id == 10086))
```

`db.execute(stmt)`：只查某几个特定字段

```python
rows = (await db.execute(select(Order.id, Order.total_price))).all()
# 返回：[(10086, 35.0), (10087, 28.5)]
```

批量修改 / 批量删除

```python
# 批量把超时订单改成已取消（UPDATE）
await db.execute(update(Order).where(Order.status == "unpaid").values(status="canceled"))

# 批量删除已取消的订单（DELETE）
await db.execute(delete(Order).where(Order.status == "canceled"))
```

### 增删改类

- `db.add(obj)` / `db.add_all([...])`：新增单条 / 批量新增
- 修改数据（不需要专门调方法）：查出对象后直接改属性，db 会自动追踪变化，`commit()` 时自动生成 UPDATE

```python
order = await db.get(Order, 10086)
order.status = "paid"    # 直接改属性即可
```

- `await db.delete(obj)`：标记删除某个已查出来的对象。

### 事务与状态同步类

| 方法 | 作用 |
| --- | --- |
| `await db.commit()` | 正式提交事务，所有增删改永久生效 |
| `await db.rollback()` | 回滚事务，撤销本次未提交的所有改动 |
| `await db.refresh(obj)` | 从数据库重新拉一遍最新字段到对象里 |

## 完整示例：下单接口

```python
from fastapi import FastAPI, Depends, HTTPException
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy import update

# ① 创建 Engine（内部自动管理连接池 + 加载 asyncpg 驱动）
engine = create_async_engine("postgresql+asyncpg://user:pwd@localhost/delivery")
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)

# ② 依赖注入：管理 Session 的借与还
async def get_db():
    async with AsyncSessionLocal() as db:   # 退出 with 时自动关闭 Session 并归还连接
        yield db

app = FastAPI()

# ③ FastAPI 接收 HTTP 请求
@app.post("/orders")
async def create_order(user_id: int, dish_id: int, db: AsyncSession = Depends(get_db)):
    try:
        # 此时才从连接池借 Connection，并自动开启事务 (BEGIN)
        # SQL 1：扣减菜品库存，注意库存不能为负数
        result = await db.execute(
            update(Dish)
            .where(Dish.id == dish_id, Dish.stock > 0)
            .values(stock=Dish.stock - 1)
        )
        if result.rowcount == 0:
            raise HTTPException(status_code=400, detail="库存不足或菜品不存在")

        # SQL 2：插入新订单
        new_order = Order(user_id=user_id, dish_id=dish_id, status="unpaid")
        db.add(new_order)

        await db.commit()    # ④ 全部成功 -> 提交事务 (COMMIT)
        return {"order_id": new_order.id}
    except Exception:
        await db.rollback()  # ④ 任一步出错 -> 回滚事务 (ROLLBACK)，库存不会白扣
        raise
```

with：自动收尾，只要进入 with 缩进块，离开时 Python 都会自动执行关闭/清理操作

## 高并发

但是面对高并发的请求连接池也束手无策，这时候该怎么办？

解决高并发的办法：

1. 优化 SQL 和索引
2. 使用 Redis 缓存
3. 使用消息队列
4. 读写分离
   - 主库负责写入数据
   - 从库负责读取数据
5. 水平扩展
   - 数据库分片，不同用户的数据分布在不同数据库中
   - 但是分片会带来复杂性，例如跨库查询、事务、数据迁移等
6. 限流与排队
   - 限流：限制单位时间内允许进入的请求数量
   - 排队：暂时把请求放在队列中等待处理
