---
title: 指令周期
tags: [计算机组织, 手写笔记, 转录]
subtitle: 原图第 9–10 页 · 逐字转录，不加解释。
---

# 指令周期

<p class="pagemark">原图第 9 页</p>

## 取指周期

取指数据流：

- ① PC 存下一个指令地址
- ② 地址给 MAR
- ③ 地址放在地址总线上
- ④ 控制单元读主存
- ⑤ 存储器 把指令内容放到数据总线
- ⑥ MBR 读取数据总线内容，然后把指令给 IR
- ⑦ 控制单元 PC+1，指向下一个指令

## 间接周期

译码看是否间接寻址

<div style="display:inline-block;line-height:1.9">
<div>否(直接寻址 /寄存器) → <span style="position:relative;display:inline-block">执行周期<svg width="80" height="22" viewBox="0 0 80 22" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="position:absolute;left:50%;top:100%;transform:translateX(-50%);margin-top:-3px"><path d="M6 19 H40 V3" /><path d="M33 10 L40 3 L47 10" /></svg></span></div>
<div>是 → 间接周期拿到 EA</div>
</div>

## 执行周期

执行周期：取操作数，运算，写回，执行完检测中断，有就中断周期，无就取指下一条

## 流程

取指周期 → 间接周期 → 执行周期 → 中断周期
