---
title: 手写笔记 · 计算机的组成
tags: [计算机组织, 手写笔记, 转录]
subtitle: 原图第 1 页 · 逐字转录，不加解释。
---

# 手写笔记 · 计算机的组成

<p class="pagemark">原图第 1 页</p>

## 计算机

- CPU
  - 运算器 ALU
  - 控制器 CU
  - 寄存器组（PC、IR、MAR...）
  - cache（CPU与主存之间高速缓存）
- 存储器
  - 主存（内存）：存放指令和数据
  - Cache
  - 外存（磁盘、SSD等属于外部存储器，通过I/O接口访问）
- 总线
  - 地址总线：地址位宽决定访问多大空间
  - 数据总线：数据位宽，决定每次传多少位
  - 控制总线：决定读 or 写
- I/O接口：外设与总线之间的接口部件
- 外设
  - 输入：键盘、鼠标
  - 输出：显示器
  - 外存、网卡

还有时钟 + 中断控制器

## 结构框图

<figure class="fig">
<img src="assets/co-p1-arch.png" alt="CPU 内部含控制器 CU、运算器 ALU、寄存器组 IR PC、cache，经系统总线连接内存、I/O接口，外设指向 I/O接口" loading="lazy" />
<figcaption>结构框图</figcaption>
</figure>
