# MC Protocol Software Architecture

## Software Module Division and Protocol Composition Relationships

**Version:** v0.1_draft001

**Status:** Architecture Draft

---

# 01. Architectural Design Principles

The MC software architecture adopts an independent module design, forming different protocols through capability composition.

Instead of developing complete standalone software per end product, common foundational capabilities, independent communication capabilities, rule execution capabilities, and networking capabilities are implemented separately.

Core Principles:

- **Independent Design:** Each module has clear responsibilities and an independent implementation.
- **Independent Testing:** Each module can be compiled and verified separately.
- **On-Demand Composition:** Different protocols only import the modules they require.
- **Avoid Duplication:** Identical capabilities are not implemented repeatedly across different protocols.
- **Maintain Boundaries:** Different protocols do not assume each other's proprietary responsibilities.

---

# 02. Common Foundation Modules (Foundation)

The Foundation layer provides basic capabilities for all MC protocols.

## 2.1 Module Composition

```mermaid
flowchart TB
    A["Foundation"]

    A --> B["Modbus Library"]
    A --> C["DSL Engine"]
    A --> D["Platform / HAL"]
    A --> E["Link Interface"]
    A --> F["Common Utilities"]
```

## 2.2 Module Responsibilities

| Module           | Primary Responsibilities                                                            |
| ---------------- | ----------------------------------------------------------------------------------- |
| Modbus Library   | Standard Modbus protocol implementation, frame parsing, function codes, data access |
| DSL Engine       | Lexical analysis, syntax parsing, rule compilation, expressions, and runtime        |
| Platform / HAL   | Memory, clock, tasks, synchronization, timers, and platform adaptation              |
| Link Interface   | Link abstractions such as UART, RS485, SPI, CAN, Ethernet, etc.                     |
| Common Utilities | CRC, basic data types, and common utilities                                         |

### Design Constraints

Foundation does not contain any proprietary business logic of final protocols.

For example:

- Modbus Library does not implement Token.
- DSL Engine does not manage the Mesh network.
- Link Interface is not responsible for network routing.
- Platform is not responsible for protocol business judgments.

---

# 03. Independent Stack Modules

Independent Stacks are capability modules that can be composed and used by different protocols.

## 3.1 Module Composition

```mermaid
flowchart TB
    A["Independent Stacks"]

    A --> B["Token-Stack"]
    A --> C["T-Modbus-Stack"]
    A --> D["RT-Modbus-Stack"]
    A --> E["DSL-Stack"]
    A --> F["Mesh-Stack"]
```

## 3.2 Responsibilities of Each Stack

| Stack           | Responsibilities                                                                               |
| --------------- | ---------------------------------------------------------------------------------------------- |
| Token-Stack     | Token generation, passing, sequencing, and state management                                    |
| T-Modbus-Stack  | T-Modbus protocol implementation, built on Modbus Library and Token-Stack                      |
| RT-Modbus-Stack | Real-time transceiver, data replacement, NodeHeader, NPU processing                            |
| DSL-Stack       | Rule registration, management, context, trigger interface, and rule execution                  |
| Mesh-Stack      | Network organization, message propagation, resource management, and basic device collaboration |

Each Stack remains independent and does not alter its fundamental responsibilities due to the composition of any specific final protocol.

---

# 04. Independent Design of DSL-Stack

DSL-Stack is MC's general-purpose rule execution capability and is not an internal module of Mesh-Stack.

## 4.1 Internal Composition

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

DSL-Stack invokes the DSL Engine in Foundation to complete rule parsing and execution.

## 4.2 Responsibility Boundaries

| DSL-Stack Responsibilities           | Consuming Protocol Responsibilities        |
| ------------------------------------ | ------------------------------------------ |
| Rule registration and deregistration | Deciding when to trigger rules             |
| Rule management                      | Providing data sources                     |
| Execution context                    | Providing resource access interfaces       |
| Variable binding                     | Deciding the applicable scope of rules     |
| Rule execution                       | Deciding how execution results are applied |

DSL-Stack does not manage networks, nodes, or physical resources of specific protocols.

## 4.3 Scope of Usage

- T-Modbus: Optional integration.
- RT-Modbus: Not integrated.
- MC-MESH: Integrated.

---

# 05. Independent Design of Mesh-Stack

Mesh-Stack provides the foundational networking and device collaboration capabilities for MC-MESH.

It does not contain DSL-Stack internally.

## 5.1 Internal Module Division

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

## 5.2 Module Responsibilities

| Module           | Primary Responsibilities                                                             |
| ---------------- | ------------------------------------------------------------------------------------ |
| mesh-core        | Common definitions, data structures, basic interfaces                                |
| mesh-frame       | Message format, encoding/decoding, length, and basic validation                      |
| mesh-topology    | Layer, node organization, upstream/downstream relationships, and topology management |
| mesh-routing     | Direct Forwarding, Relay Forwarding, routing paths, and message forwarding           |
| mesh-resource    | Resource registration, addressing/locating, mapping, and access                      |
| mesh-timing      | Layer Delay, propagation timing, and latency management                              |
| mesh-reliability | ACK, duplicate detection, timeout, and reliability management                        |
| mesh-control     | Network initialization, runtime management, configuration, and module coordination   |

## 5.3 Relationship Between Mesh-Stack and DSL-Stack

Both are independent modules that collaborate via interfaces.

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

Mesh provides network resources and corresponding access capabilities.

DSL-Stack provides rule management and execution capabilities.

Mesh determines the association between rules and network behaviors, without implementing its own rule engine.

---

# 06. T-Modbus Protocol Composition

T-Modbus uses T-Modbus-Stack as its protocol implementation, with DSL-Stack as an optional extension capability.

**T-Modbus = T-Modbus-Stack + DSL-Stack (Optional)**

Specifically, T-Modbus-Stack itself is constructed by combining standard Modbus and Token-Stack.

**T-Modbus-Stack = Modbus Library + Token-Stack**

## 6.1 Composition Relationship

```mermaid
flowchart TB
    A["T-Modbus"]

    A --> B["T-Modbus-Stack"]
    A -. Optional .-> C["DSL-Stack"]

    B --> D["Modbus Library"]
    B --> E["Token-Stack"]
```

## 6.2 Composition Description

| Module         | Role                                                 |
| -------------- | ---------------------------------------------------- |
| T-Modbus-Stack | Protocol implementation of T-Modbus                  |
| Modbus Library | Provides standard Modbus protocol foundation         |
| Token-Stack    | Provides Token communication organization capability |
| DSL-Stack      | Optional rule execution capability                   |

T-Modbus-Stack is responsible for combining standard Modbus with Token-Stack to implement the T-Modbus extended protocol.

DSL-Stack is not an internal component of T-Modbus-Stack, but rather an optional rule execution capability integrated by T-Modbus.

Token-Stack is independent of T-Modbus-Stack and can also be reused by MC-MESH in the future.

---

# 07. RT-Modbus Protocol Composition

RT-Modbus is formed by combining two independent modules.

**Modbus + RT-Modbus-Stack**

## 7.1 Composition Relationship

```mermaid
flowchart TB
    A["RT-Modbus"]

    A --> B["Modbus Library"]
    A --> C["RT-Modbus-Stack"]
```

## 7.2 Core Design Principles

RT-Modbus pursues deterministic real-time data transmission.

The core mechanism is:

**Reception, replacement, and transmission occur simultaneously.**

RT-Modbus does not integrate:

- Token-Stack
- DSL-Stack
- General-purpose rule engine
- General-purpose rule scheduling mechanism

### Regarding NPU Payload

The NPU Payload of RT-Modbus is defined by the user.

Users can parse, compute, or apply rule processing to the Payload within their own applications.

This belongs to the user's application logic and is not part of MC's RT-Modbus protocol architecture.

Therefore, RT-Modbus does not introduce DSL-Stack to satisfy user-defined Payload processing requirements.

---

# 08. MC-MESH Protocol Composition

MC-MESH is formed by combining four independent capabilities.

**Modbus + Token-Stack + Mesh-Stack + DSL-Stack**

## 8.1 Composition Relationship

```mermaid
flowchart TB
    A["MC-MESH"]

    A --> B["Modbus Library"]
    A --> C["Token-Stack"]
    A --> D["Mesh-Stack"]
    A --> E["DSL-Stack"]
```

## 8.2 Composition Description

| Module         | Role                                                                  |
| -------------- | --------------------------------------------------------------------- |
| Modbus Library | Standard Modbus data foundation                                       |
| Token-Stack    | Token communication organization capability                           |
| Mesh-Stack     | Network organization, addressing, forwarding, and resource management |
| DSL-Stack      | Rule management, execution, and device collaboration                  |

MC-MESH achieves network organization and data propagation via Mesh-Stack, and protocol-layer rule collaboration via DSL-Stack.

The two are mutually independent and connected via resource access and execution interfaces.

---

# 09. Global Protocol Composition Comparison

| Module | T-Modbus | RT-Modbus | MC-MESH |
| ------ | -------- | --------- | ------- |
