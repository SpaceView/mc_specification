# MC-MESH Protocol Draft v0.1
## Mesh Message Processing and Forwarding Rules

### 1. Overview

This document defines the detailed rules for message processing and forwarding at the Mesh layer of the MC-MESH protocol.

The Mesh forwarding layer is the core technical challenge of the protocol. In a static network environment where physical node locations are known, it must address three fundamental problems:

1. **Message storms:** Broadcast flooding causes network congestion.
2. **Path contention:** Multiple paths forward messages simultaneously, resulting in conflicts.
3. **Real-time performance:** Control commands require low latency, while status reports require reliable delivery.

MC-MESH implements a controllable, predictable, and low-overhead Mesh forwarding layer through a combination of **layered topology, message buffering queues, priority evaluation, random timeouts, and preemption mechanisms**.

**Note:** This document is completely decoupled from all other parts of the protocol. A node determines how to forward a message solely based on whether it was received from an upstream or non-upstream node, and on the message's operation code (Opcode). It does not need to parse specific Modbus function codes or resource semantics.

### 2. Design Goals and Constraints

#### 2.1 Design Goals

- **No message storms:** Each node forwards a given message only once.
- **Optimal paths:** Messages are forwarded along the configured layer tree without detours.
- **Low latency:** Messages from upstream nodes are forwarded with zero waiting time; messages from non-upstream nodes wait for no more than one random timeout.
- **Predictable behavior:** Behavior is determined by static configuration and does not depend on complex dynamic route discovery.
- **Easy debugging:** Node status can be dumped, and queue contents can be inspected.
- **Low resource consumption:** Suitable for 32-bit MCUs, with controllable RAM usage.

#### 2.2 Constraints

- **Known physical locations:** Layers and upstream node lists are manually configured during installation.
- **No clock synchronization required:** The chip's 1 ms Tick is sufficient for millisecond-level timing accuracy.
- **No global routing table required:** Each node only needs to know its own upstream and downstream nodes.
- **Static topology:** Configuration is performed once, with no overhead from dynamic discovery.

### 3. Topology Model: Layered Structure

#### 3.1 Layer Definitions

Taking the gateway as the center, layers are defined according to physical or logical distance:

- **Layer 1:** The gateway, which is unique.
- **Layer 2:** Nodes that communicate directly with the gateway.
- **Layer N:** Nodes that reach the gateway through forwarding by Layer N-1.

#### 3.2 Upstream and Downstream Relationships

During configuration, each node must explicitly define its own layer, its list of upstream nodes (3–5 nodes), and its list of downstream nodes (discovered automatically or configured manually).

```mermaid
graph TD
    GW["Gateway<br/>Layer 1"] --> A["Node A<br/>Layer 2"]
    GW --> B["Node B<br/>Layer 2"]
    GW --> C["Node C<br/>Layer 2"]

    A --> D["Node D<br/>Layer 3"]
    A --> E["Node E<br/>Layer 3"]

    B --> F["Node F<br/>Layer 3"]
    B --> G["Node G<br/>Layer 3"]

    C --> H["Node H<br/>Layer 3"]
    C --> I["Node I<br/>Layer 3"]
```

### 4. Message Model and Priorities

#### 4.1 Message Types

The Mesh layer recognizes only three application operation codes:

- **GET:** Read request.
- **SET:** Write request.
- **EVENT:** Status change notification, including both passive and active reporting.

#### 4.2 Message Priorities

To ensure real-time performance, a node calculates the priority immediately upon receiving a message. There are five priority levels:

| Priority | Type | Source | Description |
|---|---|---|---|
| P0 (Highest) | EVENT | Upstream | Real-time status change; must be forwarded first |
| P1 | SET | Upstream | Upstream control command |
| P2 | GET | Upstream | Upstream query request |
| P3 | EVENT | Non-upstream | Remote status change; forwarding may be delayed |
| P4 (Lowest) | SET / GET | Non-upstream | Remote control/query request; may be discarded to preserve real-time performance |

### 5. Node Data Structures and States

#### 5.1 Node Logical Units

Each node maintains internal modules for identity information, upstream and downstream node lists, message queues, deduplication cache, timeout management, and statistics.

#### 5.2 Message Queue Entries

Each node maintains a message buffer queue sorted by priority. Each queue entry contains:

- `msg_id`: Unique message ID
- `src_uid / src_addr`: Source node address
- `opcode`: Operation code
- `priority`: P0–P4
- `from_upstream`: Whether the message came from an upstream node
- `arrival_tick`: Arrival time
- `payload`: Message payload

#### 5.3 Forwarding State Machine

For message forwarding, a node is in exactly one of the following four states:

- **IDLE:** No message is pending for transmission.
- **WAITING:** A non-upstream message has been queued, and its random timeout countdown is in progress.
- **SENDING:** The physical layer is transmitting. Transmission cannot be interrupted.
- **FORWARDED:** Transmission has just completed; the node is waiting for the queue to become empty or for new messages.

### 6. Message Reception and Forwarding Rules (Core Process)

#### 6.1 Message Reception and Enqueuing

After receiving a packet, a node performs the following operations in sequence: CRC validation, header parsing, deduplication check, priority calculation, priority-based queue insertion, and queue reevaluation.

```mermaid
flowchart TD
    Rx[Message Received] --> CRC{CRC Check}
    CRC -- Failed --> Drop[Discard, Increment Counter]
    CRC -- Passed --> Dedup{Deduplication Check}
    Dedup -- Already Exists --> Drop
    Dedup -- Not Found --> Prio[Calculate Priority P0-P4]
    Prio --> Enqueue[Insert into Queue by Priority]
    Enqueue --> Eval[Reevaluate Queue]
```

#### 6.2 Discard Policy When the Queue Is Full

When the queue is full, messages are discarded in ascending order of priority. P0 and P1 messages must never be discarded:

1. Discard P4 first (non-upstream SET/GET).
2. Then discard P3 (non-upstream EVENT).
3. Then discard P2 (upstream GET).
4. If all queued messages are P0/P1, reject the new message or overwrite the oldest message of the same type.

---

### 7. Reevaluation and Preemption Mechanism

Every time a new message is enqueued, a transmission completes, or a timeout expires, the node triggers a **reevaluation**:

```mermaid
flowchart TD
    Eval[Reevaluate Queue] --> Empty{Queue Empty?}
    Empty -- Yes --> SetIdle[State = IDLE]
    Empty -- No --> GetTop[Get Highest-Priority Message at Queue Head]

    GetTop --> State{Current State}

    State -- IDLE --> IsUp1{From Upstream?}
    IsUp1 -- Yes --> Send[Transmit Immediately]
    IsUp1 -- No --> Wait[Start Random Timeout]

    State -- WAITING --> IsPreempt{Is New Message Higher Priority?}
    IsPreempt -- Yes --> Preempt[Preempt: Reset Timer / Replace Queue Head]
    IsPreempt -- No --> KeepWait[Continue Waiting]

    State -- SENDING --> NoInt[Cannot Be Interrupted; Continue Transmission]

    State -- FORWARDED --> Pop[Remove Previous Queue Head and Reevaluate]
```

**Preemption rule:** Preemption occurs only when the priority of a newly enqueued message is significantly higher than that of the message currently waiting, and specific conditions are met (for example, a transition from non-upstream to upstream, or from a lower-priority upstream message to a higher-priority upstream message).

### 8. Random Timeout Mechanism (Core Anti-Storm Mechanism)

#### 8.1 Why Random Timeouts Are Needed

If a non-upstream node forwards a message immediately upon receiving it, it may transmit simultaneously with an upstream node, causing physical-layer conflicts and broadcast storms.

The purpose of introducing random timeouts is to make messages propagate outward from the gateway like ripples in water.

#### 8.2 Timeout Formula

```text
Timeout = MIN_DELAY + layer * LAYER_STEP + random(0, RANDOM_RANGE)
```

- **MIN_DELAY:** Base delay (30 ms by default), ensuring that upstream messages have time to arrive first.
- **layer * LAYER_STEP:** Incremental delay by layer (10 ms per layer by default). The farther a node is from the gateway, the longer it waits.
- **random(0, RANDOM_RANGE):** Random jitter (70 ms by default), preventing nodes in the same layer from transmitting simultaneously.

```mermaid
graph TD
    subgraph Layer 1
        GW[Gateway T=0ms]
    end
    subgraph Layer 2
        A[Node A T=30~100ms]
        B[Node B T=30~100ms]
    end
    subgraph Layer 3
        D[Node D T=40~110ms]
        E[Node E T=40~110ms]
    end

    GW -->|Immediate| A
    GW -->|Immediate| B
    A -->|Wait for Timeout| D
    B -->|Wait for Timeout| E
```

#### 8.3 Random Number Generation Algorithm

The chip Tick and node UID are used as the seed:

```c
seed = tick ^ node_uid
seed = seed * 1103515245 + 12345
delay = MIN_DELAY + layer * LAYER_STEP + (seed % RANDOM_RANGE)
```

This ensures a random distribution of delays across different nodes and different times, without requiring a hardware random number generator.

### 9. Complete Forwarding State Machine

The node's state transitions are shown below:

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> SENDING : Receive Upstream Message
    IDLE --> WAITING : Receive Non-Upstream Message

    WAITING --> SENDING : Timeout Expires
    WAITING --> WAITING : Higher-Priority Preemption; Reset Timer

    SENDING --> FORWARDED : Transmission Complete

    FORWARDED --> IDLE : Queue Empty
    FORWARDED --> SENDING : Queue Contains Upstream Message
    FORWARDED --> WAITING : Queue Contains Non-Upstream Message
```

### 10. Transmission Mechanism and Non-Interruptibility

#### 10.1 Protection During Transmission (SENDING)

Once the physical layer starts transmitting (SENDING state), interruption is strictly prohibited. This is because:

- Interruption would result in an incomplete radio frame, inevitably causing CRC validation to fail at the receiver.
- The cost of retransmission is far higher than waiting for the current transmission to complete (which usually takes only milliseconds).

#### 10.2 Transmission Timeout Protection

To prevent hardware deadlocks, a `SEND_TIMEOUT` is introduced (100 ms by default). If transmission exceeds this duration, it is forcibly terminated and the node enters the FORWARDED state.

---

### 11. Deduplication Cache (SEEN CACHE)

#### 11.1 Cache Mechanism

Each node maintains a FIFO cache with a capacity of 256 entries, recording the `msg_id` and recording time `seen_tick` of recently processed messages.

Any duplicate packet received is discarded immediately to prevent loops and redundant forwarding.

#### 11.2 TTL-Based Expiration and Eviction

Expired entries are scanned and cleared every 5 seconds (`CACHE_TTL`). If the cache is full, the oldest entry is evicted.

### 12. Time Base: Chip Tick

#### 12.1 Monotonic Increment and Overflow Handling

Each node relies solely on a 1 ms timer interrupt to provide the Tick value.

All time-difference calculations use unsigned subtraction:

```c
diff = now - then;
```

By taking advantage of two's-complement arithmetic, unsigned subtraction continues to produce the correct positive time difference even when the Tick counter overflows (for example, when a 32-bit counter wraps from `0xFFFFFFFF` back to `0`).

#### 12.2 Timeout Detection

To determine whether a timeout has occurred, it is sufficient to compare whether `(now - timeout_tick)` exceeds the configured threshold. No global clock synchronization is required.

### 13. Quick Reference for Configuration Parameters

| Category | Parameter | Recommended Value | Description |
|---|---|---|---|
| Time | `TICK_PERIOD_MS` | 1 ms | Tick period |
| | `MIN_DELAY` | 30 ms | Lower bound of random timeout |
| | `LAYER_STEP` | 10 ms | Additional delay per layer |
| | `RANDOM_RANGE` | 70 ms | Random jitter range |
| | `CACHE_TTL` | 5000 ms | Deduplication cache expiration time |
| | `SEND_TIMEOUT` | 100 ms | Radio transmission timeout protection |
| Capacity | `QUEUE_SIZE` | 8 | Message buffer queue length |
| | `SEEN_CACHE_SIZE` | 256 | Number of deduplication cache entries |
| | `UPSTREAM_MAX` | 5 | Maximum number of upstream nodes |
| Priority | `P0 ~ P4` | - | Upstream EVENT > Upstream SET > Upstream GET > Non-upstream EVENT > Non-upstream SET/GET |

### 14. Comparison with Mainstream Mesh Protocols

| Feature | BLE Mesh | OpenThread | MC-MESH |
|---|---|---|---|
| Topology | Unstructured flooding | Dynamic Mesh | Static layered tree |
| Forwarding decision | Forward immediately upon reception | Consult routing table | Upstream priority + random timeout |
| Anti-storm mechanism | Cache-based deduplication | Routing table | Cache-based deduplication + directed forwarding + layer-based timeout |
| Configuration | Automatic (Managed Flooding) | Automatic (MLE) | Manual configuration |
| Optimal path | Not guaranteed | Guaranteed | Guaranteed |
| Latency | Unpredictable | Unpredictable | Controllable, increasing layer by layer |
| Resource consumption | Medium | High | Low |
| Applicable scenarios | General-purpose | General-purpose | Known physical locations and controllable deployments |

### 15. Potential Future Extensions

- **Dynamic layer adjustment:** The gateway automatically issues layer adjustment commands based on signal strength.
- **Multi-path redundancy:** Switch to a backup node in the same layer when an upstream node fails, or allow another node in the same layer to temporarily take over.
- **Security mechanisms:** Introduce message encryption, node authentication, and anti-replay protection.
- **IPv6 support:** Nodes maintain short addresses internally, while the gateway implements address mapping and interconnection with IPv6.

---

This document serves as the Mesh message forwarding specification for **MC-MESH Protocol Draft v0.1**. Node-side firmware can be implemented entirely based on the finite state machine (FSM) defined in this specification, remaining fully decoupled from upper-layer applications and resource models.