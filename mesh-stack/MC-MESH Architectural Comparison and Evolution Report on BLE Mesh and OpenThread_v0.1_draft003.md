# MC-MESH: Architectural Comparison and Evolution Report on BLE Mesh and OpenThread

**Version:** v0.1_draft003  
**Date:** 2026-12-06

**Author's Note:** This report primarily analyzes protocol architecture, resource requirements, network forwarding, device organization, and application-level collaboration. The architectural assessments in this report should not be treated as factual verification of implemented MC-MESH capabilities. Any MC-MESH figures relating to resource consumption, latency, network scale, and other performance metrics that have not been verified through actual compilation or testing are presented as design targets or mechanism analyses, not as measured results.

From the perspective of overall architecture and design philosophy, MC-MESH follows a different technical approach from BLE Mesh and OpenThread.

BLE Mesh and OpenThread build wireless networking systems around Bluetooth LE and IEEE 802.15.4, respectively. Both emphasize network automation, dynamic organization, and communication adaptability in response to topology changes. BLE Mesh uses Managed Flooding and also supports Directed Forwarding. OpenThread is based on IPv6 and uses dynamic routing and network topology maintenance mechanisms. These mechanisms improve network adaptability, but also introduce corresponding protocol complexity and resource overhead.

MC-MESH, by contrast, aims for medium-agnostic communication, decoupled device resources, and configurable network organization. It allows users to select network organization methods according to actual deployment scenarios: preconfigured topology is used by default to reduce runtime overhead; when mobility or dynamic path requirements exist, topology discovery, path establishment, and failure recovery can also be enabled.

Through resource mapping and native DSL rule-based collaboration, MC-MESH aims to bring functional resources provided by different devices, different manufacturers, and different communication media into a unified collaboration system.

As its architecture evolves toward Network UID, multi-network-domain organization, and IPv6 mapping, MC-MESH is also exploring the ability to scale from local networks to larger device clusters.

The following sections provide a comparative analysis of MC-MESH, BLE Mesh, and OpenThread.

---

## I. Enabling All Communicable Devices to Participate in Collaboration

MC-MESH is part of the MC protocol family.

The goal of the MC protocol is to enable communication and collaboration between devices, without making this capability dependent on any specific physical communication medium: any device capable of establishing communication should have the opportunity to participate in collaboration.

MC-MESH does not assume wireless communication and is not bound to any specific physical communication medium.

BLE Mesh is built on the Bluetooth LE communication system, while OpenThread is built on the IEEE 802.15.4 wireless networking system. Each builds its network protocol stack around a specific wireless communication technology.

MC-MESH starts from a different design premise: the communication medium is merely a carrier for data transmission. Network organization, message propagation, resource mapping, and device collaboration should not be restricted by any particular physical communication technology.

Therefore, MC-MESH aims to implement a **Medium-Agnostic network architecture**.

Provided that the link interface and protocol transmission requirements are satisfied, MC-MESH can connect to the following typical links and communication methods:

| Typical Link / Access Method | Application Scenario                                  |
| ---------------------------- | ----------------------------------------------------- |
| RS485                        | Industrial serial buses                               |
| RS422                        | Differential serial communication                     |
| UART                         | Point-to-point or custom serial links                 |
| CAN                          | Industrial and automotive communication buses         |
| Ethernet                     | Wired Ethernet                                        |
| SPI                          | Board-level and short-distance device interconnection |
| Wireless RF                  | Independent RF transceivers                           |
| BLE                          | Bluetooth wireless communication links                |
| Other communication methods  | Connected through the corresponding Link Adapter      |

Different links connect through the corresponding Link Interface / Link Adapter without changing the upper-layer network organization or collaboration logic.

This design provides three direct benefits:

### 1. Decoupling Network Architecture from Physical Media

MC-MESH does not need to redesign network topology, resource models, or device collaboration logic when the communication medium changes.

For example, the same device resources and collaboration rules can be deployed on an RS485 industrial bus or on a wireless RF network. What changes is the underlying link implementation, not the upper-layer collaboration logic.

### 2. Wired and Wireless Communication Can Be Selected According to Actual Requirements

Industrial environments can use RS485 or Ethernet. Home environments can use wireless RF. Low-cost sensors can use an MCU combined with an independent RF chip.

Devices using different communication media can connect to the same MC-MESH architecture through their respective links.

### 3. Different Physical Devices Can Participate in a Unified Collaboration System

MC-MESH does not require all devices to use the same MCU, RF chip, or physical communication technology.

As long as a device can participate in network communication through an appropriate link, it can be organized according to unified addressing, resource mapping, and collaboration rules.

Traditional industrial equipment, wireless sensors, smart home devices, and embedded controllers can all become functional units within a larger device collaboration system.

**MC-MESH is not another wireless Mesh protocol. It is a device networking and collaboration mechanism that does not depend on any specific communication medium.**

---

## II. Key Advantages of MC-MESH

### 1. Low Resource Consumption and Node Cost

- **BLE Mesh / OpenThread:** To provide network organization and communication adaptability, these protocols need to handle message buffering, forwarding control, neighbor discovery, and route maintenance. OpenThread is based on IPv6 and IEEE 802.15.4. FTD nodes undertake routing responsibilities and generally require more resources than MTD devices that do not perform routing. BLE Mesh is relatively lightweight, but its Managed Flooding mechanism increases RF activity and message-processing workload on Relay nodes. Actual power consumption depends on network density and forwarding configuration.

- **MC-MESH:** By default, it uses a preconfigured network organization method and does not require dynamic route discovery. Nodes only need to maintain the necessary resource mappings, priority queues, deduplication cache, and information about layers, upstream nodes, and network status.

The current RAM usage target for MC-MESH is **less than 10 KB**, including:

- A 256-bit bitmap deduplication cache, occupying 32 Bytes.
- A priority queue with a length of 8.
- Necessary resource mappings and network status information.

Actual memory consumption still needs to be confirmed through compilation and runtime testing. For industrial and agricultural sensors targeting low BOM costs, this represents an important design direction.

**Hardware cost examples:**

MC-MESH does not require the MCU and RF components to be integrated into the same SoC. The main controller and RF components can be selected independently.

| Hardware Component      | Example                         | Reference Price                                                    |
| ----------------------- | ------------------------------- | ------------------------------------------------------------------ |
| Integrated wireless SoC | Nordic nRF52840                 | Approximately ¥35                                                  |
| Standalone RF chip      | Silicon Labs SI4463             | Approximately ¥6                                                   |
| General-purpose MCU     | STM32 series                    | Depends on model and purchase volume                               |
| Low-cost MCU            | General-purpose entry-level MCU | Some models are available at prices of just a few tenths of a yuan |

**Note:** The prices above are purchasing references, not standardized market quotations. The nRF52840 integrates an MCU and 2.4 GHz wireless functionality and supports technologies such as BLE and Thread. The SI4463 is an independent RF transceiver that requires an external MCU. They are not direct replacements for each other.

MC-MESH can use either an integrated wireless SoC or a discrete architecture combining a low-cost MCU with an independent RF chip. Simple data acquisition, status reporting, and switch-control nodes do not need to bear the main-controller cost required by more complex applications. Nodes with more demanding functions can select higher-performance MCUs.

The cost flexibility of MC-MESH comes from the freedom to choose hardware architectures and components, rather than depending on a particular low-cost chip.

### 2. Decoupling Communication Messages from Physical Semantics

- **BLE Mesh / OpenThread:** BLE Mesh organizes device capabilities and operations through mechanisms such as Model, Element, and Opcode. OpenThread provides IPv6 network communication capabilities, while specific device semantics and application protocols are defined by upper-layer applications. When device models, business definitions, and application protocols differ between manufacturers, cross-ecosystem applications require corresponding protocol adaptation and semantic mapping.

- **MC-MESH:** Communication messages are decoupled from physical names and application semantics. The underlying layer only transmits resource addresses and values, not semantic information such as device names or physical meanings. Names and semantics are established through mapping relationships during configuration and no longer consume communication bandwidth at runtime.

The sender does not need to know what function an address represents, and the receiver does not need to understand its physical meaning. Device names and application semantics are handled through resource address mapping on the gateway and node sides.

For example, the gateway mapping table defines:

- C001 corresponds to "small switch".
- H003 corresponds to "temperature sensor".

The actual message only needs to express:

```text
C001 = 1
```

or:

```text
H003 = 30
```

The entire communication path only processes addresses and values, performing reads, comparisons, and writes. It does not need to parse device names or application semantics. Existing mature Modbus address and data-processing toolchains can be reused directly.

This design provides the following advantages:

1. The communication protocol is not bound to device models from specific manufacturers.
2. Different physical devices can participate in upper-layer rules through unified resource addresses.
3. Device names and application semantics do not need to repeatedly consume communication bandwidth.
4. Mature Modbus toolchains can be reused, reducing development and debugging costs.

### 3. Configurable Latency and Propagation Scope

- **BLE Mesh:** When using Managed Flooding, nodes configured as Relays participate in forwarding according to mechanisms such as TTL and message caching. The volume of message propagation in the network depends on the number of Relay nodes, network density, TTL, and duplicate message suppression mechanisms. BLE Mesh 1.1 introduced Directed Forwarding, which allows messages to be forwarded along established paths. This is a forwarding mechanism distinct from Managed Flooding.

- **OpenThread:** It uses dynamic routing, with unicast messages forwarded hop by hop according to routing paths. When the topology changes, link quality deteriorates, or network congestion occurs, route maintenance and path adjustment may increase communication latency.

- **MC-MESH:** It uses a configurable layered propagation mechanism. Since node relationships can be configured in advance, dynamic discovery of the complete network topology is not required by default at runtime. Users can configure the propagation scope and per-layer operational delays according to the actual network structure.

For example, design parameters can be configured to increase by 30–100 ms per layer, producing a progressive propagation effect similar to ripples spreading outward through water.

MC-MESH does not require every node to participate in forwarding. Additional layers can be configured for areas that need coverage, while nodes that do not need to forward messages can be configured to receive data only. The propagation scope is determined by network configuration, avoiding indiscriminate forwarding by all nodes.

These latency parameters are mechanism design and configuration targets, not evidence of measured results. Actual latency will still be affected by wireless channel contention, retransmissions, channel occupancy, and node processing time.

The distinguishing feature of MC-MESH is that propagation relationships and latency control parameters can be explicitly configured, making network behavior easier for deployment personnel to understand and manage.

### 4. Cross-Node Function Composition and Decoupling of Atomic Functions

- **Limitations of Matter / SIG Mesh:** Matter's Endpoint and Cluster, and SIG Mesh's Element and Model, each provide their own methods for organizing device functions. These models can describe device capabilities and provide direct control, but the protocols themselves do not provide general-purpose business rule collaboration across devices and manufacturers. Cross-device application interactions usually need to be implemented by upper-layer applications or platforms.

- **Advantages of MC-MESH:** MC-MESH uses a five-layer resource model to decouple atomic functions. Service is the functional organization concept, while Node is the physical carrier. The gateway combines functions distributed across different nodes through a resource mapping table.

This provides decoupling in three dimensions:

**Hardware decoupling (upgrading legacy equipment)**

An older light fixture may only support switching. After adding an external smart dimming module (Node B), the gateway can combine the switch resource on Node A with the brightness resource on Node B, logically forming a smart light with both switching and dimming capabilities, without replacing the entire fixture.

**Software decoupling (custom functions)**

Physical boundaries are no longer restrictive. Users can directly define rules:

```text
IF DoorSensor(X) > 1 THEN
    CeilingLight(Y) = 1,
    AirConditioner(Z) = 1
```

A physical four-channel switch can also be redefined according to user preferences. For example, the first channel can be assigned to the entrance light, while the second can be defined as a master switch that turns off all power when leaving home. Physical channels are no longer locked to fixed application functions.

**Product decoupling (simplifying hardware)**

Manufacturers only need to mass-produce standardized functional modules, such as doorbell modules, temperature and humidity modules, and dimming modules. When customers need a "doorbell with a light and temperature display", multiple modules can be combined through the gateway's resource mapping, without the need to develop a dedicated all-in-one device.

MC-MESH separates physical devices from the functional combinations required by users. Devices provide capabilities, the gateway organizes resources, and rules drive collaboration.

MC-MESH natively integrates **DSL-Stack** as a mandatory component for cross-node rule collaboration. DSL-Stack is designed as an independent software architecture, but it is not an optional feature within MC-MESH.

---

## III. Limitations, Strategic Trade-Offs, and Architectural Evolution

MC-MESH is not a universal solution. Its design constraints define the boundaries of its applicability in certain scenarios, while also providing room for on-demand configuration and evolution.

### 1. Mobility: Enable Topology Discovery and Path Reorganization as Needed

#### 1.1 Initial Constraint

By default, preconfigured layers and upstream relationships are used. If a node moves and the original link relationships can no longer be maintained, the topology may become disconnected.

#### 1.2 Evolution Approach (1): Dynamic Topology and Path Reorganization

If an application scenario requires nodes to move over a relatively large area, such as asset tags or mobile robots, topology discovery and path reorganization mechanisms can be enabled.

MC-MESH can establish reachability relationships between nodes through topology discovery, identify available paths, and enable Direct Forwarding.

Subsequent communication will preferentially follow established paths. Only when node movement causes an existing path to fail or communication to be interrupted will the topology be reorganized (Re-organize) to identify a new available path.

The trade-off is that topology discovery and path reorganization require additional network maintenance overhead. Path failures will also introduce some recovery latency.

This is a design approach that exchanges topology maintenance for mobility flexibility and reduces continuous forwarding overhead through path reuse.

#### 1.3 Evolution Approach (2): Movement of Nodes Within the Same Layer

If only local node mobility needs to be supported, these nodes can be configured within the same layer.

Nodes within the same layer are topologically equivalent and do not depend on fixed relative positions. Therefore, they can move within that layer. The hierarchical relationships between layers remain stable, while node positions within a layer can change.

### 2. Native IP: Included in the Future Evolution Roadmap

- **Initial constraint:** The current implementation uses a private address space. Nodes cannot directly participate in external IP communication as IPv6 network nodes. Address mapping and protocol conversion through a gateway are required.

- **Evolution approach:** Future versions may consider mapping MC-MESH node addresses to IPv6 addresses on the gateway side. For example, a node identifier could be mapped to the lower 32 bits of an IPv6 address, allowing nodes to retain a minimal private addressing scheme internally while IPv6 interoperability is implemented at the gateway boundary.

### 3. Ecosystem and Barriers to Adoption

MC-MESH is intended to adopt the **MIT License**. The protocol will be open and free to use, without commercial certification barriers.

Through open protocol specifications and an implementation ecosystem, MC-MESH aims to reduce the integration costs for developers and device manufacturers.

---

## IV. Comparison of Core Mechanisms and Configurability

The defining characteristic of MC-MESH is configurability.

Rather than pursuing extreme "minimum" or "maximum" values for individual metrics, it gives deployment personnel control over network organization and forwarding. The network structure is determined according to the actual physical environment and application requirements.

### Table 1: Comparison of Core Mechanisms

| Dimension                                | MC-MESH                                                                                                                                   | BLE Mesh                                                                                                  | OpenThread                                                                     |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Communication medium                     | Medium-agnostic; no restriction to wired or wireless                                                                                      | Bluetooth LE                                                                                              | IEEE 802.15.4                                                                  |
| Topology model                           | Manual configuration of layers and upstream relationships by default; topology discovery and path reorganization can be enabled as needed | Based on Managed Flooding; also supports Directed Forwarding                                              | Dynamic Mesh topology, with network routes maintained by Routers               |
| Forwarding decision                      | Determined by layers, upstream relationships, and path configuration; supports Direct Forwarding after path establishment                 | Relays determine whether to forward according to forwarding conditions; supports directed path forwarding | Forwarding to the next hop according to routing information                    |
| Forwarding scope                         | Determined by layer, upstream relationship, and path configuration                                                                        | Determined by TTL, Relay configuration, and forwarding mechanisms                                         | Determined by routing tables and the destination node's location               |
| Configuration cost                       | Requires configuration of layers, upstream nodes, and network parameters; topology discovery can be enabled as needed                     | High degree of automation in device commissioning and network organization                                | Automatic network formation and route maintenance                              |
| Runtime complexity                       | The default mode targets lightweight memory operations; dynamic topology mode introduces corresponding maintenance overhead               | Includes message caching, deduplication, and forwarding control                                           | Includes route maintenance, neighbor management, and network state maintenance |
| Open licensing and product certification | MIT License; no certification barrier for protocol use                                                                                    | Bluetooth SIG product qualification and related requirements                                              | Thread Group membership and product certification requirements                 |
| IPv6                                     | Gateway-side IPv6 address mapping is planned                                                                                              | Does not natively provide an IPv6 network layer                                                           | Native IPv6 support                                                            |
| Application layer                        | Resource addresses and native DSL rule collaboration                                                                                      | Mesh Model                                                                                                | Compatible IP application-layer protocols                                      |
| Ecosystem interoperability               | Cross-protocol interoperability through resource mapping and gateway adaptation                                                           | Bluetooth Mesh device model ecosystem                                                                     | Thread networking and upper-layer ecosystems such as Matter                    |

**Note:** Direct Forwarding refers to MC-MESH forwarding subsequent messages directly along an established path after topology discovery has identified and established an available path. If the path fails, the topology is reorganized. This differs from the forwarding method used under the default preconfigured topology. BLE Mesh 1.1 also supports Directed Forwarding, so BLE Mesh should not be simplified as always using indiscriminate flooding.

### Table 2: Forwarding Behavior Comparison in a 100-Node Scenario

| Scenario                                                                | MC-MESH                                                                                                                                                 | BLE Mesh                                                                                                             | OpenThread                                                                               |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| All nodes directly reachable, all in Layer 2                            | Direct communication within the same layer; relaying depends on configuration                                                                           | Managed Flooding; Relay nodes forward according to configured rules                                                  | Unicast forwarding hop by hop according to routing tables                                |
| All nodes directly reachable, some nodes also serving as upstream nodes | Upstream nodes can be configured to control forwarding scope                                                                                            | Relay nodes can be configured; actual forwarding volume depends on network conditions                                | Router nodes undertake routing and forwarding                                            |
| Two-layer topology (Layer 2 + Layer 3)                                  | Propagation controlled by layer and upstream relationships                                                                                              | Depends on Relays, TTL, or directed forwarding paths                                                                 | Forwarding hop by hop according to dynamic routing                                       |
| Multi-layer topology (Layers 2–5)                                       | Progressive propagation according to topology configuration, with controllable forwarding scope                                                         | Determined by forwarding mechanisms and network configuration                                                        | Determined by routing relationships and actual paths                                     |
| Edge nodes receive only, without forwarding                             | Can be configured to receive only and not participate in forwarding                                                                                     | Non-Relay nodes do not undertake Relay forwarding                                                                    | MTD end devices do not undertake Router routing and forwarding                           |
| Node count increases from 10 to 100                                     | Forwarding volume mainly depends on layers, upstream relationships, and actual paths; it does not need to increase proportionally with total node count | Forwarding volume is affected by Relay count, topology, TTL, message duplication, and directed forwarding mechanisms | Unicast forwarding volume mainly depends on path hop count, not total network node count |

**Note:** The table describes protocol mechanisms and design characteristics, not measured results from an actual 100-node deployment. Actual forwarding counts are also affected by network topology, node distribution, message destinations, forwarding configuration, and link quality. Different protocols cannot be assigned uniform fixed forwarding counts without considering specific deployment conditions.

**Key differences:**

- **BLE Mesh:** Based on Managed Flooding, with propagation controlled through mechanisms such as Relay configuration, TTL, and Directed Forwarding. Its advantage is a high degree of network organization automation, making it suitable for wireless networks with significant topology changes.

- **OpenThread:** Uses dynamic routing, with unicast communication forwarded hop by hop along routing paths. It generally does not require network-wide flooding. The trade-off is the need to maintain network topology, neighbor relationships, and routing state.

- **MC-MESH:** Gives deployment personnel control over network organization through configuration. By default, it uses preconfigured topology to reduce runtime overhead. When dynamic capabilities are required, topology discovery and path reorganization can be enabled. Its core objective is not simply to reduce forwarding, but to align forwarding scope and network organization with actual physical requirements.

### Table 3: Summary of Core Characteristics

| Protocol   | Core Characteristics                                                                                              | One-Sentence Positioning                                                                                         |
| ---------- | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| MC-MESH    | Medium-agnostic; configurable network organization and forwarding scope; supports path reuse and failure recovery | Configure the network organization required by the actual deployment scenario                                    |
| BLE Mesh   | Managed Flooding, with Relay configuration and directed forwarding support                                        | High degree of automation, suitable for wireless networks with larger device populations and changing topologies |
| OpenThread | IPv6 dynamic routing, with hop-by-hop forwarding according to routing paths                                       | Automatic route selection and standardized IP networking capabilities                                            |

---

## V. Summary of Applicable Scenarios

### 1. Comparison of Applicable Scenarios

| Scenario                                    | MC-MESH                                          | BLE Mesh                           | OpenThread                         |
| ------------------------------------------- | ------------------------------------------------ | ---------------------------------- | ---------------------------------- |
| All nodes directly reachable, small network | ✅ Optimal                                        | ⚠️ Usable                          | ✅ Good                             |
| All nodes directly reachable, large network | ✅ Good (Direct Forwarding)                       | ⚠️ Higher forwarding overhead      | ✅ Good                             |
| Multi-hop, known physical locations         | ✅ Good (manually configured layers)              | ✅ Usable                           | ✅ Good                             |
| Multi-hop, unknown locations / mobile nodes | ✅ Requires topology discovery and reorganization | ✅ Usable                           | ✅ Good                             |
| Requires sequential propagation by layer    | ✅ Native support                                 | ❌ Not available                    | ❌ Not available                    |
| Requires cross-node rule collaboration      | ✅ Native support                                 | ❌ Not available                    | ❌ Not available                    |
| No certification barriers desired           | ✅ No certification barrier                       | ❌ Certification requirements apply | ❌ Certification requirements apply |
| Requires direct IPv6 connectivity           | ⚠️ Planned support                               | ❌ Not available                    | ✅ Native                           |
| Requires ecosystem interoperability         | ⚠️ Requires protocol adaptation                  | ✅ Bluetooth ecosystem              | ✅ Thread ecosystem                 |
| Debugging friendliness                      | ✅ Explicitly visible topology                    | ⚠️ More complex forwarding state   | ⚠️ More complex routing state      |

### 2. Enabling Existing Devices to Participate in Collaboration Through Resource Address Mapping

MC-MESH uses resource address mapping to solve the problems of integrating existing devices and combining their functions.

MC-MESH does not require communication nodes to understand the physical semantics of devices. It only transmits resource addresses and values. What a device is, and what a resource represents, are determined through mapping on the gateway side.

This means traditional devices do not need to change their existing functions or be redesigned around a complex new device model to connect to a new device collaboration network.

For example, a traditional RS485 industrial device supporting Modbus RTU can be integrated into a new device network by adding an appropriate Modbus access node or wireless Modbus slave module and configuring its resource addresses.

The gateway can directly configure a rule:

```text
IF H003 > 80 THEN C001 = 1
```

The node only performs resource reads and writes. It does not need to know that H003 represents temperature, or which manufacturer's relay is controlled by C001.

The device can remain unchanged, while its capabilities can be recombined.

### 3. Native Rule Collaboration: Enabling Autonomous Collaboration Between Different Devices

Protocols such as SIG Mesh and Matter do not provide native, general-purpose rule collaboration across devices.

Device models, attributes, and operations are not equivalent to cross-device resource composition, condition evaluation, and coordinated execution.

For example, automatically turning on an air conditioner when the temperature exceeds 30°C is a cross-node application rule, not a capability natively provided by the aforementioned protocols.

MC-MESH incorporates resource mapping and DSL-Stack into its protocol architecture. Resource mapping organizes functional resources provided by different nodes, while DSL-Stack implements rule definition, parsing, management, and execution.

As a result, MC-MESH natively supports rule-based collaboration between capabilities provided by different nodes and different manufacturers.

### 4. Protocol-Level Timed Propagation: Enabling Devices to Execute in Sequence

Protocols such as SIG Mesh and Matter do not provide the same protocol-level, layer-by-layer timed propagation capability as MC-MESH.

MC-MESH can configure propagation order and operational delays through layer settings. For example, with `Delay=5s`:

- The first layer receives the command, waits 5 seconds, executes the operation, and then forwards it.
- The second layer receives the command, waits 5 seconds, executes the operation, and then forwards it.
- The third layer continues executing according to the same rule.

This creates a sequential timing chain that progresses layer by layer.

The 5-second interval is an explicitly configured per-layer operational delay at the protocol level, not the wireless signal transmission delay. It can be used for staggered startup, zone-based control, sequential wake-up, and coordination across multiple areas.

---

## Conclusion

The value of the Internet of Things is not merely connecting devices to a network. It is enabling different devices to connect, combine, and collaborate autonomously at sufficiently low cost.

These costs include hardware development and design, software platform development, protocol conversion and adaptation, functional expansion, as well as the resulting system integration and long-term maintenance costs.

MC-MESH aims to address precisely these costs:

It does not restrict communication media, bind devices to fixed functions, or depend on unified manufacturer-specific models. Through resource mapping and native rule collaboration, it enables capabilities provided by different devices to be freely combined.

**Make device integration simpler, make functional composition more flexible, and make device-to-device collaboration no longer dependent on complex platform integration.**