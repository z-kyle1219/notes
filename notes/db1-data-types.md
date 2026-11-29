---
title: 数据类型
tags: [数据库, SQL, 数据类型, 建表]
subtitle: 数据库 · 存什么，用什么类型
---

# 数据类型

建表时每个字段都要先定类型。下表按「存什么内容 → 用什么类型」对照。

## 类型对照

| 数据类型 | 含义 | 示例 |
| --- | --- | --- |
| INT | 整数 | 用户年龄 |
| BIGINT | 大整数 | 用户 ID，订单 ID，主键 |
| VARCHAR(n) | 长度可变的字符串 | 用户名，手机号 |
| TEXT | 长文本 | 商品描述 |
| DECIMAL(p,s) | 精确小数 | 商品价格、订单金额 |
| BOOLEAN | 布尔值 | 是否营业 |
| DATE | 日期 | 生日 |
| TIMESTAMP / TIMESTAMPTZ | 时间戳 | 创建时间，支付时间 |
| JSON / JSONB | JSON 结构数据 | 商品扩展属性 |

## 补充

<aside class="callout key">
<p class="t">依据：PostgreSQL 17 文档 8.1 / 8.3 / 8.5 节</p>
<p><code>VARCHAR(n)</code> 的 n 是<b>字符数</b>上限（不是字节）。</p>
<p><code>DECIMAL(p,s)</code> 里 p 是一共多少位有效数字，s 是小数点后几位。<code>DECIMAL(10,2)</code> 能存到 99999999.99，超出直接报错，不会帮你四舍五入。</p>
<p><code>TIMESTAMPTZ</code> 末尾的 Z 是 <b>带时区</b>（with time zone）：库里按 UTC 存，取出时按会话时区显示。<code>TIMESTAMP</code> 不带时区，存什么就是什么。跨时区或要排序比较，用前者。</p>
<p><code>JSONB</code> 末尾的 B 是 binary：写入时解析成二进制，可以建索引、可以做键查询；<code>JSON</code> 只是原样保存字符串，保留空格和键顺序。要查里面的字段，选 JSONB。</p>
</aside>
