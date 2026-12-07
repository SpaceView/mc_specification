# MC-MESH Protocol Draft: Five-Layer Resource Model

**Version:** v0.1_draft003  
**Designed by:** Tan Mengxi  
**Date:** 2026-12-03

**Product – Device – Service – Node – Property / Command**

---

## 1. Design Goals

This document defines the resource abstraction layer of MC-MESH. It organizes local addresses on physical nodes into product functions that users can understand.

There are four design goals:

**First, separation of concepts from physical implementation.** Users see concepts such as "light", "air conditioner", and "curtain", while the physical layer sees "nodes", "local addresses", and "relays". The two layers are connected through the mapping relationship between Service and Node. Nodes are completely unaware of the existence of the conceptual layer.

**Second, a single function can span multiple physical nodes.** This is a core capability that distinguishes MC-MESH from Matter and SIG Mesh. The switch, brightness, and color temperature functions of a standard light can be deployed on three separate physical nodes. The gateway combines them into a complete "light" concept through a mapping table. Older light fixtures can be upgraded to dimmable lights simply by adding external smart modules, without replacing the entire fixture.

**Third, minimal complexity on the node side.** Nodes recognize only local addresses. They do not recognize Product, Service, Property, or Command. All complexity of the resource model is concentrated on the gateway side.

**Fourth, the protocol carries no semantics; semantics are defined by configuration.** The protocol layer only operates on addresses and values. Their semantics are determined by the resource configuration. Runtime processing is minimal: the entire data path only performs "read address, compare, write address".

---

## 2. Five-Layer Structure

### 2.1 Layer Definitions

Layer hierarchy, cardinality (1:N), and solid-line/dashed-line relationships (Mermaid source):

```mermaid
graph TD
    %% Define node styles
    classDef default fill:#f4f0ff,stroke:#9b8afb,stroke-width:1px,color:#333;

    %% Define entities
    Product["Product<br/>Product Concept"]
    Device["Device<br/>Device Instance"]
    Node["Node<br/>Functional Instance"]
    Service["Service<br/>Service Concept"]
    Property["Property<br/>Property"]
    Command["Command<br/>Command"]

    %% Define relationships
    Product -->|1:N| Device
    Product -->|1:N| Service

    Device -->|1:N| Node
    Node -.->|Deployed on| Device

    Service -->|1:N| Node
    Node -.->|Implements| Service

    Service -->|1:N| Property
    Service -->|1:N| Command
```

**Explanation of the diagram**

1. **Product (Product Concept)** branches downward into two 1:N relationships:
   - Contains multiple Devices (device instances).
   - Contains multiple Services (service concepts).

2. **Device (Device Instance) and Node (Functional Instance):**
   - A Device contains multiple Nodes (1:N).
   - A dashed line from Node to Device is labeled "Deployed on".

3. **Service (Service Concept) and Node (Functional Instance):**
   - A Service contains multiple Nodes (1:N).
   - A dashed line from Node to Service is labeled "Implements".

4. **Service (Service Concept)** branches downward into two 1:N relationships:
   - Contains multiple Properties.
   - Contains multiple Commands.

| Layer | Name | Nature | Description |
|---|---|---|---|
| 1 | Product | Conceptual layer | Product concept definition, such as "standard light" or "standard air conditioner". Predefined by the platform and selected by the user. |
| 2 | Device | Physical layer | Device instance, usually referring to a gateway or connection management tool. A Product can have multiple Device instances. |
| 3 | Service | Conceptual layer | Service concept definition, such as "lighting control service" or "temperature control service". A Product can have multiple Services. |
| 4 | Node | Physical layer | Functional instance: a deployment instance of a Service on a physical device. A Service can be deployed on multiple Nodes, while each Node belongs to only one Service. |
| 5 | Property / Command | Conceptual layer | Properties and Commands of a Service. A Property represents a state value, while a Command represents an operation. |

### 2.2 Mapping Between the Conceptual Layer and the Physical Layer

```text
Conceptual Layer                 Physical Layer
─────────────────────────────────────────────
Product    ──────────────→    Device (Device Instance)
Service    ──────────────→    Node (Functional Instance)
Property   ──────────────→    Global Address
Command    ──────────────→    SET / GET Operation
```

Product and Service are **definitions**, while Device and Node are **instances**. Definitions are provided by the platform; instances are created by users.

### 2.3 Relationship Diagram

```text
Product (Product Concept Definition)
  ├── Device A (Device Instance 1) ─┐
  ├── Device B (Device Instance 2) ─┼── Service (Service Concept Definition)
  └── Device C (Device Instance 3) ─┘     ├── Node 1 (Functional Instance, deployed on Device A)
                                          ├── Node 2 (Functional Instance, deployed on Device B)
                                          └── Node 3 (Functional Instance, deployed on Device C)
```

### 2.4 Relationship Cardinality

| Relationship | Cardinality | Description |
|---|---|---|
| Product → Device | 1:N | A Product can have multiple Device instances. |
| Product → Service | 1:N | A Product can have multiple Services. |
| Service → Node | 1:N | A Service can be deployed on multiple Nodes. |
| Node → Service | N:1 | Each Node belongs to only one Service. |
| Service → Property | 1:N | A Service has multiple Properties. |
| Service → Command | 1:N | A Service has multiple Commands. |
| Device → Node | 1:N | A Device can have multiple Nodes. |

### 2.5 Relationship Between Node and Device

A Node is a sub-device of a Device. They represent two different levels.

In most cases, a Node and a Device are different. When the Product corresponding to a Device has multiple Services, each Service corresponds to a different Node.

In a few cases, a Node and a Device may be the same physical device. For example, a switch that has a built-in gateway and can report its status directly. In this case, the physical device is itself a Device and also includes the Node under that Device.

---

## 3. Data Flow and Query Paths

### 3.1 Unidirectional Query Chain

Resource lookup must start with `productUid` and proceed downward, filtering at each level:

```text
Select productUid
  → Filter Device list

Select deviceUid (the Device data already contains productUid)
  → Filter Node list

Select nodeUid (the Node data already contains serviceUid)
  → Filter Property / Command list

Select propertyId / commandId
```

### 3.2 Association Keys Carried by Each Layer

| Table | Association Key | Purpose |
|---|---|---|
| Device table | productUid | Selecting a Device identifies its Product. |
| Service table | productUid | Identifies which product category the Service belongs to. |
| Node table | serviceUid | Selecting a Node identifies its Service. |
| Property table | serviceUid | Filters Properties by Service. |

### 3.3 Cascading Selection

Each selection changes the available options at the next level:

- Select `productUid` → The Device list changes.
- Select `deviceUid` → The Service list changes, showing the Services actually deployed on that Device.
- Select `serviceUid` → The Property list and Command list both change.

---

## 4. Standard Product Library

The platform provides a large set of predefined standard products covering common home categories. Users can create devices simply by selecting a product, without manually defining resources.

| Product UID | Product Name | Number of Services | Description |
|---|---|---|---|
| `std.light` | Standard Light | 1–3 | Switch + brightness + color temperature |
| `std.ac` | Standard Air Conditioner | 1–4 | Switch + temperature + mode + fan speed |
| `std.curtain` | Standard Curtain | 1–2 | Switch + position |
| `std.switch` | Standard Switch Panel | 1–4 | 1–4 independent switch channels |
| `std.sensor.temp` | Temperature Sensor | 1 | Temperature reporting |
| `std.sensor.humidity` | Humidity Sensor | 1 | Humidity reporting |

The standard product library can be extended. Adding new product categories does not affect existing deployments.

---

## 5. Standard Service Library

Each Product defines a number of Services, and each Service defines a number of Properties and Commands.

| Service UID | Service Name | Product | Number of Properties | Number of Commands |
|---|---|---|---|---|
| `svc.light.onoff` | Light Switch | `std.light` | 1 | 2–3 |
| `svc.light.level` | Light Brightness | `std.light` | 1 | 2 |
| `svc.light.ct` | Light Color Temperature | `std.light` | 1 | 2 |
| `svc.ac.onoff` | Air Conditioner Switch | `std.ac` | 1 | 2 |
| `svc.ac.temp` | Air Conditioner Temperature | `std.ac` | 1 | 2 |

Service is the carrier of cross-node capabilities. Multiple Properties within one Service can be deployed on different physical nodes. The gateway combines them into a complete function through a mapping table.

---

## 6. Property Definitions

A Property is a state value belonging to a Service. Each Property maps to a global address.

| Property ID | Name | Type | Access | Global Address | Range / Description |
|---|---|---|---|---|---|
| `prop.onoff` | Switch Status | Bool | RW | C001 | On / Off |
| `prop.level` | Brightness | Word | RW | H001 | 0–100 |
| `prop.ct` | Color Temperature | Word | RW | H002 | 2700–6500K |
| `prop.temp` | Temperature | Word | RW | H003 | 16–30°C |
| `prop.mode` | Mode | Word | RW | H004 | 0 = Cooling, 1 = Heating |
| `prop.fan` | Fan Speed | Word | RW | H005 | 0–3 |

Property access characteristics follow Modbus four-area semantics: writable Properties map to Coils or Holding Registers, while read-only Properties map to Discrete Inputs or Input Registers. Read/write permissions are inherently enforced by Modbus function codes.

---

## 7. Command Definitions

A Command is an operational item belonging to a Service. Each Command maps to a set of SET / GET operations.

| Command ID | Name | Service | Input Parameters | Mapped Operation |
|---|---|---|---|---|
| `cmd.on` | Turn On | `svc.light.onoff` | None | SET C001=1 |
| `cmd.off` | Turn Off | `svc.light.onoff` | None | SET C001=0 |
| `cmd.toggle` | Toggle | `svc.light.onoff` | None | SET C001=NOT C001 |
| `cmd.set_level` | Set Brightness | `svc.light.level` | level (0–100) | SET H001=level |
| `cmd.set_temp` | Set Temperature | `svc.ac.temp` | temp (16–30) | SET H003=temp |

A Command itself carries no semantics. It is simply a named encapsulation of "a set of SET / GET operations". When the rule engine executes a Command, it expands it into read/write operations on global addresses.

---

## 8. Command Table Classification

| Type | Description | Owner |
|---|---|---|
| ProductCommand | Predefined product commands, bound to Services and released with the product library | Platform |
| CustomCommand | User-defined commands, independent of Product / Service and created by users | User |

CustomCommand provides functionality comparable to ProductCommand but is completely independent. It is not bound to any Product or Service and constitutes an independent user-level command table.

It is suitable for complex user-defined logic, cross-product interactions, and scenario-based operations.

---

## 9. Mapping to the Address Model

### 9.1 Property → Global Address

Each Property maps to a global address. Global addresses are maintained by the gateway, are unique across the entire network, and are used by the rule engine.

### 9.2 Command → SET / GET

Each Command expands into a set of SET / GET operations, which operate on global addresses.

### 9.3 Complete Mapping Chain

```text
Product → Service → Property → Global Address → Gateway Mapping Table → Node Local Address
                  → Command  → SET/GET       → Gateway Mapping Table → Node Local Address
```

The mapping table is maintained by the gateway and records the correspondence between **"global address → Node UID + local address"**.

The rule engine recognizes only global addresses. The gateway translates them into Node UIDs and local addresses. The Mesh forwarding layer is responsible only for forwarding messages, while nodes recognize only local addresses.

These four layers are completely decoupled.

---

## 10. Node-Side Implementation

### 10.1 Nodes Recognize Only Local Addresses

Nodes do not need to know about Product, Service, Property, or Command. They only require four configuration items:

| Configuration Item | Description |
|---|---|
| Local address table | Meaning of each local address |
| Upstream list | Upstream node UIDs |
| Layer | The layer to which the node belongs |
| Radio parameters | Physical-layer configuration |

### 10.2 Node-Side Processing Logic

```text
Receive Message
  → Parse Function Code
  → Read / Write Local Memory
  → Trigger Physical Output
  → Report EVENT
```

A node does not determine "what this address represents globally", "who sent the message", or "what the message is intended to do".

Physical operations are triggered by memory changes and do not depend on any protocol semantics.

### 10.3 Example of Node-Side Configuration

```text
Node XYZ Configuration:

  Local Address C008 = Relay 1
  Local Address C009 = Relay 2
  Local Address H001 = Status Report 1
  Local Address H002 = Status Report 2

  Layer: 2
  Upstream: Gateway
```

---

## 11. Gateway-Side Resource Management

### 11.1 Resource Tables

The gateway maintains seven tables:

| Table | Description |
|---|---|
| Product table | Standard product library |
| Device table | Device instances, carrying `productUid` |
| Service table | Service definitions, carrying `productUid` |
| Node table | Functional instances, carrying `serviceUid` |
| Property table | Property definitions, carrying `serviceUid` |
| Command table | Command definitions, carrying `serviceUid` |
| Mapping table | Global address ↔ Node local address |

### 11.2 Relationships Between Tables

```text
PRODUCT ──1:N── DEVICE
PRODUCT ──1:N── SERVICE
DEVICE  ──1:N── NODE
SERVICE ──1:N── NODE
SERVICE ──1:N── PROPERTY
SERVICE ──1:N── COMMAND
PROPERTY ──1:1── MAPPING
COMMAND  ──1:1── MAPPING
```

### 11.3 Query Process

```text
Select productUid → Filter Device list

Select deviceUid  → Filter Service list

Select serviceUid → Filter Property list and Command list

Select propertyId / commandId → Query mapping table → Node UID + local address
```

---

## 12. Complete Example

### 12.1 Scenario

A standard light product is deployed across three physical nodes:

| Node | Function | Local Address |
|---|---|---|
| Node A | Switch | C008 |
| Node B | Brightness | H001 |
| Node C | Color Temperature | H002 |

### 12.2 Resource Definitions

| Layer | Definition |
|---|---|
| Product | `std.light` |
| Service | `svc.light.onoff`, `svc.light.level`, `svc.light.ct` |
| Node | Node A, Node B, Node C |
| Property | `prop.onoff` → C001, `prop.level` → H001, `prop.ct` → H002 |
| Command | `cmd.on`, `cmd.off`, `cmd.set_level`, `cmd.set_ct` |

### 12.3 Mapping Table

| Global Address | Node | Local Address | Property |
|---|---|---|---|
| C001 | A | C008 | `prop.onoff` |
| H001 | B | H001 | `prop.level` |
| H002 | C | H002 | `prop.ct` |

### 12.4 Control Flow

**Turn on the light:**

```text
User → Gateway: cmd.on

Gateway looks up command:
  cmd.on → SET C001=1

Gateway looks up mapping:
  C001 → A:C008

Gateway → Node A:
  SET local C008=1

Node A:
  Relay closes

Node A → Gateway:
  EVENT local C008=1

Gateway looks up reverse mapping:
  A:C008 → C001

Gateway → User:
  Status update
```

**Set brightness to 50:**

```text
User → Gateway: cmd.set_level(50)

Gateway looks up command:
  cmd.set_level → SET H001=50

Gateway looks up mapping:
  H001 → B:H001

Gateway → Node B:
  SET local H001=50

Node B:
  Updates memory

Node B → Gateway:
  EVENT local H001=50

Gateway looks up reverse mapping:
  B:H001 → H001

Gateway → User:
  Status update
```

---

## 13. Key Design Points

| Design Point | Description |
|---|---|
| Five-layer model | Product → Device → Service → Node → Property / Command |
| Standard product library | Predefined by the platform; users can create products with a simple selection |
| Independent Service | One Service can correspond to multiple Nodes |
| Unique Node ownership | Each Node belongs to only one Service |
| Property address mapping | Each Property maps to one global address |
| Command operation mapping | Each Command maps to a set of SET / GET operations |
| Minimal node-side implementation | Recognizes only local addresses, not the resource model |
| Flexible gateway-side implementation | Maintains resource tables and mapping tables |
| CustomCommand | User-defined and independent of Product / Service |

---

## 14. Comparison with Matter / SIG Mesh

| Feature | Matter | SIG Mesh | MC-MESH |
|---|---|---|---|
| Hierarchy | Node → Endpoint → Cluster | Element → Model | Product → Device → Service → Node |
| Functional unit | Cluster | Model | Service |
| Property | Attribute | State | Property |
| Command | Command | Message | Command |
| Multi-node support | Not supported | Not supported | Supported (Service → multiple Nodes) |
| Node-side complexity | Complex | Complex | Minimal |
| Mapping | None | None | Global ↔ Local |
| User commands | None | None | CustomCommand |

MC-MESH has four key differentiating advantages:

**1. A Service can span multiple nodes.** A function can be distributed across multiple physical nodes, each independently addressed. Neither Matter nor SIG Mesh supports this.

**2. Minimal node-side implementation.** Nodes do not recognize the resource model; they recognize only local addresses. Firmware code size is minimized.

**3. Unified gateway-side management.** Resource tables + mapping tables. The rule engine only operates on global addresses.

**4. CustomCommand.** User-defined commands are independent of products and services, allowing flexible extension.

---

## 15. Future Extensions

After the resource model is finalized, the following areas can be extended:

1. **Complete standard product library:** Definitions covering all product categories, including lights, air conditioners, curtains, switches, sensors, and others.
2. **Complete standard service library:** Detailed definitions of the Properties and Commands of each Service.
3. **Binary resource table format:** A compact format for storing and querying resources on the gateway.
4. **Resource distribution protocol:** A mechanism for reading and writing resource definitions through GET / SET.
5. **Interaction between the rule engine and resources:** How rules reference Properties and Commands.

---

This document defines the resource model layer of **MC-MESH Protocol Draft v0.1**. It is completely decoupled from the dual-address-space model, Mesh forwarding, and Modbus command frames.

The resource model exists exclusively on the gateway side. Nodes are entirely unaware of it.