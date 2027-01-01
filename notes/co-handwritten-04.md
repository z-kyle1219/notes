---
title: 操作数与寻址方式
tags: [计算机组织, 手写笔记, 转录]
subtitle: 原图第 4–5 页 · 逐字转录，不加解释。
---

# 操作数与寻址方式

<p class="pagemark">原图第 4 页</p>

## 指令中操作数类型

- 数值
- 地址
- 字符
- 逻辑数据

## 操作数来源

<div style="display:flex;align-items:stretch;gap:12px">
<ul style="margin:0">
<li>立即数（数就写在指令里）</li>
<li>寄存器</li>
<li>内存</li>
<li>I/O</li>
</ul>
<div style="position:relative;width:14px;flex:0 0 14px">
<div style="position:absolute;left:50%;top:4px;bottom:9px;width:2px;background:currentColor;transform:translateX(-50%)"></div>
<div style="position:absolute;left:50%;bottom:1px;width:0;height:0;border-left:5px solid transparent;border-right:5px solid transparent;border-top:9px solid currentColor;transform:translateX(-50%)"></div>
</div>
<div style="display:flex;align-items:center;white-space:nowrap">容量变大　速度变慢</div>
</div>

## 寻址方式

寻址方式：去哪里取操作数

EA：有效地址，在该地址可真正拿到操作数

## 按是否访问主存，访问几次分类

① 0次访存

- 立即数　MOV BL, 10　把10送到BL寄存器
- 寄存器　在寄存器内存操作数

立即数和寄存器真正快在取操作数时0次访存，不用走MAR/MDR和总线

② 1次访存（操作数存在内存中）

- 直接：指令地址是有效地址（内存地址）　去有效地址取操作数
- 寄存器间接：寄存器里存有效地址，再去有效地址取操作数
- 偏移：指令里的A加上寄存器R　算出有效地址，再去有效地址取操作数

③ 2次访存：间接寻址（操作数存在内存中）

先去指令地址取有效地址<br />再去有效地址取操作数

④ 堆栈：指令中没有地址字段，操作数自动取栈顶

### 具体操作和总结

(A)：地址A的内容

M[]里放主存地址，表示取地址里的内容

- 地址
- 操作数

| 模式 | 公式 | EA有效地址 | 操作数在哪 | 取操作数访存 |
| --- | --- | --- | --- | --- |
| 立即 | 操作数=A(#A) | 无 | 指令字段里 | 0 |
| 寄存器 | EA=R | R | 寄存器R里 | 0 |
| 直接 | EA=A | A | M[A]有效地址是内存地址<br />A里存操作数 | 1 |
| 寄存器间接 | EA=(R) | R的内容 | M[(R)]<br />R里存有效地址 | 1 |
| 偏移 | EA=A+(R) | R的内容+A | M[(R)+A] | 1 |
| 间接 | EA=(A) | A的内容<br />M[A] | M[(A)] | 2 |

## 偏移

- 相对寻址　A+(PC)
- 基址寻址　A+(BR)
- 变址寻址　A+(IX)
