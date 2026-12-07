# MCRT — Technical Background and Commercial Value V1.0

**MCRT — MC Serial Bus Real-Time Transport Protocol**

**Real-time performance comes from prior determination, not reactive response.**

---

## 1. Why We Need to Revisit Real-Time Communication

With the development of robotics, smart manufacturing, new energy systems, intelligent buildings, and AIoT, the relationships between devices are undergoing a fundamental change.

Traditionally, devices have primarily been responsible for data acquisition, status reporting, and receiving control commands. Communication systems have mainly served as a means of data transmission.

In next-generation intelligent devices, however, an increasing number of devices need to participate directly in coordinated operations:

- Sensors need to deliver data to actuators in a timely manner.
- Multiple execution units need to coordinate their actions according to unified timing requirements.
- Controllers need to obtain complete device status information within defined time periods.
- Distributed devices need to exchange data within predictable time limits.

These requirements place new demands on communication systems.

Communication is no longer simply about delivering data successfully. It must also ensure that data exchange is completed within specified time constraints, with predictable timing behavior.

This is precisely the problem that real-time communication is designed to solve.

## 2. What Is Real-Time Communication?

Real-Time Communication does not simply mean extremely fast communication. It means that a communication system can complete data exchange within defined time constraints, with predictable latency and timing variation.

For example, suppose a control system requires one complete data exchange every 1 ms.

If one exchange takes 0.8 ms, the next takes 0.9 ms, and the following one takes 3 ms, the system cannot be considered compliant with the 1 ms real-time requirement, even if its average performance is very fast.

The reason is straightforward: the third data exchange has already exceeded its specified deadline.

Therefore, the essence of real-time communication is not average speed, but:

**Completing data exchange within defined time limits while maintaining predictable worst-case behavior.**

Evaluating real-time communication requires more than looking at the nominal interface speed. Other important factors include:

- Data exchange cycle time;
- Worst-case transmission latency;
- Cycle jitter;
- Number of nodes and total data volume;
- The impact of communication load variations on timing determinism.

## 3. Existing Real-Time Communication Technologies

Several mature technological approaches to real-time communication have already emerged.

These technologies should not be viewed simply as different speed levels. They address different requirements in terms of application scale, real-time performance, hardware cost, and system complexity.

| Technology | Core Mechanism | Primary Positioning |
|---|---|---|
| CAN / CANopen | Message arbitration, with mechanisms such as PDO and SYNC | Low-cost embedded real-time communication |
| POWERLINK | Time-slot-based scheduling | Industrial real-time communication |
| Sercos III | Cyclic real-time communication and synchronized control | Industrial motion control |
| PROFINET IRT | Isochronous real-time communication and time scheduling | High-precision industrial control |
| EtherCAT | Processing on the fly, cyclic data exchange, distributed clocks | High-performance industrial real-time communication |
| CC-Link IE TSN | Deterministic network communication based on TSN | Industrial real-time networking |

The technologies listed above are representative approaches, not an exhaustive list.

Among them, CANopen and EtherCAT represent two particularly important technological directions.

### 3.1 CANopen: Low-Cost Embedded Real-Time Communication

CANopen is a higher-layer communication protocol built on the CAN bus and is widely used in embedded control devices.

It is by no means a non-real-time communication protocol. Through mechanisms such as PDO and SYNC, CANopen supports cyclic data exchange and can satisfy the real-time requirements of many low-data-rate control applications.

However, its communication model has one clearly defined characteristic:

**All devices share the same bus, and data is transmitted sequentially, one message at a time.**

For example, consider a bus with three devices:

- Device A: Transmits sensor data;
- Device B: Transmits motor status;
- Device C: Transmits control commands.

If all three devices are ready to transmit simultaneously, they cannot occupy the bus at the same time. Instead, they compete for bus access through message identifier arbitration. Messages with higher priority are transmitted first, while the others must wait.

This creates several direct consequences:

1. Only one message can occupy the bus at any given time. Data from multiple devices must therefore be transmitted sequentially.
2. As the amount of data increases, the number of messages also increases. Bus occupancy grows, leaving less available transmission time for other devices.
3. Priority determines which message is transmitted first, but it cannot enable all devices to complete data exchange simultaneously. Low-priority messages may experience prolonged waiting times.
4. Every message also carries overhead, including arbitration fields, control fields, CRC, acknowledgment, and inter-frame spacing. Only part of the transmitted bits are available for actual application data.

This is what bus utilization means in practice:

**The more data that needs to be transmitted over the bus, the less transmission time remains available to each device.**

As the bus approaches saturation, waiting times for low-priority messages increase significantly, and some messages may even fail to complete transmission within their scheduled cycles.

Therefore, CANopen is well suited to low-cost, low-data-rate embedded real-time control. However, as the number of nodes, data volume, and exchange frequency continue to increase, sequential message transmission, protocol overhead, and bus contention become important performance limitations.

### 3.2 EtherCAT: High-Performance Industrial Real-Time Communication

EtherCAT represents a different technological direction.

It employs Processing on the Fly, allowing data to be read or written as a frame passes through each slave device, without waiting for the entire frame to be received before processing begins.

Combined with cyclic data exchange and distributed clock technology, EtherCAT achieves highly efficient data transmission and highly precise device synchronization.

It is designed for applications such as high-performance industrial control, motion control, and large-scale distributed I/O.

EtherCAT's advantage is not simply its high interface speed. More importantly, its communication mechanism supports high performance, low latency, and high-precision synchronization.

However, for large numbers of cost-sensitive embedded devices, adopting a complete EtherCAT technology stack may involve higher hardware costs, development barriers, and system complexity.

This leads to another question worth exploring:

**Is it possible to achieve high-performance real-time data exchange using ordinary low-cost MCUs, without relying on a complete industrial Ethernet hardware architecture?**

## 4. The Design Motivation Behind MCRT

MCRT was conceived around this question.

It is neither an upgraded version of CANopen nor an attempt to find a middle ground between CANopen and EtherCAT in terms of performance.

MCRT aims to approach EtherCAT-level real-time data exchange capabilities while exploring the possibility of implementing this class of communication using ordinary, low-cost MCUs.

One point needs to be made clear:

**MCRT is not about making low-speed real-time communication slightly faster. It is about enabling low-cost devices to access real-time data exchange capabilities that have traditionally required more expensive technology systems.**

### 4.1 Communication Performance Is No Longer Tied to a Fixed Hardware Class

MCRT does not lock communication performance to a particular chip or interface.

Instead, it can select different communication interfaces and operating speeds according to the hardware capabilities of the target chip.

For example:

- With a standard MCU UART peripheral, an appropriate baud rate can be selected according to the chip's capabilities.
- With an MCU SPI peripheral, higher interface clock speeds can be used to achieve higher data exchange rates.
- With more capable chips and faster interfaces, communication performance can be further improved.

Taking the STM32F4 series as an example, different SPI peripherals have different maximum operating speeds. On the STM32F405/F407, SPI1 can reach up to 42 Mbps, while SPI2 and SPI3 can reach up to 21 Mbps. USART1/USART6 can reach up to 10.5 Mbps under specific configurations.

This means that ordinary MCUs already possess the hardware foundation for relatively high-speed data exchange.

For MCUs with clock speeds above 400 MHz and market prices in the range of a few dozen RMB, MCRT also aims to explore the feasibility of running the complete protocol stack on such platforms.

Consequently, MCRT communication performance can scale with the capabilities of the underlying chip, rather than being restricted to a single, fixed hardware performance level.

### 4.2 Understanding Communication Speed in Terms of Time

Communication speed is not always intuitive.

For example, what does 40 Mbps actually mean? For a specific data exchange task, how much time can it save?

The following table compares theoretical transmission times for different data sizes at different interface speeds.

**Calculated under ideal continuous transmission conditions:**

| Data Size | 10 Mbps | 20 Mbps | 40 Mbps | 100 Mbps |
|---|---:|---:|---:|---:|
| 64 B | 51.2 μs | 25.6 μs | 12.8 μs | 5.12 μs |
| 256 B | 204.8 μs | 102.4 μs | 51.2 μs | 20.48 μs |
| 1 KB | 819.2 μs | 409.6 μs | 204.8 μs | 81.92 μs |

Note: Calculations use 1 B = 8 bits and 1 KB = 1024 B. These figures represent theoretical continuous transmission times based on raw bit rates. They exclude protocol headers, inter-node processing, physical-layer gaps, scheduling, and other system overhead. They do not represent actual communication cycle times or measured performance.

This table illustrates a straightforward fact:

At an interface speed of 40 Mbps, continuously transmitting 256 B of data theoretically takes only 51.2 μs. Transmitting 1 KB takes approximately 205 μs.

This already brings the theoretical data transmission time into the sub-millisecond range.

With higher-performance chips or faster communication interfaces, the theoretical transmission time can be reduced further.

Of course, actual communication cycle times must also account for protocol processing overhead, the number of nodes, data organization, and system scheduling.

Nevertheless, this provides a clear engineering foundation for exploring sub-millisecond real-time data exchange using ordinary MCUs.

### 4.3 MCRT in Relation to Different Technology Routes: Timing and Cost Positioning

| Technology | Typical Communication Capability | Data Exchange Method | Main Cost or Performance Considerations |
|---|---|---|---|
| CANopen (Classical CAN) | Up to 1 Mbps | Shared multi-node bus, message arbitration, sequential transmission | Message size, frame overhead, and bus contention limit exchange capacity |
| MCRT (UART) | Depends on MCU and UART peripheral capabilities | Data exchange based on predefined data structures | Depends on UART baud rate, data volume, and processing overhead |
| MCRT (SPI) | Depends on MCU and SPI peripheral capabilities | Data exchange based on predefined data structures | Depends on SPI clock speed, data volume, and processing overhead |
| EtherCAT | 100 Mbps Ethernet physical layer | Processing on the fly, cyclic data exchange, distributed clocks | Requires dedicated industrial communication hardware and supporting system infrastructure |

Several distinctions are important:

- The 1 Mbps rate of CANopen refers to the nominal bus speed of Classical CAN, not the bandwidth independently available to each node.
- MCRT's UART and SPI speeds depend on the specific MCU. Not all chips provide the same capabilities.
- EtherCAT's 100 Mbps refers to its physical-layer speed and should not be equated directly with application-level data exchange throughput.
- Actual communication cycle times for all technologies depend on data volume, node count, protocol overhead, and synchronization mechanisms. Interface speeds alone are insufficient for direct system-level performance comparisons.

MCRT does not aim to replace EtherCAT in every performance metric. Instead, it explores an alternative for real-time data exchange with lower hardware costs and lower implementation barriers.

## 5. The MCRT Protocol

MCRT is the real-time transport protocol within the MC protocol architecture. It is designed for deterministic data exchange between low-cost embedded devices.

Its primary responsibility is communication management, not application-level business logic.

### 5.1 Core Design Principles

**Real-time performance comes from prior preparation, not reactive response.**

MCRT determines the communication structure and data layout during the configuration phase. During operation, data is exchanged according to this predefined structure.

Its design principles include:

- MCRT manages communication; users manage application logic.
- Data structures are defined by users; communication structures are managed by MCRT.
- Input and output are managed independently.
- Real-time communication does not wait for user application processing.
- Data layouts are determined during configuration and remain stable during operation.
- Users are not required to adopt a unified application data model.
- MCRT does not interpret the internal structure of user NPU data or define application-specific fields.
- Users independently manage application data and their associated validation mechanisms.

### 5.2 Separation of Protocol and Application Logic

MCRT does not require all devices to adopt a unified data model.

Different devices can define their own data structures according to their application requirements. MCRT is only responsible for completing data exchange according to the configured communication structure.

This allows the communication protocol to serve different types of sensors, actuators, controllers, and intelligent devices without binding application logic to the communication protocol itself.

### 5.3 Independent Input and Output

MCRT manages input and output as two independent communication directions.

This design allows the two directions to be configured separately, organized independently, and used according to the requirements of the actual application.

It does not require users to adopt symmetrical data structures or maintain identical data volumes in both directions.

### 5.4 Separation of Protocol and Implementation

MCRT defines communication behavior and data exchange rules without binding the protocol to a specific MCU, peripheral, or underlying implementation.

Different chips can adopt different implementation approaches according to their available hardware resources and peripheral capabilities.

As a result, the protocol remains consistent while the actual communication performance can vary across devices.

## 6. MCRT in Relation to CANopen and EtherCAT

MCRT is not designed to replace existing real-time communication protocols.

Different technology approaches have their own application value.

| Technology | Main Advantages | Typical Applications |
|---|---|---|
| CANopen | Mature technology, low cost, and an established ecosystem | Low-data-rate embedded control |
| EtherCAT | High performance, high-precision synchronization, and mature industrial applications | High-performance industrial control and motion control |
| MCRT | Exploring low-cost, high-performance real-time data exchange using ordinary MCUs | Cost-sensitive real-time embedded devices |

CANopen has already solved real-time communication requirements for a large number of low-data-rate embedded devices.

EtherCAT has established a mature industrial real-time communication architecture for high-performance applications.

MCRT aims to explore another implementation path beyond these two approaches:

**Achieving relatively high real-time data exchange capabilities does not necessarily require a complete, high-cost industrial communication hardware architecture.**

MCRT targets devices and systems that require sub-millisecond real-time data exchange but do not need a complete EtherCAT industrial networking infrastructure.

## 7. The Commercial Value of MCRT

The commercial value of MCRT is not simply the introduction of another communication protocol. Its broader objective is to lower the barrier to adopting real-time communication capabilities.

### 7.1 Reducing Real-Time Communication Hardware Costs

Traditional high-performance industrial real-time communication systems typically require dedicated communication controllers, interface hardware, and supporting system infrastructure.

MCRT aims to leverage the UART, SPI, and other peripherals already available on ordinary MCUs, reducing the hardware barriers to implementing real-time communication.

This means that more cost-sensitive devices may gain access to real-time communication capabilities.

### 7.2 Expanding the Application Scope of Real-Time Communication

When real-time communication no longer depends on relatively expensive dedicated hardware, more devices can adopt real-time collaborative architectures.

Potential applications include:

- Robot joints and execution units;
- Intelligent sensors and actuators;
- Distributed control units in new energy systems;
- Coordinated device control in intelligent buildings;
- Distributed I/O in industrial equipment;
- Local collaboration between AIoT devices.

These markets share several characteristics:

Large numbers of devices, strong cost sensitivity, diverse functionality, and an increasing need for timely and reliable data exchange between devices.

### 7.3 Reducing Development and System Integration Costs

By separating communication from application logic, MCRT allows different devices to retain their own application data structures.

Device developers do not need to redesign their entire application data models simply to integrate with a communication network.

Unified protocol specifications, development tools, and reference implementations can further reduce device adaptation, debugging, and system integration costs.

### 7.4 Building an Open Protocol Ecosystem

MCRT can support an open ecosystem built around the protocol itself:

- Protocol specifications and version maintenance;
- Development and debugging tools;
- Reference implementations for different MCU platforms;
- Compatibility testing and certification;
- Industry-specific application solutions;
- Developer support and technical services.

The protocol specification provides a unified communication foundation, while tools and ecosystem services help developers reduce the practical costs of adoption.

## 8. Target Application Markets

MCRT is not limited to traditional industrial automation.

As the number of intelligent devices continues to grow, more devices need to perform local real-time data exchange and coordinated control.

Key application areas include:

| Application Area | Typical Scenarios |
|---|---|
| Robotics | Coordination between joints, drives, sensors, and execution units |
| Industrial Automation | Distributed I/O, equipment control, and modular execution units |
| New Energy | Battery management, power control, and distributed device coordination |
| Intelligent Buildings | Real-time interaction between sensors, controllers, and actuators |
| AIoT | Local collaboration between edge-intelligent devices |
| Intelligent Devices | Real-time data exchange between internal modules of multi-module devices |

These markets share a common requirement:

**Enabling more devices to achieve deterministic data exchange while keeping implementation costs under control.**

## 9. Commercialization Strategy

The commercialization of MCRT should not be limited to protocol licensing.

The long-term value of an open protocol comes from broad adoption, continuous maintenance, and the development of a sustainable developer ecosystem.

A commercial framework can be established around the following areas:

1. **Protocol Ecosystem:** Attract chip manufacturers, device manufacturers, and developers through open specifications.
2. **Development Tools:** Provide protocol analysis, configuration, debugging, and testing tools to lower development barriers.
3. **Reference Implementations:** Provide reference code and adaptation support for different MCUs and hardware platforms.
4. **Compatibility Certification:** Establish an open and verifiable compatibility testing system, providing official certification and technical support for products that pass the tests.
5. **Industry Solutions:** Provide application support for robotics, new energy, industrial equipment, and intelligent buildings.
6. **Ecosystem Support:** Build sustainable maintenance and development mechanisms through technical services, partnership support, and ecosystem resources.

**The protocol specification remains open; ecosystem services create commercial value.**

## 10. Technical Boundaries and Validation Principles

The design objectives of MCRT must ultimately be validated through actual engineering tests.

The theoretical speed of an interface does not equal actual communication performance, and MCU clock frequency alone cannot determine real-time capability.

Actual performance must be evaluated by considering:

- MCU model and available hardware resources;
- Actual operating speeds of UART, SPI, and other interfaces;
- Number of nodes;
- Data volume per node and across the entire system;
- Protocol processing overhead;
- Worst-case communication latency;
- Cycle jitter;
- Long-term operational stability.

In particular, worst-case behavior must be verified across different chips, interfaces, and communication scales.

MCRT's sub-millisecond real-time communication capability is a design objective that must be progressively demonstrated through reference implementations and measured test results. It is not a universal performance guarantee across all hardware platforms.

Only after these metrics have been validated can MCRT's performance positioning become a reliable engineering conclusion.

## 11. The Core Mission of MCRT

Real-time communication should not be limited to a small number of high-cost industrial devices.

As MCU performance continues to improve, an increasing number of low-cost intelligent devices already possess the hardware foundation for high-performance data exchange.

MCRT aims to transform these hardware capabilities into practical real-time collaboration capabilities through a unified communication protocol and an open technology ecosystem.

It is not intended to replace existing technologies. Instead, it aims to provide another option for a much broader range of devices.

**Making real-time collaborative communication no longer a cost barrier to the large-scale adoption of low-cost intelligent devices.**