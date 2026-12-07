# MC Protocol Software Architecture

## 软件模块划分与协议组合关系

**Version:** v0.1_draft001  
**Status:** Architecture Draft

---

# 01. 架构设计原则

MC 软件体系采用独立模块设计，通过能力组合形成不同协议。

不按照最终产品分别开发完整的软件，而是将公共基础能力、独立通信能力、规则执行能力和网络能力分别实现。

核心原则：

- **独立设计：** 每个模块拥有明确的职责和独立的实现。
- **独立测试：** 每个模块可以单独编译和验证。
- **按需组合：** 不同协议只引入自身需要的模块。
- **避免重复：** 相同能力不在不同协议中重复实现。
- **保持边界：** 不同协议不承担彼此的专有职责。

---

# 02. 公共基础模块（Foundation）

公共基础模块为 MC 的所有协议提供基础能力。

## 2.1 模块组成

```mermaid
flowchart TB
    A["Foundation"]

    A --> B["Modbus Library"]
    A --> C["DSL Engine"]
    A --> D["Platform / HAL"]
    A --> E["Link Interface"]
    A --> F["Common Utilities"]
```

## 2.2 模块职责

| 模块               | 主要职责                              |
| ---------------- | --------------------------------- |
| Modbus Library   | 标准 Modbus 协议实现、报文解析、功能码、数据访问      |
| DSL Engine       | 词法分析、语法解析、规则编译、表达式与运行时            |
| Platform / HAL   | 内存、时钟、任务、同步、定时器及平台适配              |
| Link Interface   | UART、RS485、SPI、CAN、Ethernet 等链路抽象 |
| Common Utilities | CRC、基础数据类型及公共工具                   |

### 设计约束

Foundation 不包含任何最终协议的专有业务逻辑。

例如：

- Modbus Library 不实现 Token。
- DSL Engine 不管理 Mesh 网络。
- Link Interface 不负责网络路由。
- Platform 不负责协议业务判断。

---

# 03. 独立 Stack 模块

独立 Stack 是可以被不同协议组合使用的能力模块。

## 3.1 模块组成

```mermaid
flowchart TB
    A["Independent Stacks"]

    A --> B["Token-Stack"]
    A --> C["T-Modbus-Stack"]
    A --> D["RT-Modbus-Stack"]
    A --> E["DSL-Stack"]
    A --> F["Mesh-Stack"]
```

## 3.2 各 Stack 职责

| Stack           | 职责                                 |
| --------------- | ---------------------------------- |
| Token-Stack     | Token 生成、传递、顺序及状态管理                |
| T-Modbus-Stack  | T-Modbus 扩展协议及 Token 与 Modbus 数据关联 |
| RT-Modbus-Stack | 实时收发、数据替换、NodeHeader、NPU 处理        |
| DSL-Stack       | 规则注册、管理、上下文、触发接口及规则执行              |
| Mesh-Stack      | 网络组织、消息传播、资源管理及设备协作基础能力            |

各 Stack 保持独立，不因为某个最终协议的组合而改变其基本职责。

---

# 04. DSL-Stack 独立设计

DSL-Stack 是 MC 的通用规则执行能力，不属于 Mesh-Stack 的内部模块。

## 4.1 内部组成

```mermaid
flowchart TB
    A["DSL-Stack"]

    A --> B["Rule Management"]
    A --> C["Execution Context"]
    A --> D["Variable Binding"]
    A --> E["Trigger Interface"]
    A --> F["Runtime Interface"]
    A --> G["Result Feedback"]
```

DSL-Stack 调用 Foundation 中的 DSL Engine，完成规则解析和执行。

## 4.2 职责边界

| DSL-Stack 负责 | 使用方协议负责    |
| ------------ | ---------- |
| 规则注册与注销      | 决定何时触发规则   |
| 规则管理         | 提供数据来源     |
| 执行上下文        | 提供资源访问接口   |
| 变量绑定         | 决定规则适用范围   |
| 规则执行         | 决定执行结果如何应用 |

DSL-Stack 不管理具体协议的网络、节点和物理资源。

## 4.3 使用范围

- T-Modbus：可选集成。
- RT-Modbus：不集成。
- MC-MESH：集成。

---

# 05. Mesh-Stack 独立设计

Mesh-Stack 是 MC-MESH 的网络与设备协作基础能力。

它本身不包含 DSL-Stack。

## 5.1 内部模块划分

```mermaid
flowchart TB
    A["Mesh-Stack"]

    A --> B["mesh-core"]
    A --> C["mesh-frame"]
    A --> D["mesh-topology"]
    A --> E["mesh-routing"]
    A --> F["mesh-resource"]
    A --> G["mesh-timing"]
    A --> H["mesh-reliability"]
    A --> I["mesh-control"]
```

## 5.2 模块职责

| 模块               | 主要职责                                       |
| ---------------- | ------------------------------------------ |
| mesh-core        | 公共定义、数据结构、基础接口                             |
| mesh-frame       | 消息格式、编解码、长度及基础校验                           |
| mesh-topology    | Layer、节点组织、上下游关系及拓扑管理                      |
| mesh-routing     | Direct Forwarding、Relay Forwarding、路径及消息转发 |
| mesh-resource    | 资源注册、定位、映射及访问                              |
| mesh-timing      | 圈层 Delay、传播时序及延时管理                         |
| mesh-reliability | ACK、重复检测、超时及可靠性管理                          |
| mesh-control     | 网络初始化、运行管理、配置及模块协调                         |

## 5.3 Mesh-Stack 与 DSL-Stack 的关系

二者是独立模块，通过接口协作。

```mermaid
flowchart TB
    A["Mesh-Stack"]
    B["DSL-Stack"]

    A --> C["mesh-resource"]
    C --> D["Resource Access Interface"]

    D --> E["DSL-Stack"]
    E --> F["Rule Execution"]

    F --> G["Execution Result"]
    G --> A
```

Mesh 提供网络资源及相应的访问能力。

DSL-Stack 提供规则管理与执行能力。

Mesh 决定规则与网络行为之间的关联，但不实现自己的规则引擎。

---

# 06. T-Modbus 协议组合

T-Modbus 由三个独立模块组合形成。

**Modbus + Token-Stack + T-Modbus-Stack**

DSL-Stack 为可选能力。

## 6.1 组合关系

```mermaid
flowchart TB
    A["T-Modbus"]

    A --> B["Modbus Library"]
    A --> C["Token-Stack"]
    A --> D["T-Modbus-Stack"]

    A -. Optional .-> E["DSL-Stack"]
```

## 6.2 组合说明

| 模块             | 作用              |
| -------------- | --------------- |
| Modbus Library | 标准 Modbus 协议基础  |
| Token-Stack    | Token 通信组织      |
| T-Modbus-Stack | T-Modbus 特有协议行为 |
| DSL-Stack      | 可选规则执行能力        |

Token-Stack 独立于 T-Modbus-Stack，未来也可以被 MC-MESH 复用。

---

# 07. RT-Modbus 协议组合

RT-Modbus 由两个独立模块组合形成。

**Modbus + RT-Modbus-Stack**

## 7.1 组合关系

```mermaid
flowchart TB
    A["RT-Modbus"]

    A --> B["Modbus Library"]
    A --> C["RT-Modbus-Stack"]
```

## 7.2 核心设计原则

RT-Modbus 追求确定性的实时数据传输。

核心机制是：

**接收、替换、发送同时发生。**

RT-Modbus 不集成：

- Token-Stack
- DSL-Stack
- 通用规则引擎
- 通用规则调度机制

### 关于 NPU Payload

RT-Modbus 的 NPU Payload 由使用者自行定义。

使用者可以在自己的应用程序中对 Payload 进行解析、运算或规则处理。

这属于使用者的应用逻辑，不属于 MC 的 RT-Modbus 协议体系。

因此，RT-Modbus 不为了满足用户自定义 Payload 的处理需求而引入 DSL-Stack。

---

# 08. MC-MESH 协议组合

MC-MESH 由四项独立能力组合形成。

**Modbus + Token-Stack + Mesh-Stack + DSL-Stack**

## 8.1 组合关系

```mermaid
flowchart TB
    A["MC-MESH"]

    A --> B["Modbus Library"]
    A --> C["Token-Stack"]
    A --> D["Mesh-Stack"]
    A --> E["DSL-Stack"]
```

## 8.2 组合说明

| 模块             | 作用              |
| -------------- | --------------- |
| Modbus Library | 标准 Modbus 数据基础  |
| Token-Stack    | Token 通信组织能力    |
| Mesh-Stack     | 网络组织、寻址、转发及资源管理 |
| DSL-Stack      | 规则管理、执行及设备协作    |

MC-MESH 通过 Mesh-Stack 实现网络组织与数据传播，通过 DSL-Stack 实现协议层规则协作。

二者相互独立，通过资源访问及执行接口连接。

---

# 09. 全局协议组合对照

| 模块              | T-Modbus | RT-Modbus | MC-MESH |
| --------------- |:--------:|:---------:|:-------:|
| Modbus Library  | ✓        | ✓         | ✓       |
| Token-Stack     | ✓        | —         | ✓       |
| T-Modbus-Stack  | ✓        | —         | —       |
| RT-Modbus-Stack | —        | ✓         | —       |
| DSL-Stack       | 可选       | —         | ✓       |
| Mesh-Stack      | —        | —         | ✓       |

说明：

- ✓：协议组合的组成部分。
- 可选：可以根据具体应用选择集成。
- —：不属于该协议的组成部分。

---

# 10. 总结

MC 软件架构以独立能力为基础，以协议组合为最终实现方式。

各项能力拥有明确的边界：

- Modbus 提供标准通信基础。
- Token-Stack 提供 Token 通信组织能力。
- T-Modbus-Stack 提供 T-Modbus 扩展能力。
- RT-Modbus-Stack 提供实时传输能力。
- DSL-Stack 提供通用规则执行能力。
- Mesh-Stack 提供网络组织与设备协作基础能力。

不同协议根据自身目标组合这些能力。

**不要求所有协议具备相同功能，也不为了统一架构而强行引入不必要的模块。**

MC 的软件体系追求的是能力复用，而不是功能堆叠；追求的是独立演进，而不是模块之间的相互绑定。