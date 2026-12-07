# MCRT Real-Time Communication Protocol and Software Implementation Framework

**Version:** V0.1_draft001  
**Protocol Name:** MC Serial Bus Real-Time Transport Protocol

**Designed by:** Mengxi Tan

---

# 1. Design Objectives and Fundamental Principles

## 1.1 Protocol Positioning

MCRT is a serial bus real-time transport protocol within the MC protocol architecture, designed for deterministic data exchange between low-cost embedded devices.

The primary objective of MCRT is not simply to increase serial communication speed. Instead, through predefined communication structures, data mappings, and transmission sequences, it enables nodes to perform data reception, replacement, and downstream transmission synchronously as the data stream passes through them.

MCRT pursues a real-time communication approach fundamentally different from traditional request-response communication:

- Data continuously flows forward.
- Nodes replace their corresponding data as the data stream passes through.
- Input and output do not need to be maintained as two separate sets of data throughout transmission.
- User application processing does not block real-time communication.
- Communication structures are determined during configuration and executed according to predefined rules during operation.

MCRT aims to achieve deterministic data exchange using low-cost MCUs, with the objective of approaching EtherCAT in real-time data transmission capabilities. Actual performance must be verified through hardware, software, and link-level testing.

## 1.2 Core Principle: In-Flight Replacement

**In-Flight Replacement is the fundamental architectural principle underlying MCRT real-time communication.**

An MCRT node receives upstream data, replaces the corresponding content, and transmits the updated data downstream. These three operations take place synchronously during real-time transmission.

```text
          Upstream Data Stream
                    │
                    ▼
          ┌─────────────────┐
          │                 │
          │    Receive      │
          │       ↓         │
          │    Replace      │  Synchronous
          │       ↓         │  Processing
          │    Transmit     │
          │                 │
          └─────────────────┘
                    │
                    ▼
          Downstream Data Stream
```

Reception, replacement, and transmission are not three sequential processing stages that must be completed one after another. Instead, they form a pipelined process that occurs as the data stream passes through the node.

A node does not need to wait for the complete Frame to be received, nor does it need to wait for user application processing to finish before continuing downstream transmission.

The data that a node needs to replace must be prepared by the real-time engine before transmission. As the data stream passes through, the real-time engine directly uses the prepared data to perform the replacement.

Therefore:

- Data preparation can be completed in advance.
- Data replacement takes place during transmission.
- Real-time transmission does not wait for application tasks.
- Input content that has already served its purpose does not need to be retained as a separate output data set.

## 1.3 Fundamental Principles

MCRT follows these principles:

1. **In-Flight Replacement:** Reception, replacement, and transmission take place synchronously.
2. **Deterministic Transmission:** Communication structures and data mappings are determined during the configuration phase.
3. **Independent Input and Output Semantics:** Input and output have different semantics but do not need to coexist as separate data structures in the transmission format.
4. **In-Place Update:** Fields requiring updates are replaced by output content as data passes through the node.
5. **Application Decoupling:** MCRT manages communication; users manage application logic.
6. **Open Data Structures:** Users define their own NPU. MCRT does not interpret its internal application-specific structure.
7. **Independent Real-Time Engine:** Real-time communication does not wait for user application tasks.
8. **Fault Detectability:** A certain degree of underlying transmission jitter is permitted, but timeouts and invalid frames must be detected.

## 1.4 Boundaries Between Protocol and Software Implementation

The MCRT protocol specification defines:

- Communication topology;
- FrameHeader;
- NodeHeader;
- NodeDataSegment;
- IA/OA mapping rules;
- In-Flight Replacement behavior;
- AlarmFrame;
- Data transmission and error-handling rules.

The software implementation framework defines:

- Real-Time Communication Engine;
- Output data preparation and buffering;
- Process Image;
- Double-buffering mechanism;
- DMA and UART/SPI data processing;
- User APIs;
- Memory management;
- Concurrency and data consistency.

The protocol specification does not mandate a specific MCU, DMA, or RTOS. However, every implementation must satisfy the communication behavior required by In-Flight Replacement.

---

# 2. Communication Overview

## 2.1 Communication Topology and Physical Layer

### 2.1.1 Recommended Physical Topology

MCRT recommends a four-wire, full-duplex, RS-422-based daisy-chain topology, forming a closed-loop communication link originating from the Master and returning to the Master.

```text
Master TX → Node1 RX
Node1 TX  → Node2 RX
Node2 TX  → Node3 RX
...
NodeN TX  → Master RX
```

Logical structure:

```text
             ┌──────────────────────────────────────┐
             │                                      │
             ▼                                      │
        ┌────────┐    ┌───────┐    ┌───────┐    ┌───────┐
        │ Master │    │ Node1 │    │ Node2 │    │ NodeN │
        │        │    │       │    │       │    │       │
        │ TX ────┼───>│ RX    │    │       │    │       │
        │ RX <───┼────┼───────┼────┼───────┼────┤ TX    │
        └────────┘    │ TX ───┼───>│ RX    │    │       │
                      └───────┘    │ TX ───┼───>│ RX    │
                                   └───────┘    │ TX ───┼──┘
                                                └───────┘
```

The Master has both TX and RX interfaces.

Each ordinary Node requires only one UART peripheral with independent receive and transmit capabilities. An external full-duplex RS-422 transceiver converts the MCU UART signals into differential signals.

The physical connection relationships between nodes are described using Upstream Node and Downstream Node. The Master is the overall controller of the entire communication link. Ordinary nodes are not referred to as Masters.

### 2.1.2 Full-Duplex Transmission

The independent receive and transmit channels of RS-422 allow a node to receive upstream data while simultaneously transmitting the replaced data downstream.

This provides the physical foundation for MCRT In-Flight Replacement.

The following distinctions are important:

- Full-duplex means that the receive and transmit channels can operate simultaneously.
- In-Flight Replacement means that reception, replacement, and transmission take place synchronously as the data stream passes through a node.
- A full-duplex physical connection does not automatically guarantee gap-free forwarding.
- Actual forwarding performance depends on the hardware and real-time engine implementation.

An MCRT implementation must avoid using complete reception, complete buffering, application processing, and subsequent transmission as the normal real-time data path.

### 2.1.3 Transceiver Selection

RS-422 transceivers can be selected according to MCU voltage requirements and target communication speed.

| Device  | Operating Voltage | Nominal Maximum Speed | Application              |
| ------- | ----------------- | --------------------- | ------------------------ |
| MAX3491 | 3.3 V             | 10 Mbps               | Suitable for 3.3 V MCUs  |
| MAX491  | 5 V               | 2.5 Mbps              | Suitable for 5 V systems |

The nominal speed of a transceiver does not mean that the entire MCRT link can achieve the same actual transmission performance.

Actual capabilities also depend on:

- UART peripheral performance;
- DMA and interrupt processing;
- Node In-Flight Replacement latency;
- Cable length;
- Termination and impedance matching;
- Number of nodes;
- Electromagnetic compatibility;
- Buffer design;
- Overall timing.

## 2.2 Link Configuration, Node Discovery, and Master Scheduling

MCRT uses manual configuration as its baseline operating model. Users configure the number of nodes, NodeId values, physical sequence, and NodeXCount values. The Master constructs Frames according to this configuration and checks NodeId uniqueness and Frame length validity.

Implementations may provide optional automatic discovery using a mechanism similar to `Who Is`. The Master initiates a discovery request, and nodes respond with their identifiers and configuration information through independent discovery frames or discovery entries reserved by the Master. This information is used for online verification and configuration comparison.

Automatic discovery does not replace physical topology verification. NodeId assignment and sequence uniqueness remain the responsibility of the Master or user configuration.

The length of normal data Frames must not become unpredictable at runtime due to the discovery process.

In a serial daisy-chain closed-loop topology, a node power failure, cable disconnection, or transceiver failure will generally make downstream nodes unreachable. This is treated as a link failure rather than an independently isolatable single-node offline condition.

The Master identifies link failures through returned Frame timeouts, CRC errors, abnormal lengths, or AlarmFrames. MCRT does not guarantee that the remaining nodes can continue normal communication when an individual node goes offline.

A newly connected node is treated as a physical topology change and requires reinitialization or reconfiguration.

After power-up or a link failure, the Master enters the configuration/recovery procedure. Once node verification and configuration validation are completed, the Master initiates normal cyclic communication again.

After an error, a node returns to `HUNT_SYNC` and waits for `HeaderSync` or `AlarmSync`. After an AlarmFrame has completed, the Master initiates the next Frame.

The Master initiates Frames according to the configured NodeEntry sequence and communication cycle. It maintains SEQ and handles returned Frame loss, duplication, and link errors. Scheduling must not depend on the completion of node application tasks.

The Master and nodes should validate the configuration version or configuration digest. If configurations do not match, normal operation must be rejected and a configuration error reported. Specific compatibility rules will be defined in a subsequent version.

---

# 3. Frame Structure

## 3.1 Frame Composition

A normal MCRT data Frame consists of a FrameHeader followed by multiple NodeDataSegments.

```text
┌─────────────────────────────────────────────┐
│                 FrameHeader                 │
├─────────────────────────────────────────────┤
│                 Node1Data                   │
├─────────────────────────────────────────────┤
│                 Node2Data                   │
├─────────────────────────────────────────────┤
│                    ...                      │
├─────────────────────────────────────────────┤
│                 NodeNData                   │
└─────────────────────────────────────────────┘
```

The FrameHeader describes which nodes are included in the current Frame and the length of each node's data segment.

Each NodeDataSegment carries a NodeHeader and user-defined NPU data.

In-Flight Replacement takes place during data transmission. The Frame structure provides node data boundaries and positioning information. It does not mean that a node must wait for the complete Frame to be received before processing begins.

> The key risk of In-Flight Replacement over a UART daisy-chain is whether the target hardware can maintain continuous TX output without underruns at the target baud rate. This issue can generally be mitigated through assembly-level or equivalent optimized implementations to reduce processing latency. However, final verification must be performed on the target platform. Architectural descriptions and theoretical calculations alone are insufficient.

## 3.2 FrameHeader Structure

The FrameHeader uses the established fixed organization:

| Field          | Length | Value / Description        | Notes                                    |
| -------------- | ------:| -------------------------- | ---------------------------------------- |
| HeaderSync     | 2 B    | `0x55 0xAA`                | Fixed                                    |
| NodeCount      | 1 B    | 0–255                      |                                          |
| NodeEntry[0]   | 3 B    | NodeId (1 B) + Count (2 B) |                                          |
| ...            | ...    | ...                        |                                          |
| NodeEntry[N-1] | 3 B    | NodeId (1 B) + Count (2 B) |                                          |
| HeaderCRC      | 2 B    | CRC-16/CCITT-FALSE         | Covers all Header bytes after HeaderSync |

Field definitions:

| Field      | Description                                                                      |
| ---------- | -------------------------------------------------------------------------------- |
| HeaderSync | Frame start identifier                                                           |
| NodeCount  | Number of node entries included in the current Frame                             |
| NodeXId    | Node identifier                                                                  |
| NodeXCount | Complete length of the corresponding NodeDataSegment                             |
| HeaderCRC  | Header checksum using CRC-16/CCITT-FALSE, covering Header bytes after HeaderSync |

Each node entry consists of NodeId and NodeXCount:

```text
NodeId      : 1 Byte
NodeXCount  : 2 Bytes
```

NodeId values must be unique within the same Frame.

Each node uses its NodeId to locate its own NodeXCount and determine the boundary of its corresponding NodeDataSegment.

The FrameHeader explicitly retains the NodeId and NodeXCount of every node. It does not rely on implicit physical-position inference to determine node data lengths.

MCRT does not introduce two separate modes for fixed and dynamic layouts. Even though the length table introduces some overhead as the number of nodes increases, additional configuration complexity will not be introduced merely to save this overhead.

The NodeDataSegments in a Frame must appear in exactly the same order as the NodeEntries in the FrameHeader. Reordering is not permitted implicitly. Nodes traverse the NodeEntries in sequence and skip or process each segment accordingly.

## 3.3 NodeXCount Calculation

NodeXCount represents the complete length of a NodeDataSegment:

```text
NodeXCount = NodeHeaderLength + NPULength
```

The NodeHeader has a fixed length of 6 Bytes. Therefore:

```text
NodeXCount = 6 + NPULength
```

NodeXCount includes the NodeHeader and NPU, but does not include the FrameHeader.

Even when the user-defined NPU length is zero, NodeXCount remains 6.

The NPU length is defined and managed by the user. MCRT determines the boundaries of each node data segment through the NodeXCount values in the FrameHeader.

## 3.4 Recommended Frame Synchronization State Machine

HeaderSync and HeaderCRC must work together with a clearly defined receive state machine. Otherwise, synchronization recovery and CRC failure handling may become inconsistent across implementations.

```text
HUNT_SYNC
   │ Match HeaderSync or AlarmSync
   ▼
RECV_HEADER
   │ After receiving NodeCount, continue receiving
   │ NodeCount × 3 bytes of NodeEntry data.
   │ Accumulate CRC byte by byte over NodeCount
   │ and all NodeEntry bytes.
   │ After all NodeEntries are received,
   │ receive and verify the 2-byte HeaderCRC.
   ▼
CHECK_CRC
   │ CRC correct → PARSE_HEADER
   │ CRC incorrect → Discard and return to
   │ HUNT_SYNC (search again from the next byte)
   ▼
PARSE_HEADER
   │ Traverse NodeDataSegments in NodeEntry order
   ▼
PROCESS / FORWARD
```

Key rules:

**CRC failure does not trigger retransmission.** The invalid Header is discarded, and the receiver searches for the next Sync. This prevents an incorrect Header from causing node-position misalignment.

**HUNT_SYNC must perform byte-by-byte sliding searches.** A mismatch at the current byte must not cause the next byte to be skipped.

**AlarmSync and HeaderSync must be matched in parallel within HUNT_SYNC.** Once matched, the receiver enters the corresponding parsing path.

**NodeData must not be processed during Header parsing.** Segment processing begins only after the complete Header has been received and its CRC has passed verification.

**NodeCount = 0 is valid.** It represents an empty Frame or heartbeat Frame, but the Header must still include its CRC.

When traversing NodeEntries, if the current entry's NodeId does not match the local NodeId, the node skips the corresponding NodeDataSegment according to NodeXCount and forwards it unchanged.

If the NodeId matches the local node, the node performs IA capture and OA replacement.

When NodeCount = 0, the entire Frame contains no data segments, and nodes forward it directly.

## 3.5 Boundary Considerations for NodeCount = 255

The protocol maximum for NodeCount is 255. However, the following limits must also be established to prevent inconsistent implementations.

| Item                                      | Recommendation                                                                                                         |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Maximum protocol NodeCount                | 255                                                                                                                    |
| Recommended practical configuration limit | 32 or 64, enforced through configuration checks                                                                        |
| Maximum Header length                     | `2 + 1 + 255 × 3 + 2 = 770 Bytes`                                                                                      |
| Maximum Frame length                      | Recommended maximum of 4096 Bytes. Implementations may configure a lower limit but must not exceed the protocol limit. |
| NodeId range                              | 0–255, where 0 is a valid identifier                                                                                   |
| NodeId uniqueness                         | Must be unique within the same Frame; checked during configuration                                                     |
| NodeXCount range                          | 6–65535; values below 6 are invalid                                                                                    |

Important note:

A Header containing 255 nodes requires 765 Bytes for the NodeEntry table alone. This can consume a substantial portion of the DMA buffer on many MCUs.

The protocol should therefore specify:

**The protocol maximum for NodeCount is 255. Each implementation must configure its actual maximum node count according to SRAM capacity and real-time requirements, and must reject configurations exceeding its implementation limit during initialization.**

## 3.6 Fast CRC Selection

CRC processing must have predictable, low overhead in the real-time path. It must not block In-Flight Replacement.

The recommended CRC configuration is:

```text
Algorithm:       CRC-16/CCITT-FALSE
Polynomial:      0x1021
Initial Value:   0xFFFF
Input Reflection: No
Output XOR:      0x0000
Coverage:        All Header bytes from after HeaderSync
                 to before HeaderCRC
```

Reasons for this selection:

- CRC-16/CCITT is one of the most commonly used 16-bit CRC algorithms in embedded systems. A 256-entry lookup table requires only 512 Bytes.
- A single-byte lookup operation typically requires approximately 2–4 CPU cycles. Even for the maximum 770-Byte Header, the total processing overhead is only approximately 2,000–3,000 cycles, corresponding to microseconds on a 100 MHz+ MCU.
- Some STM32 models provide hardware CRC peripherals that can further reduce processing overhead.
- It does not conflict with user NPU CRC mechanisms because HeaderCRC covers only the Header.

The CRC coverage range must also be explicitly defined:

```text
HeaderCRC covers:
    NodeCount + All NodeEntry bytes

HeaderCRC does not cover:
    HeaderSync itself
    HeaderCRC itself
```

Reason:

Including Sync in the CRC would require additional buffering in a state machine that first performs synchronization and then CRC verification.

By excluding Sync, the node can begin accumulating CRC immediately after HeaderSync has been matched. CRC can be calculated as the Header is received, without buffering the entire Header.

---

# 4. NodeDataSegment and NodeHeader

## 4.1 NodeDataSegment Structure

Each node data segment consists of a NodeHeader and NPU:

```text
┌─────────────────────────────┐
│          NodeHeader         │
│            6 Bytes          │
├─────────────────────────────┤
│                             │
│             NPU             │
│       User Defined Data     │
│                             │
└─────────────────────────────┘
```

The NodeHeader is uniformly defined by MCRT.

The NPU (Node Data Unit) is defined independently by the user.

MCRT does not interpret the internal structure of the NPU or define its application fields, CRUD behavior, or internal data organization.

Users can design their NPU according to their application requirements, including their own data validation mechanisms.

The NodeHeader is not included in the user's NPU CRC calculation.

## 4.2 Fixed-Length NodeHeader

The NodeHeader has a fixed length of **6 Bytes**.

STAT and CTRL have different semantics before and after passing through a node. On input, they represent IA_STAT and IA_CTRL. After replacement, they represent OA_STAT and OA_CTRL.

The current structure retains the fixed 6-Byte length:

| Byte     | Field  | Description                                               |
| -------- | ------ | --------------------------------------------------------- |
| Byte 0   | STAT_L | Represents IA_STAT on input and OA_STAT after replacement |
| Byte 1   | STAT_H | Currently reserved                                        |
| Byte 2   | CTRL   | Represents IA_CTRL on input and OA_CTRL after replacement |
| Byte 3   | SEQ    | Provided by the Master; must not be modified by nodes     |
| Byte 4–5 | R/ERR  | Reserved on input; uses predefined ERR values on output   |

STAT and R/ERR are interpreted in little-endian format:

Byte 0 is the low byte, and Bits 0–7 are located in Byte 0. Bits 8–15 are located in Byte 1.

IA_STAT and OA_STAT are the semantics of the same STAT field before and after replacement.

IA_CTRL and OA_CTRL are the semantics of the same CTRL byte before and after replacement.

They are not two separate sets of physical fields.

## 4.3 STAT: Replacement of Input and Output Status

STAT describes the communication status of the current data.

When a node receives upstream data, STAT represents the input status, namely IA_STAT.

As the data passes through the node, the node replaces STAT with its previously prepared output status, namely OA_STAT.

When the node transmits downstream, the same byte now represents OA_STAT.

```text
Upstream STAT
      │
      ▼
   IA_STAT
      │
      │ In-Flight Replacement
      ▼
   OA_STAT
      │
      ▼
Downstream STAT
```

Current STAT bit definitions:

| Bit      | Name     | Description             |
| -------- | -------- | ----------------------- |
| Bit 0    | READY    | Data preparation status |
| Bit 1    | VALID    | Data validity status    |
| Bit 2    | ACTIVE   | Data activity status    |
| Bit 3–15 | Reserved | Reserved                |

Input and output statuses use the same bit definitions, but their semantics belong to different communication directions.

## 4.4 CTRL: Replacement of Input and Output Control

CTRL describes data transmission control information.

When a node receives upstream data, CTRL represents the input control information, namely IA_CTRL.

As the data passes through the node, the node replaces CTRL with its previously prepared output control information, namely OA_CTRL.

When the node transmits downstream, the same byte now represents OA_CTRL.

```text
Upstream CTRL
      │
      ▼
   IA_CTRL
      │
      │ In-Flight Replacement
      ▼
   OA_CTRL
      │
      ▼
Downstream CTRL
```

CTRL uses the following structure:

```text
Bit 7–4 : Opcode
Bit 3–0 : OpNumber
```

Definitions:

- Opcode: Operation type.
- OpNumber: Operation parameter number. Together with Opcode, it forms an 8-bit Op.

```text
Op = (Opcode << 4) | OpNumber
```

AREA and Op have a one-to-one mapping relationship. The Op range is 0–255.

Replacing CTRL does not mean that the node must wait for the user application task to complete the corresponding operation.

Output control information must be prepared in advance. The real-time engine performs the replacement as the data passes through the node.

Specific Opcode definitions and their applicable scopes are uniformly specified by the MCRT specification.

IA_CTRL is used to select the local node's IA mapping. OA output is determined by the locally preconfigured OA_CTRL/OA mapping and is not required to have the same value as IA_CTRL.Op.

The real-time engine captures IA_CTRL before replacement, but symmetry between the two directional Op values is not required.

## 4.5 SEQ

SEQ is a 1-Byte field provided by the Master.

Nodes must not modify SEQ.

SEQ is used to identify data sequence numbers and detect duplicate data.

Sequence number range:

```text
0 – 255
```

Natural increment:

```text
... 253 → 254 → 255 → 0 → 1 ...
```

SEQ is not involved in node input/output replacement.

Nodes identify and forward the original sequence number, maintaining consistency throughout the entire communication link.

When the Master receives the returned Frame, it can use SEQ to determine Frame association, packet loss, and duplication.

SEQ is maintained and incremented by the Master.

## 4.6 Reserved Fields

Bytes 4–5 are reserved on input and are defined as ERR on output.

The current design does not require upstream-to-downstream error propagation. Therefore, ERR is not defined as an error-reporting mechanism within the normal NodeHeader.

If additional information needs to be transmitted downstream through the normal data stream in the future, explicit semantics can be assigned to the reserved space in a subsequent version.

The existence of reserved fields does not mean that corresponding error-reporting or control mechanisms already exist.

On output, predefined ERR values are used. A basic error code table is recommended:

| Error Code | Name         | Description            |
| ---------- | ------------ | ---------------------- |
| 0x0000     | ERR_NONE     | No error               |
| 0x0001     | ERR_FRAME    | Invalid Frame format   |
| 0x0002     | ERR_LENGTH   | Abnormal data length   |
| 0x0003     | ERR_SEQUENCE | Sequence number error  |
| 0x0004     | ERR_CONFIG   | Configuration mismatch |
| 0x0005     | ERR_DATA     | Data error             |
| 0x0006     | ERR_NODE     | Internal node error    |
| 0x0007     | ERR_TIMEOUT  | Communication timeout  |

---

# 5. IA/OA Data Mapping and Replacement

## 5.1 Basic Definitions

IA (Input Area) refers to the data region received by a node, from the perspective of that node.

OA (Output Area) refers to the data region associated with the node's downstream transmission, from the perspective of that node.

IA and OA are independent in terms of semantics and mapping relationships. However, they do not need to coexist as two parallel data sets during real-time transmission.

```text
       Upstream Data
             │
             ▼
        Input Area
             │
             │ In-Flight Replacement
             ▼
        Output Area
             │
             ▼
       Downstream Data
```

IA represents the content that a node needs to receive and identify.

OA represents the content that a node needs to provide downstream.

Input and output do not need to have identical data structures, lengths, or mapping relationships.

## 5.2 AREA Numbering

AreaNumber uses 1 Byte:

```text
0 – 255
```

All numbering starts from 0.

IA and OA maintain their own independent mapping relationships.

AREA and Op in CTRL (the 8-bit encoding formed by Opcode and OpNumber) have a one-to-one mapping relationship.

## 5.3 Mapping Management

Mapping configurations must maintain uniqueness.

Within the same valid mapping table, duplicate identifiers are not permitted.

The following operations are allowed during configuration changes:

- Add;
- Delete;
- Clear;
- Reconfigure.

After an AREA is deleted, the remaining entries can be renumbered consecutively.

Therefore, existing identifiers may change after deletion or reconfiguration.

User applications must not treat AREA numbers as permanent identifiers or retain numbers that may become invalid.

> Deletion and renumbering are permitted only during the INIT/CONFIG phase. Mapping identifiers must not be modified during runtime.

The MCRT API should provide mapping query capabilities, for example:

```c
get_map();
```

After a mapping change, user applications must retrieve the current mapping again and validate the identifiers.

Identifiers returned by the API must always represent the currently valid mapping.

## 5.4 Mapping and In-Flight Replacement

Mapping relationships determine which data a node needs to identify and replace.

The real-time engine prepares output content in advance according to the configured IA/OA mappings.

As the data stream passes through the node:

1. The real-time engine identifies the input areas associated with the current node.
2. The corresponding input content is consumed during transmission.
3. The previously prepared output content replaces the corresponding data positions.
4. The updated data continues downstream.

These operations belong to the data path of the real-time communication engine and do not depend on the user application task completing calculations at the current transmission instant.

IA and OA mappings can be configured independently. They do not need to have the same data length or structure.

The specific replacement range and data boundaries are determined by the mapping configuration and the corresponding data organization rules.

## 5.5 Configuration Interfaces

Simplified formal interfaces:

```c
int set_ia_area_op(
    uint8_t  AreaNumber,
    uint8_t  Op,
    uint16_t MaxBytes
);

int set_oa_area_op(
    uint8_t  AreaNumber,
    uint8_t  Op,
    uint16_t MaxBytes
);
```

Parameter descriptions:

| Parameter  | Type     | Description                        |
| ---------- | -------- | ---------------------------------- |
| AreaNumber | uint8_t  | AREA identifier, valid range 0–255 |
| Op         | uint8_t  | 8-bit operation code               |
| MaxBytes   | uint16_t | Maximum data capacity of the AREA  |

## 5.6 Query Mapping Count

```c
uint16_t get_ia_map_count(void);
uint16_t get_oa_map_count(void);
```

Returns the number of valid mappings in the corresponding direction.

The maximum is 256.

## 5.7 Query All Mappings

```c
int get_ia_map_all(...);
int get_oa_map_all(...);
```

Returns the complete mapping table for the corresponding direction.

Each record includes:

- AreaNumber;
- Op;
- MaxBytes;
- MapIndex;
- Offset.

The specific output structures and buffer parameters are defined in the API Reference.

## 5.8 Delete Mapping

```c
int delete_ia_area_op(uint8_t AreaNumber);
int delete_oa_area_op(uint8_t AreaNumber);
```

Deletes the specified mapping.

After deletion, the mapping table is reorganized to maintain consecutive numbering.

## 5.9 Clear Mapping

```c
int clear_ia_area_map(void);
int clear_oa_area_map(void);
```

Clears the mapping table for the corresponding direction.

Clearing a mapping table does not mean clearing the entire DCache, nor does it automatically require user application data to be destroyed.

## 5.10 Reconfiguration

Reconfiguration includes the following steps:

1. Pause current real-time data exchange.
2. Enter the configuration state.
3. Modify mapping relationships.
4. Check AreaNumber validity.
5. Check Op uniqueness.
6. Check AREA capacity.
7. Recalculate memory offsets.
8. Check whether total capacity exceeds the configured limit.
9. Update the configuration used by the real-time engine.
10. Resume real-time data exchange.

Mapping deletion, data clearing, and data migration are different operations and must be defined separately.

---

# 6. In-Flight Replacement and Real-Time Transmission Mechanism

## 6.1 Continuous Data Stream Transmission

The normal MCRT data path is a continuous data stream.

While receiving upstream data, a node replaces the corresponding content with previously prepared output data and continuously transmits the updated stream downstream.

```text
Upstream
   │
   ▼
┌───────────────────────────────────┐
│                                   │
│  RX ────────────────┐             │
│                     ▼             │
│                Replacement       │
│                     │             │
│  TX ◀───────────────┘             │
│                                   │
└───────────────────────────────────┘
   │
   ▼
Downstream
```

The diagram represents the synchronous processing relationship at the data-stream level. It does not imply that every MCU can physically receive, replace, and transmit data within the same clock cycle.

A specific implementation may introduce hardware pipeline latency. However, complete Frame reception and application processing must not become prerequisites for transmission.

## 6.2 Advance Preparation of Output Data

Data required by the real-time engine must be prepared before the corresponding data stream reaches the node.

Output data may originate from:

- Data previously updated by user application tasks;
- Fixed data configured by the user;
- Communication status maintained by the real-time engine;
- Data published during the previous cycle.

The real-time engine must not wait for user application tasks to calculate or write output data during transmission.

## 6.3 Nodes Do Not Wait for Application Processing

User application tasks can read input data, update application state, and prepare output data for the next cycle in an independent execution context.

The real-time communication engine continues performing data replacement according to the predefined communication structure.

The execution speed of application tasks must not directly determine whether the real-time data stream can continue downstream.

## 6.4 Data Consistency

Although input and output do not coexist in the transmission structure, the software implementation must still ensure that output data remains consistent when accessed by the real-time engine.

When a user application task is modifying data, the real-time engine must not read a mixture of old and new values.

Therefore, the software implementation requires appropriate data publication and buffering mechanisms.

These mechanisms belong to internal data preparation and consistency management. They do not change the protocol semantics of In-Flight Replacement.

---

# 7. AlarmFrame and Error Handling

## 7.1 Design Objectives

MCRT permits a certain degree of timing jitter in underlying transmission.

When data reception exceeds the agreed time window, a node must identify the current Frame as invalid, stop further processing of invalid data, and report the error through an independent alarm mechanism.

AlarmFrame is separate from the normal Frame.

Error reporting does not change the fundamental In-Flight Replacement principle used by the normal data stream.

## 7.2 Error Detection

The current design adopts the following timing rules:

- If no expected UART data is received for 5 consecutive time units, the current Frame is considered invalid.
- In SPI scenarios, if no expected data pulse is detected for 5 consecutive expected pulse intervals, the current Frame is also considered invalid.
- After an error is detected, the node aborts normal processing of the current Frame.
- The node that initiates the alarm waits for 7 time units before transmitting an AlarmFrame.

The definition of these time units and their specific implementation on different hardware platforms require further clarification during implementation and testing.

The values 5 and 7 are timing parameters in the current protocol design. They must not be directly interpreted as fixed microsecond values.

The "time unit" in this section refers to one character transmission time, calculated according to the current UART frame format and baud rate:

```text
T_char = bits_per_char / baudrate

bits_per_char =
    Start bit + Data bits + Parity bit + Stop bits
```

The 5 time units are used for receive timeout detection, while the 7 time units define the waiting period before initiating an alarm.

The timer resolution, counting method, and implementation on different hardware platforms are determined by the implementer. However, the conversion relationship must remain consistent.

## 7.3 AlarmFrame Structure

```text
AlarmSync (0xAA 0x55)
Count

NodeId + ErrorNumber
NodeId + ErrorNumber
...

AlarmCRC
```

Field definitions:

| Field       | Length  | Description                                |
| ----------- | -------:| ------------------------------------------ |
| AlarmSync   | 2 Bytes | Alarm Frame start identifier               |
| Count       | 1 Byte  | Number of alarm records                    |
| NodeId      | 1 Byte  | Identifier of the node reporting the error |
| ErrorNumber | 1 Byte  | Error type identifier                      |
| AlarmCRC    | 2 Bytes | CRC                                        |

Each alarm record has a fixed length of 2 Bytes.

Total AlarmFrame length:

```text
AlarmFrameLength = AlarmSyncLength + 1 + Count × 2 + 2
```

Count determines the number of alarm records. Therefore, individual records do not require additional delimiters or length fields.

ErrorNumber identifies the error type within an AlarmFrame. It is not the same field as the Reserved bytes in the NodeHeader.

The AlarmCRC uses CRC-16/CCITT-FALSE and covers Count and all alarm records. It does not cover AlarmSync or AlarmCRC itself.

Important distinction:

The error reporting mechanism here has a completely different meaning from the two-byte error field in the NodeHeader.

Errors reported in this section concern problems originating from the MCRT transmission medium itself. They do not involve application-level interactions.

## 7.4 Alarm Initiation Rules

Normal nodes do not generate alarm records proactively.

Only a node that detects an error within itself generates the corresponding NodeId and ErrorNumber.

Only the node initiating an alarm must wait for 7 time units.

Subsequent nodes that receive an AlarmFrame forward it directly without waiting another 7 time units.

## 7.5 Alarm Propagation Rules

Nodes process received alarms according to their current transmission state:

1. If the node has not yet started transmitting its own alarm, it may merge the received alarm records.
2. If the node is currently transmitting its own alarm, it must not insert other alarm records in the middle of bytes that have already been transmitted. Received alarms must be appended after the current AlarmFrame has completed.
3. If the node has already completed transmission of its own alarm, subsequently received alarms are forwarded directly.
4. Alarms not originating from the local node are only forwarded. They do not trigger application processing or generate additional alarms merely because they are being forwarded.

By requiring only the initiating node to perform the waiting period, repeated delays at subsequent nodes are avoided.

The closed-loop topology allows alarms to propagate downstream and eventually return to the Master RX through NodeN TX.

## 7.6 Behavior During Alarm Transmission

After a node determines that the current Frame is invalid, it aborts normal processing of that Frame and enters the alarm transmission procedure.

During AlarmFrame transmission, the node does not parse or forward normal Frame data. Any normal Frame data received during this period is considered untrusted and discarded.

After AlarmFrame transmission is completed, the node returns to the synchronization search state and waits for the next HeaderSync or AlarmSync to resynchronize.

Recovery of normal communication is managed by the Master.

The Master waits during the alarm window and initiates the next Frame after the alarm transmission has completed.

---

# 8. Process Image and Double-Buffering Mechanism

This chapter describes the software implementation framework. It does not define MCRT protocol fields.

An important distinction must be maintained:

The double-buffering mechanism of the Process Image ensures data consistency between user application tasks and the real-time engine. It does not mean that two separate sets of input and output data exist simultaneously on the communication link.

## 8.1 Process Image

The software implementation uses a Process Image to manage user input data, output data, and the data images used by the real-time engine.

The Process Image provides a unified data access area for the real-time communication engine and user application tasks.

The real-time engine reads the already published data image and performs replacement as the data stream passes through the node.

User application tasks do not directly interfere with the underlying transmission process of the real-time communication engine.

## 8.2 Double-Buffering Structure

Two data buffers are used: Active Buffer and Inactive Buffer.

```text
             Process Image
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
     Active Buffer     Inactive Buffer
          │                 │
          │                 │
     RT Engine          User Task
          │                 │
          └────────┬────────┘
                   │
             Buffer Switch
```

**Active Buffer:**

- The currently active data region;
- Used by the real-time communication engine;
- Maintains consistency throughout the current data exchange cycle.

**Inactive Buffer:**

- The region read or updated by user application tasks;
- Used to prepare data for the next publication;
- Does not directly affect the current real-time communication process.

## 8.3 Data Exchange

User application tasks prepare data in the Inactive Buffer.

The real-time communication engine continuously uses the Active Buffer and does not wait for application tasks.

At the agreed data exchange boundary, the roles of the two buffers are exchanged.

```text
Before Switch:

Active   = Current Data
Inactive = Next Data

After Switch:

Active   = Next Data
Inactive = Previous Data
```

Double-buffering prevents the real-time communication engine from reading a data region while user application tasks are modifying the same region, which could otherwise result in a mixture of old and new data within one communication cycle.

## 8.4 Data Publication and Consistency

Buffer switching must ensure consistency of the data image.

If user application tasks have not completed data preparation, incomplete data must not be published to the real-time communication engine.

The specific semantics, switching timing, and concurrency protection mechanisms of APIs such as Commit or Publish will be determined in the API design chapter.

Double-buffering is a software implementation strategy. It is not a protocol-defined communication field or Frame structure.

---

# 9. Memory Organization and Resource Budgeting

## 9.1 Memory Components

The SRAM of the target chip must account for the following resources:

```text
SRAM
 ├── IA Data
 ├── OA Data
 ├── Process Image Buffer
 ├── Frame Buffer
 ├── DMA Buffer
 ├── RT Engine Stack
 ├── User Task Stack
 └── Other System Memory
```

IA Data and OA Data here represent internal software data images and mapping resources. They do not mean that two complete sets of data must be maintained simultaneously on the communication link.

The actual memory organization should be designed according to the hardware pipeline requirements of In-Flight Replacement, output preparation, and data consistency.

## 9.2 Memory Budgeting Principles

64 KB can be used as an example when discussing software architecture and memory organization. It is not a fixed memory requirement for MCRT.

It must not be interpreted as requiring 64 KB independently for IA and another 64 KB for OA.

Actual resource requirements depend on:

- Number of nodes;
- NPU length of each node;
- IA/OA mapping scale;
- Frame length;
- Output data preparation method;
- Double-buffering strategy;
- DMA buffering strategy;
- RTOS and user task stack space;
- SRAM capacity of the target MCU.

MCRT should minimize its own fixed protocol overhead and leave the majority of available data memory to user applications.

---

# 10. Real-Time Communication Engine and Hardware Implementation

## 10.1 Responsibilities of the Real-Time Engine

The real-time communication engine is responsible for:

- Continuous reception of upstream data;
- FrameHeader identification;
- NodeDataSegment positioning;
- NodeHeader parsing;
- IA/OA mapping;
- Output data preparation and replacement;
- Continuous downstream transmission;
- SEQ preservation;
- Error detection;
- AlarmFrame processing.

The real-time engine is not responsible for interpreting the application semantics of user NPU data.

## 10.2 Implementation Requirements for In-Flight Replacement

The real-time engine must incorporate data replacement into the continuous transmission path.

Basic implementation relationship:

```text
UART RX
   │
   ▼
Receive Pipeline
   │
   ▼
Header / Data Identification
   │
   ▼
Replacement Data Selection
   │
   ▼
UART TX
```

This represents the logical functional relationship. It does not mean that every step must be executed byte by byte in software.

Actual implementations may use hardware pipelines, DMA, buffering, dedicated real-time tasks, or other coordinated mechanisms.

The key requirements are:

- Reception and transmission must be able to operate in parallel.
- Replacement data must already be prepared when it is required for transmission.
- The implementation must not wait for complete Frame reception.
- The implementation must not wait for user application processing.
- Uncontrollable transmission gaps must not be introduced by software processing of individual fields.
- Transmission interruptions must be detected, and processing of invalid Frames must be stopped.

## 10.3 UART and DMA

MCRT does not mandate DMA, UART interrupts, or any specific MCU.

On low-cost MCUs, implementation approaches may be selected according to available hardware capabilities, including:

- UART interrupts;
- DMA;
- Coordinated RX and TX DMA;
- Hardware FIFO;
- Segmented pipelining;
- Receive and transmit buffers;
- Dedicated real-time processing tasks.

Ordinary UART RX DMA does not automatically provide seamless RX-to-TX forwarding.

On low-cost MCUs, segmented reception, extraction, replacement, and forwarding may be used. However, this implementation may introduce segment-processing gaps and timing jitter.

MCRT permits a certain degree of jitter, but transmission interruptions must be detected through timeout detection mechanisms.

When the agreed time window is exceeded, processing of invalid Frames must stop, and the implementation must enter the error-handling procedure.

**Segmented processing is one possible implementation approach. It must not be mistaken for a protocol definition.** The implementation must verify whether it satisfies the target transmission cycle and jitter requirements.

## 10.4 Isolation Between Application Tasks and the Real-Time Engine

User application tasks may operate in independent execution contexts to:

- Read received data;
- Execute application logic;
- Update application state;
- Prepare output data for the next cycle;
- Publish new data images.

The real-time communication engine uses already published data and does not wait for application tasks.

When application tasks execute slowly, they may affect the updating of output data for the next cycle. However, they must not directly block reception, replacement, and transmission of the current data stream.

## 10.5 Real-Time Performance Validation

Theoretical continuous transmission time must not be directly equated with actual communication cycle time.

Actual communication cycle time must account for:

- Physical-layer transmission time;
- FrameHeader identification time;
- Node reception and transmission latency;
- In-Flight Replacement latency;
- DMA configuration and switching time;
- Interrupt response time;
- Data mapping time;
- Buffer switching time;
- Number of nodes across the entire link.

Therefore, MCRT real-time performance must be determined through actual hardware testing.

Testing should record at least:

1. Transmission time at different baud rates;
2. Complete Frame cycle time with different numbers of nodes;
3. Single-node In-Flight Replacement latency;
4. Maximum and average cycle jitter;
5. Long-term operational stability;
6. Error interruption detection time;
7. Time required for an AlarmFrame to return to the Master.

Sub-millisecond communication capability is a design objective and must ultimately be supported by measured results.

## 10.6 Implementation Self-Testing and Measurement Requirements

MCRT does not specify the names, parameters, return structures, or implementation methods of specific self-test functions.

However, every MCRT implementation on a given chip/hardware platform must provide a callable In-Flight Replacement self-test or measurement entry point for power-on self-testing, factory testing, and protocol conformance testing.

The measurement must cover, at a minimum, the following conditions under the configured target baud rate, node count, NPU length, and IA/OA mappings:

- Maximum TX inter-byte gap;
- Single-node forwarding latency;
- Cycle jitter;
- Lost bytes, CRC errors, and timeout conditions.

Implementers may choose assembly, optimized C, DMA pipelining, or other implementation methods according to the UART FIFO, DMA, interrupt, and transceiver capabilities of the target MCU.

Assembly or equivalent optimization is a common implementation approach, but it is not a mandatory protocol requirement.

Whether an implementation satisfies In-Flight Replacement requirements must be determined by measured results.

The specific self-test function design, test data format, and pass criteria are defined by the implementer in the implementation documentation and test report. They are not part of the MCRT protocol fields or Frame structure.

---

# 11. API and User Application Interfaces

## 11.1 API Design Principles

The MCRT API provides communication configuration, mapping queries, and data access capabilities.

The API does not take over internal data management of the user's NPU.

Users may implement CRUD operations, data organization, application state machines, and other application logic according to their own NPU designs.

API design must distinguish between the real-time communication data path and the user application data preparation path. Execution of application APIs must not become a prerequisite for real-time forwarding.

## 11.2 Mapping Queries

The API must provide the ability to query the currently valid IA/OA mappings.

For example:

```c
get_map();
```

After mappings change, user applications must retrieve the currently valid mappings again rather than relying on previously valid identifiers that may have become invalid.

## 11.3 Data Access

User applications access input and output data through the Process Image or corresponding APIs.

Data access interfaces must distinguish between:

- IA data reading;
- OA data updating;
- Data publication;
- Mapping queries;
- Status queries.

Specific function names, parameters, return values, and concurrency protection rules will be defined in the API specification.

## 11.4 Independence of User Applications

MCRT does not specify whether the user's NPU implementation requires:

- Create;
- Read;
- Update;
- Delete;
- Data caching;
- Application-level validation;
- Application state machines.

CTRL manages control behavior at the MCRT communication layer. It does not manage specific CRUD operations within the user's NPU.

User applications may organize and update data according to their own data models. MCRT is only responsible for transmission and replacement according to the configured mapping relationships.

---

# 12. Testing and Validation Requirements

MCRT design objectives must be verified through repeatable testing.

## 12.1 Protocol Structure Testing

- FrameHeader parsing correctness;
- NodeId uniqueness;
- NodeXCount length calculation correctness;
- Fixed 6-Byte NodeHeader;
- Correct in-place STAT replacement;
- Correct in-place CTRL replacement;
- SEQ preservation and rollover;
- Reserved field compatibility;
- NPU boundary identification.

## 12.2 In-Flight Replacement Testing

- Parallel operation of reception and transmission;
- Correct replacement as the data stream passes through a node;
- No waiting for complete Frame reception;
- No waiting for user application processing;
- Replacement of input STAT semantics with output STAT semantics;
- Replacement of input CTRL semantics with output CTRL semantics;
- Different NPU lengths;
- Different IA/OA mappings;
- Continuous replacement across multiple nodes;
- Transmission stability as the number of nodes increases.

## 12.3 Data Consistency Testing

- Output data preparation;
- Process Image double-buffering;
- Data publication boundaries;
- Communication stability under high user application load;
- Data consistency while the real-time engine accesses data;
- Correctness after data mapping reconfiguration.

## 12.4 Error Testing

- UART data interruption;
- SPI data interruption;
- Timeout detection;
- Invalid Frame abortion;
- Alarm initiation delay;
- Merging of multiple alarm records;
- AlarmFrame forwarding;
- Successful return of the AlarmFrame to the Master.

## 12.5 Performance Testing

- Different baud rates;
- Different node counts;
- Different NPU lengths;
- Single-node In-Flight Replacement latency;
- Complete Frame communication cycle time;
- Maximum jitter;
- Long-term continuous operation;
- Real-time transmission performance under high application task load.

Test reports must clearly distinguish theoretical calculations, design objectives, and measured results.

Theoretical continuous transmission time must not be directly promoted as actual communication cycle time.

---

# 13. Version Management and Further Development

The current version establishes the basic MCRT communication architecture, Frame structure, NodeHeader structure, bidirectional data mapping, In-Flight Replacement principles, error propagation mechanism, and software implementation direction.

Subsequent specification development should build upon the established structure and should not arbitrarily change the fundamental architecture.

The following areas require further refinement:

1. STAT state transitions and combined semantics;
2. CTRL Opcode values and operation definitions;
3. AREA mapping configuration and runtime change rules;
4. AlarmFrame ErrorNumber encoding table;
5. Timeout detection time units and hardware implementation;
6. Specific timing constraints for In-Flight Replacement;
7. Real-time engine reference implementations for different MCU platforms;
8. API function definitions;
9. Actual hardware testing and performance data.

Further development of these details must follow the following principles:

**Define communication behavior first, then determine implementation methods. Ensure continuous data flow first, then optimize hardware resources. Prepare application data in advance; real-time communication must never wait for application processing.**

The core of MCRT is not to make users adapt to a fixed application data model. Instead, it provides a stable, deterministic, and low-cost data transmission foundation on which users can freely build their own devices and applications.

**The real-time capability of MCRT is not achieved by completing a single reception and transmission operation faster. It is achieved by continuously replacing data as it travels through the communication process.**