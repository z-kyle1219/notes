---
title: 指令周期与微操作
tags: [计算机组织, 手写笔记, 转录]
subtitle: 原图第 9–10 页 · 逐字转录，不加解释。
---

# 指令周期与微操作

<p class="pagemark">原图第 9 页</p>

## 微操作

微操作是在1个时钟脉冲（1个时钟周期/1拍）内完成的最小原子操作，一条指令由一系列微操作组成

## 取指周期

取指数据流：

- ① PC 存下一个指令地址
- ② 地址给 MAR
- ③ 地址放在地址总线上
- ④ 控制单元读主存
- ⑤ 存储器 把指令内容放到数据总线
- ⑥ MBR 读取数据总线内容，然后把指令给 IR
- ⑦ 控制单元 PC+1，指向下一个指令

### 微操作合并两原则

① 顺序不能颠倒，必须先送地址 MAR 再读内存 MBR<br />② 不能抢同一硬件（不能同一拍既写 MBR 又读 MBR）

## 间接周期

译码看是否间接寻址

<div style="display:inline-block;line-height:1.9">
<div>否(直接寻址 /寄存器) → <span style="position:relative;display:inline-block">执行周期<svg width="80" height="22" viewBox="0 0 80 22" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="position:absolute;left:50%;top:100%;transform:translateX(-50%);margin-top:-3px"><path d="M6 19 H40 V3" /><path d="M33 10 L40 3 L47 10" /></svg></span></div>
<div>是 → 间接周期拿到 EA</div>
</div>

## 执行周期

执行周期：取操作数，运算，写回，执行完检测中断，有就中断周期，无就取指下一条

每条指令操作码不同，执行周期不固定，不可预测。<br />不同指令执行周期微指令序列可能不同。

## 中断周期

断点：地址，是下一条本该执行，但还没执行的指令在内存里的地址<br />中断服务程序入口地址：中断保存后要执行的指令地址

三阶段

1. PC → MBR，把断点抄进MBR
2. 把要存断点的内存地址送进MAR<br />中断服务程序入口地址装进PC
3. 经数据总线把断点写入内存，断点保存完成

请画图并描述中断周期内 CPU 各寄存器、总线与存储器之间的数据流

<figure class="fig">
<img src="assets/co-p10-interrupt-cycle.jpg" alt="中断周期数据流图：CPU 内 PC 经 ① 指向 MBR；中断服务程序入口地址经 ② 写入 PC；内存地址经 ② 进 MAR，MAR 经地址总线指向主存；MBR 经 ③ 数据总线指向主存；控制单元经控制总线指向主存" loading="lazy" />
<figcaption>中断周期（Interrupt Cycle）数据流图</figcaption>
</figure>

## 流程

取指周期 → 间接周期 → 执行周期 → 中断周期

## 控制单元

### 1.两大基本任务

- 定序：按程序确定的正确顺序，一步步执行微操作序列
- 执行：产生控制信号，使每个微操作得以执行

### 2.输入&输出

输入：

- 时钟（Clock）：发出重复脉冲，控制每拍节奏
- 指令寄存器（IR）：当前指令是啥
- 标志位（Flags）：看上一次 ALU 运算结果
- 来自控制总线的信号

输出：

- 处理器内部控制信号
- 发往控制总线的信号

## 单总线写微操作

<figure class="fig">
<img src="assets/co-p12-single-bus.png" alt="单总线 CPU 结构：Internal CPU Bus 连接 IR（接 Control Unit）、PC、MBR（接 Data lines）、MAR（输出 Address lines）、AC、Y、Z；Y 输入到 ALU，ALU 输出到 Z，Z 回总线" loading="lazy" />
<figcaption>单总线 CPU 内部结构（图 20-6）</figcaption>
</figure>

单总线同一拍只能传 1 个数；Y 用来暂存 ALU 的一个输入，Z 用来暂存 ALU 的输出（防总线冲突）。

原题 20.3：假设数据沿图 20-6 总线传播延迟为 20 ns，通过 ALU 的延迟为 100 ns，寄存器从总线（或 ALU）拷贝数据所需的时间为 10 ns。请计算：<br />(a) 数据从一个寄存器传输到另一个寄存器所需的时间？<br />(b) 程序计数器（PC）加 1 完成相关操作所需的时间？

分析：

- 20 ns（总线传播）：数据放上独木桥（Internal CPU Bus），电信号沿着桥跑过去花的时间；
- 100 ns（通过 ALU）：数据进到 ALU 里做完运算（比如 +1）从出口出来花的时间；
- 10 ns（寄存器拷贝）：数据已经跑到目标寄存器门口，目标寄存器开门把数据存稳进自己肚子里花的时间。

### (a) 寄存器 A → 寄存器 B（例如 Z → PC）

一个数要从寄存器 A 搬到寄存器 B，不需要算术运算（不进 ALU），只走 2 个动作：

1. 离开 A，沿着总线跑到 B 门口：20 ns
2. 寄存器 B 把它拷贝存进自己里面：10 ns

总时间30ns

### (b) PC 加 1

注意：

1. PC 自己不会做加法，必须借用 ALU 来算 +1；
2. ALU 的出口并没有直接连回总线，它焊死在暂存寄存器 Z 上

第一步：把 PC 送进 ALU 加 1，结果先存进 Z

- PC 走总线跑到 ALU 入口：20 ns
- 经过 ALU 完成 +1 运算：100 ns
- 算好的结果拷贝存进寄存器 Z：10 ns

第二步：把 Z 里的结果搬回 PC

- Z 走总线跑回 PC 门口：20 ns
- PC 把新值拷贝进自己里面：10 ns

总时间160ns
