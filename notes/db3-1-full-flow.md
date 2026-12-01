---
title: 完整流程
tags: [数据库, FastAPI, SQLAlchemy, Session, 事务, 流程]
subtitle: 数据库 · 一次请求走完 Engine → Session → 连接 → 事务
---

# 完整流程

## 准备阶段

全局创建一次 Engine（加载如 asyncpg 驱动并初始化连接池配置），再建立绑定了该 Engine 的 Session 工厂

因为它绑定了 engine，创建出的 Session 实例天生就知道去 engine 的连接池里借连接。Engine 只需创建一次即可，在内存运行管理连接池，由 Session 向它借连接、还连接。而 ORM 映射的 python 操作已变成 db 实例的方法

写会话管理的独立函数 get_db

## 请求进来

1. FastAPI 接收 HTTP 请求
2. FastAPI 会根据网址自动匹配路径和对应的接口函数
3. 按照函数参数的类型要求，从网址/请求体里取出 `user_id` 等参数传给对应函数
4. 读到 `Depends(get_db)`，就先去运行 `get_db()` 创建一个 Session 实例来管理会话，一起传给接口函数
5. 执行第一条 SQL 语句，Session 从连接池获取数据库连接 Connection 并自动开启数据库事务
6. 执行多个 SQL 操作，COMMIT / ROLLBACK 事务结束
7. 接口跑完，再回 `get_db` 收尾，归还数据库连接到连接池，关闭 Session
