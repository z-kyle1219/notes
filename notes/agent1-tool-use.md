---
title: Tool Use
tags: [Agent, Tool Use, Function Calling, MCP, 工具调用, LLM]
subtitle: Agent · 让模型具备搜网页、查库、调 API 的动手能力
---

# Tool Use

## 让模型拥有动手能力

让模型具有搜网页、查库、调 API 的动手能力

## Function Calling 是一种常见机制

以 OpenAI 协议规范为例

Function Calling 是实现 Tool Use 的一种常见机制

程序把函数定义交给模型，模型知道哪些函数可使用以及每个函数所需的参数，然后按照规定的格式，输出一个函数调用请求，程序执行函数，并把结果交还给模型，模型据此生成回答

核心是 AI 负责提出调用请求，程序负责真正执行

## Agent 内部的函数封装与循环

在 Agent 内部的函数，要先封装成 tool（名称 + 描述 + 所需参数）

```
TOOLS = [工具列表]
```

当用户提出需求时，做 Agent Loop 循环：

1. Agent 将工具定义放入 API 请求的 tools 参数（`tools=TOOLS`），tools 参数随 messages 一起发送给 LLM
2. LLM 根据需求选择工具，并返回 Function Calling 请求
3. Agent 识别函数名称和参数，然后执行本地 Python 函数，获取执行结果
4. 先把 LLM 返回的那条包含 tool_calls 的 assistant 消息放进 messages，再把结果作为 `role: "tool"` 的消息放入 messages，且每条 `tool` 消息必须带上对应的 `tool_call_id`
5. 再次调用 LLM，LLM 判断结果，如果信息不够就继续调用工具，或者在同一次回复里同时请求多个工具
6. 直到 LLM 不再返回调用请求，循环结束，LLM 生成最终回答

## 注意

模型选错工具或传错参数，大概率是 description 和参数说明没写清楚

## MCP：模型上下文协议

解决不同 Agent 接不同外部服务接口不统一的问题，统一成 Agent 侧实现 MCP Client，工具侧实现 MCP Server，只要双方遵守同一套通信和描述协议就能即插即用

## MCP 工具：MCP Server 与 MCP Tool

MCP Server 是一个服务程序，MCP Tool 是这个服务程序对外提供的一项具体能力

如天气 MCP Server 包括查询城市天气和查询未来几天天气等多个 MCP Tool

MCP Server 对外提供能力包含：

- **Tools**
- **Resources**：只读的数据源 / 上下文
- **Prompts**：服务端预置的提示词模板，供用户或 Agent 复用

## 外部工具的调用流程

Function Calling → Agent 程序识别请求 → MCP Client → MCP Server 执行函数

在 Agent 外部的工具可以封装成 MCP Tool，再组装成 MCP Server 接给 Agent

当用户提出需求时：

1. MCP Client 获取 MCP Server 提供的工具信息（名称 + 描述 + 参数结构）
2. 再由 Tool Adapter 将工具信息翻译成 OpenAI 的 function 定义（`{"type":"function","function":{...parameters}}`），塞进 tools 参数，然后随 messages 一起发送给 LLM
3. LLM 根据需求选择工具并返回 Function Calling 请求
4. Tool Adapter 把它翻译成 MCP 的 tools/call 请求，并将请求交给 MCP Client
5. MCP Client 通过 MCP 协议调用 MCP Server，MCP Server 执行实际函数并把结果返回 MCP Client
6. MCP Client 返回 Agent，Agent 将结果放入 messages，再次调用 LLM
7. 直到 LLM 不再返回调用请求，循环结束，LLM 生成最终回答

## 内部 tool 不需要 Tool Adapter

Agent 内部的 tool 不需要 Tool Adapter 的原因：

编写内部的 tool 时，直接按 OpenAI Function Calling 格式，直接塞进 tools 参数就能用

## MCP Client 的职责

Agent 通过 MCP Client 与外部 MCP Server 通信，由 MCP Server 执行函数

MCP Client 获取工具名称、描述、参数结构，把调用请求发送给 MCP Server，并接收执行结果

## MCP Client 和 Server 通信方式

- **`stdio`**：本地子进程通信，适合本机跑的 MCP Server
- **`Streamable HTTP`**：远程网络通信，云端部署

## 真实业务场景

### 异常处理机制

当 LLM 返回了工具调用意图 tool_calls 后，程序在本地接管执行时，常见有两类异常：

#### 调用参数解析 / 校验阶段出错

- 模型生成的 arguments 不是合法 JSON
- 缺了必填字段、字段类型不对，或者模型幻觉编造了一个根本不存在的工具名

#### 工具函数实际执行阶段出错

做法是对预期的异常做捕获，把错误信息当成"工具执行结果"塞回 messages

下一轮调用 LLM 时，模型会在上下文里看到自己刚才的调用请求 + 这条报错信息，它往往就能自我修正

而除此之外的异常包括密钥失效、网络断开、权限不足等等故障，应直接中止或提示服务不可用，避免触发无效重试

### 死循环防护

工具调用循环是 while 循环，如果工具一直报错或者模型陷入死胡同，它会无限调用下去

工程上必须加 **`max_steps`（最大迭代次数）** 或超时 / Token 预算限制

### 安全边界

只读工具可以直接自动执行，高危工具尤其是删除等需要拦截，弹窗等用户确认后再执行

### 工具膨胀

如果一个 Agent 接了上百个 MCP Tool，全塞进 tools 参数不仅极其费 Token，还会严重干扰模型选择

进阶做法是**工具路由 / 检索**，比如先根据用户问题筛选出最相关的 5~10 个工具，再发给模型
