# MC Protocol

## An Open Infrastructure for Device Connectivity and Collaboration

**Connecting devices freely, enabling different devices to understand one another, and making collaboration independent of closed platforms.**

MC Protocol (Menchius Communication Protocol) is an open framework for device communication and collaboration. It aims to establish a common technical foundation for different devices, manufacturers, communication media, and application scenarios.

MC does more than define how devices exchange data. It also addresses how devices organize networks, share a unified resource model, and collaborate autonomously according to common rules.

**The goal of MC Protocol is to establish an open, lightweight, compatible, and extensible foundation for communication and collaboration between devices, independent of any particular physical communication medium. It aims to give all devices capable of establishing communication, across different technology systems, the opportunity to participate in collaboration under a common set of rules.**

---

## Quick Navigation

| Item | Description |
|---|---|
| Current Status | **v0.1 Draft / Open Development** |
| Protocol Specifications | mesh-stack / t-modbus-stack / rt-modbus-stack / token-stack |
| Reference Implementations | MC-Reference-Implementations |
| Architecture | ARCHITECTURE |
| Contribution Guidelines | CONTRIBUTING |
| Governance Rules | GOVERNANCE |
| Corporate Contribution Confirmation | CORPORATE-CONTRIBUTION-CONFIRMATION |
| Additional Documentation and Specifications | See the relevant documents in the `governance` directory |

> This project is under open development. Protocol specifications, reference implementations, and test results are documented separately. Design goals that have not yet been validated should not be interpreted as demonstrated engineering capabilities.

---

## 01. Current Development Status

MC follows a phased development approach, advancing protocol specifications, reference implementations, and interoperability testing as separate but coordinated efforts.

**Terminology:**

- **T (Token):** Refers to the token mechanism. MC-T-Modbus uses token scheduling to organize device communication, reduce redundant polling, and introduce chain-based propagation at the protocol level.
- **RT (Real-Time):** Refers to real-time communication. MC-RT-Modbus is designed for device communication scenarios with deterministic timing requirements.
- **CT (Class-Category):** Refers to professional and industry categories. CT-APP (Class-Category Application Protocol) provides resource and semantic mapping between different industry-specific protocol systems, enabling protocol interoperability.

| Project | Current Status | Existing Work | Next Steps |
|---|---|---|---|
| Modbus | Base Protocol | Standard Modbus communication foundation and compatibility design | Reference platform integration and testing |
| MC-T-Modbus | v0.1 Draft | Token-based communication mechanism and specification design | Reference implementation and interoperability testing |
| MC-RT-Modbus | v0.1 Draft | Real-time communication mechanism design | STM32 implementation, timing and jitter validation |
| MC-MESH | v0.1 Draft | Topology and forwarding rule design | Multi-medium networking and collaboration testing |
| CT-APP | v0.1 Draft | Resource and semantic mapping model design | Mapping examples for BACnet, KNX, and other protocols |

Initial reference implementations will focus on widely used embedded platforms such as STM32, progressively validating communication, network organization, and device collaboration mechanisms.

**Specification design, engineering implementation, and testing are three distinct stages.** We do not substitute design goals for actual test results, or protocol names for engineering validation.

---

## 02. MC Technical Architecture

MC brings together a coordinated set of technologies, covering basic communication, bus optimization, real-time communication, network organization, and resource and semantic mapping.

| Technology | Primary Responsibility | Core Direction |
|---|---|---|
| Modbus | Basic data communication | Simple, compatible, and accessible |
| MC-T-Modbus | Bus communication organization | Token scheduling and reduced redundant polling |
| MC-RT-Modbus | Real-time communication mechanism | Streaming data processing and forwarding while receiving |
| MC-MESH | Network organization and device collaboration | Unified wired and wireless networking with rule-driven collaboration |
| CT-APP | Resource and semantic mapping | Heterogeneous protocol interoperability and a unified resource model |

### Modbus — Basic Communication Foundation

MC retains the standard Modbus data communication foundation and application compatibility, providing a simple, low-cost communication method for different devices.

Modbus is widely used in industrial control, instrumentation, energy systems, building automation, and embedded devices. It provides an important foundation for connecting existing device infrastructure.

### MC-T-Modbus — Token Modbus

MC-T-Modbus uses tokens and predefined communication sequences to organize node communication, reducing redundant requests caused by repeated polling from traditional master devices.

While retaining standard Modbus data frames and the existing application foundation, it aims to improve bus communication efficiency and cycle predictability.

Its core purpose is not to change how devices represent data, but to change how communication is organized on the bus.

### MC-RT-Modbus — Real-Time Modbus

MC-RT-Modbus is designed for real-time communication scenarios. Through streaming data processing and forwarding while receiving, it aims to reduce the waiting traditionally required between frame reception, processing, and forwarding.

Its goal is to provide predictable real-time communication mechanisms on low-cost embedded hardware, exploring an economical path to real-time communication using ordinary MCUs. It is not intended to replace EtherCAT.

Actual real-time performance will be validated through test data covering communication cycles, jitter, node counts, hardware costs, and implementation complexity.

### MC-MESH — Unified Device Networking and Collaboration

MC-MESH is not merely a wireless mesh network. It is a unified framework for network organization and collaboration across wired and wireless devices.

Its core design directions include:

- **Unified Networking:** One mesh framework supports multiple communication media.
- **Flexible Topology:** Layered topology, upstream candidates, and forwarding scopes can be configured.
- **Low-Redundancy Forwarding:** Messages are organized according to layers, priorities, and forwarding rules.
- **Lightweight Nodes:** Simplified node logic reduces MCU resource requirements and lowers the barrier to device integration.
- **Heterogeneous Interconnection:** Provides a unified networking and resource-access foundation for devices using different protocols, including Modbus and BACnet.
- **Rule-Driven Collaboration:** Establishes rule contracts that devices within the protocol system can jointly follow.

An important goal of MC-MESH is to move devices beyond message exchange toward autonomous, rule-driven collaboration.

One device generates a signal, another device uses that signal, and devices evaluate conditions and execute actions according to shared rules—without requiring every collaborative interaction to be delegated to an independent upper-layer platform.

Collaboration here means more than one device sending an operation command to another. It means devices establishing behavioral relationships based on shared rules.

The execution model, storage mechanisms, permission boundaries, conflict handling, and real-time constraints of the rule mechanism will be specified in subsequent architecture documents and validated through reference implementations and testing.

MC-MESH does not require the entire network topology to be planned in advance. Areas requiring precise control can use planned topologies, while areas that do not require such planning can remain freely deployable.

### CT-APP — Unified Resource and Semantic Mapping

CT-APP is a common specification for resource and semantic mapping across heterogeneous protocols.

Different device protocols have different data models and business semantics. CT-APP aims to establish a unified resource and semantic mapping mechanism, allowing devices from different protocol systems to enter a common resource model and reducing repetitive point-to-point protocol adaptation.

It is more than simple data format conversion. It enables device resources from different protocols to be identified, mapped, and used within a unified system.

For Modbus devices, existing register and coil resources can be used directly. For protocols with different data models, such as BACnet and KNX, corresponding category mappings establish a unified resource representation.

---

## 03. Why MC?

The Internet of Things is connecting an increasing number of devices. However, the ability to connect to a network does not mean devices can truly interoperate; the ability to exchange messages does not mean they can collaborate autonomously.

Today's device ecosystem remains technically fragmented:

- Wired and wireless devices often use different network organization systems.
- Different communication protocols have their own data models and resource definitions.
- Devices from different manufacturers have difficulty establishing unified resource mappings.
- Collaboration between devices usually depends on independent upper-layer platforms rather than shared protocol rules.

The challenge becomes especially clear when considering device collaboration.

If a temperature sensor detects a rise in temperature, can an air conditioner automatically start in response?

This requires more than the temperature sensor being able to transmit data and the air conditioner being able to receive control commands. It also requires a common rule mechanism that connects the temperature signal to the air conditioner's behavior.

**Communication enables message exchange. Rules establish behavioral relationships. Collaboration enables devices to accomplish tasks together.**

MC aims to free this collaborative capability from isolated platforms and make it part of an open protocol system.

We do not want the Internet of Things to remain permanently limited to device connectivity and data collection. Nor do we want every new device, manufacturer, or application scenario to require the construction of another closed collaboration platform.

What we aim to establish is a shared technical foundation that can continuously expand and be used by different participants.

---

## 04. Why Use Modbus as a Foundation?

MC adopts Modbus as an important part of its basic communication foundation, not because it offers the most sophisticated features, but because it is simple, lightweight, mature, and supported by a broad existing device base.

### Simple and Lightweight

Modbus primarily transmits addresses, values, and operation information. Communication frames are not required to carry complete business semantics.

Device names, units, ranges, and business meanings can be defined through prior agreements or resource mappings.

This design separates data transmission from device semantics, providing a simple foundation for a common rule system.

### Low Cost and Accessible

Modbus communication rules are simple and can be implemented easily on ordinary MCUs.

Individual developers, small and medium-sized enterprises, and device manufacturers can all participate in device development without bearing the high development costs associated with complex protocol stacks.

The scale of an open ecosystem depends not only on how many devices it can connect, but also on how many people can participate in building it.

### Suitable for a Common Rule System

When the communication layer primarily handles resource addresses and values, the rule system does not need to understand complex device semantics.

For example:

`IF (H001 > 1) THEN C001 = 1`

- H001: A user-input register whose value is greater than 1.
- C001: A control coil. Writing 1 closes the switch.

The rule mechanism only needs to evaluate resource addresses, values, and logical relationships to establish behavioral contracts between devices.

**The design direction of MC is not to make the rule system understand every device, but to enable devices to follow simple, unified collaboration rules.**

### Compatibility with a Large Existing Device Base

Modbus is widely used in industrial control, instrumentation, energy systems, building automation, and various embedded devices.

Using Modbus as a foundation allows a large number of existing devices to enter a new system of interconnection and collaboration without requiring users to replace their existing equipment first.

For other protocol systems, such as BACnet and KNX, MC provides an integration path through unified resource mapping and semantic interoperability.

We aim to give existing device infrastructure new capabilities, rather than create another device ecosystem isolated from the existing world.

### Recognizing the Limitations of Modbus

We also recognize that standard Modbus is not a complete modern device collaboration system.

Traditional Modbus uses a master-slave communication model, in which master polling introduces a certain amount of communication overhead. The protocol itself lacks a complete device semantic model and built-in security mechanisms. Traditional communication methods also cannot directly meet every real-time requirement.

MC does not expect Modbus to solve all these problems on its own.

We retain its simple, open, and widely compatible foundation while progressively extending communication organization, real-time capabilities, network structures, resource mapping, and device collaboration through MC-T-Modbus, MC-RT-Modbus, MC-MESH, and CT-APP.

---

## 05. Core Design Principles

**Compatibility, Not Forced Replacement**

Respect existing devices and technology systems. Make the best possible use of existing infrastructure and allow devices to join progressively.

**Simplicity, Not Unlimited Complexity**

Keep the communication foundation lightweight. Handle complex device semantics and business relationships through unified resource mapping and a common rule system.

**Layering, Not Tight Coupling**

Communication mechanisms, network organization, resource semantics, and collaboration rules each have clearly defined responsibilities, allowing them to evolve and be combined independently.

**Openness, Not Closed Systems**

Publish protocol specifications and allow individuals, companies, and organizations to freely research, implement, use, and extend them.

**Collaboration, Not Just Connectivity**

Enable devices not only to exchange data and execute commands, but also to establish behavioral relationships according to shared rules.

**Broad Accessibility, Not Higher Participation Barriers**

Reduce the cost of technical implementation and ecosystem participation, enabling more developers, manufacturers, and organizations to contribute.

---

## 06. Open Development and Independent Validation

MC Protocol adopts an open development model.

We publish protocol specifications, design documents, reference implementations, and test results so that anyone can independently understand, implement, and validate MC, rather than requiring developers to accept its claims on trust.

The current specifications are based on v0.1 Draft. As reference implementations, device testing, and developer feedback progress, the specifications will continue to be revised, with version and change records maintained.

Initial reference implementations will focus on widely used embedded platforms such as STM32, progressively validating communication, network organization, and device collaboration mechanisms.

We place great importance on practical engineering validation:

- Publish specifications so developers can independently understand and implement them.
- Publish reference code so implementations can be inspected and reproduced.
- Validate protocol compatibility, communication performance, and actual behavior through testing.
- Record version changes and test results to ensure continuity in technical development.
- Clearly identify features that have not yet been implemented or validated.

**We do not ask you to believe our claims. We publish specifications, implementations, and test results so you can verify them independently.**

---

## 07. Open Participation and Collective Development

MC is a shared technical project initiated by an individual and open to the wider community.

The technical vision, initial architecture, and protocol specifications of MC were initiated and continue to be advanced by the Initiator. However, this does not mean the entire technical system can be completed by one person alone.

From protocol research and reference implementations to hardware adaptation, interoperability testing, and real-world products and industry applications, MC involves multiple technical disciplines and long-term engineering investment. Its development has already grown beyond what one individual can independently undertake.

**We need more people to participate in order to turn these technical ideas into practical, verifiable, and sustainable public technology.**

### Exploring Together, Not Just Accepting Existing Results

The publicly available protocol specifications and architecture designs represent the initial results of MC's journey from zero to one.

However, moving from design to maturity, from reference implementations to multi-platform support, and from technical validation to widespread application requires continuous research, practice, and improvement.

We hope more people will participate in this process:

- Some may research protocol mechanisms and propose alternative technical perspectives and improvements.
- Some may develop reference implementations for different MCUs, processors, and operating systems.
- Some may provide hardware platforms, test environments, and interoperability validation.
- Some may apply MC to real-world scenarios in industrial control, building automation, energy systems, smart homes, and other fields.
- Some may contribute to technical documentation, development tools, and ecosystem building.
- Companies, research institutions, and organizations may provide engineering resources, funding, and industrial support.

Participants do not need expertise in every field, nor are they expected to take responsibility for the entire project.

Participation can begin with a specific problem, a piece of technical research, a feature implementation, or a single test.

### Open Ways to Participate

**Technical Research and Specification Contributions**

Participate in protocol design, architecture discussions, technical reviews, specification revisions, and related research.

**Software and Reference Implementations**

Contribute protocol implementations for different hardware platforms, operating systems, and development environments. Improve code, tools, and development frameworks.

**Hardware and Testing Support**

Provide MCUs, communication modules, device prototypes, test environments, and practical interoperability validation.

**Application and Industry Practice**

Apply MC to specific products and industry scenarios. Identify problems through real-world use and help mature the technology.

**Organizational and Ecosystem Support**

Promote developer communication, technical cooperation, industrial resource connections, and long-term project maintenance.

**Funding and Resource Support**

Support specification maintenance, reference implementations, development infrastructure, testing equipment, and developer services.

### Ensuring Contributors Receive Appropriate Value

We do not require all participants to contribute on an unpaid basis, nor do we require everyone to join the same company or adopt the same business model.

Technical research, code implementation, hardware support, testing and validation, financial investment, and industrial application all have their own value.

Through public contribution records, governance rules, licensing arrangements, and funding management mechanisms, we aim to clarify the rights and responsibilities associated with different forms of participation.

Participants may independently research, implement, use, and develop products and services based on MC, subject to the applicable agreements and license conditions.

We respect intellectual property and the work of every contributor.

Openness in public technology does not mean that individuals and companies cannot earn commercial returns. On the contrary, we aim to establish a cooperation mechanism that allows public technology to develop sustainably while enabling participants to create and share value.

### From One Person's Initiative to a Shared Achievement

The Initiator of MC is responsible for proposing the initial technical direction, establishing the initial specifications, and driving the project launch.

However, the long-term development of the project requires the collective efforts of many more participants.

We do not predetermine how many people will eventually participate, nor do we require everyone to agree with every technical design. Different opinions, independent research, practical testing, and engineering feedback are all important parts of technological progress.

**We hope that the ideas made public today can become a starting point for those who continue exploring tomorrow, and that designs not yet implemented today will find people willing to research and put them into practice in the future.**

An individual's capabilities have limits, but ideas can spread through open exchange, and technology can continue to evolve through collective practice.

MC was initiated by an individual, but it should not remain limited to that individual. Starting from an initial technical vision, we hope it will ultimately become an open technical system built, used, and developed collectively by different participants.

We invite all interested developers, researchers, companies, and organizations to participate.

**Let valuable ideas spread, let capable people find ways to contribute, and let every genuine contribution have the opportunity to create value.**

For specific participation methods and management rules, please refer to the policy documents listed in Quick Navigation.

---

## 08. From Simple Communication to Autonomous Collaboration

The problem MC aims to solve is not how devices connect, but what enables them to collaborate.

Connectivity can be achieved through communication protocols. Collaboration, however, requires shared rules. If every device, manufacturer, and platform defines its own collaboration logic, system complexity will continue to grow with the number and variety of devices, eventually creating new technical barriers and platform dependencies.

MC takes a different technical approach:

**Separate complexity from individual device nodes and place it within a unified, configurable, and extensible common rule system.**

This is why MC exists.

### Why Now?

The Internet of Things has accumulated a large base of existing devices, mature communication technologies, low-cost embedded hardware, and numerous independent platforms and application systems.

The problem today is no longer simply whether devices can connect. It is whether they can establish collaborative relationships after connecting, without depending on a single manufacturer or platform.

The existing device base, low-cost MCUs, and open protocol practices provide a practical foundation for this approach.

These conditions did not emerge only today. However, they have mostly been used within isolated platforms and industry solutions. What has been missing is an open protocol layer that brings together simple communication, unified resources, and common rules. MC aims to fill precisely this gap.

MC seeks to use these existing technological conditions to establish a new way for devices to collaborate.

**The foundation of human society is the social contract; the foundation of the Internet of Things is the communication protocol.**

Individuals in human society have different abilities, knowledge, needs, and interests. Society does not require everyone to understand the complete thoughts and behavior of everyone else. Instead, it establishes stable collaborative relationships through contracts that everyone agrees to follow.

The Internet of Things faces a similar problem.

Different devices have different capabilities, data models, internal structures, and business semantics. If every device is required to understand all the information of every other device, or if the rule system must understand the complex device models of every manufacturer, system complexity will continue to grow with the number and variety of devices. A truly open and universal collaboration system will then be difficult to achieve.

MC therefore takes a different technical approach: keep devices simple, let the common system handle complexity, and enable different devices to establish behavioral relationships through shared rules.

### 8.1 Keep Communication Simple

Choosing Modbus as a foundation is the starting point of this design.

Device communication primarily handles resource addresses, values, and operation information. Each communication node is not required to understand complete business semantics.

Devices can provide data and perform operations according to common agreements without needing to understand the internal implementation of other devices.

For example, a temperature sensor only needs to provide temperature data, while an actuator only needs to provide the corresponding control resource. They do not need to understand each other's complete business models or implement a complex device negotiation mechanism.

This keeps the communication foundation simple enough for ordinary MCUs and developers of different sizes to participate.

**Keeping communication simple allows more devices to enter a common system.**

### 8.2 Establish a Unified Resource System

Simple data communication requires a unified way to organize resources.

Through unified resource addressing and semantic mapping, MC brings resources from different devices and protocols into a common management system.

A device's physical location, communication method, and manufacturer-specific implementation are separated from its resource identity within the collaboration system.

For Modbus devices, existing register and coil resources can be used directly. For protocols with different data models, such as BACnet and KNX, CT-APP provides the corresponding resource and semantic mappings.

In this way, the rule system works with unified resources rather than the complex device models independently defined by each manufacturer.

Different devices can retain their own internal implementations while entering the same collaboration system through shared resource definitions.

**Unified resources provide the foundation for different devices to establish a common understanding.**

### 8.3 Establish Rules Within a Common Collaboration System

When device resources have a unified addressing method, the rule system no longer needs to understand the complex business model of every device.

It primarily processes resource addresses, values, conditions, and logical relationships.

For example:

`IF (H001 > 1) THEN C001 = 1`

- H001: A user-input register whose value is greater than 1.
- C001: A control coil. Writing 1 closes the switch.

One device provides a signal, another device uses it. The rule mechanism evaluates the condition and triggers the corresponding operation according to their shared agreement.

This allows devices to establish collaborative relationships without depending on specific manufacturers or device models.

Rules no longer need to be independently defined by every device manufacturer through incompatible collaboration logic, nor must all collaboration logic be delegated to separate upper-layer platforms.

The rule system described here is more than a simple automation script. It is also not an attempt to move the functionality of an existing platform into a communication protocol.

It is a common collaboration mechanism that MC seeks to establish: different devices can create understandable, composable, and extensible behavioral relationships based on shared resource definitions and rule contracts.

The specific execution model, storage mechanisms, and permission boundaries of the rule mechanism belong to the architecture specifications and are not covered here. The point in this section is to explain the role of rules as a common contract within the collaboration system, rather than to describe a specific implementation mechanism.

**When rules become common contracts, devices can move from message exchange to autonomous collaboration.**

### 8.4 Enable Common Rules to Operate Across Different Networks

Unified resources and rules also require a reliable communication foundation.

Through different communication mechanisms and network organization methods, MC enables devices to participate in a common collaboration system across different scenarios:

- **Modbus:** Provides a simple and widely compatible foundation for data communication.
- **MC-T-Modbus:** Optimizes bus communication organization and reduces redundant polling.
- **MC-RT-Modbus:** Provides mechanisms for real-time communication.
- **MC-MESH:** Organizes wired and wireless networks and supports rule-driven device collaboration.
- **CT-APP:** Handles resource and semantic mapping between different protocols.

These technologies are not unrelated, independent protocols. They form a coordinated technical system around a common goal.

Each addresses a different level of the problem, and together they serve open interconnection and autonomous collaboration between devices.

Different communication media can use different transmission mechanisms, and different devices can retain their own implementation methods. Nevertheless, they can establish collaborative relationships through common resource definitions and a shared rule system.

**Networks may differ, and devices may differ, but common collaboration rules should remain consistent.**

### 8.5 The Overall Technical Logic of MC

MC organizes device interconnection and collaboration into several complementary technical layers:

**Device Collaboration**

Unified rules, condition evaluation, and cross-device control.

**Unified Resource and Semantic Mapping**

Resource addressing, device mapping, and heterogeneous protocol interoperability.

**MC-MESH Network Organization**

Wired and wireless networking, topology configuration, and message forwarding.

**Communication Foundation**

Communication mechanisms such as Modbus, MC-T-Modbus, and MC-RT-Modbus.

These are conceptual layers of MC. They do not imply that all protocols must be implemented through a single, strictly linear sequence of calls.

MC aims not to establish a closed system that requires all devices to share the same implementation, but an open foundation that enables different devices to follow common communication contracts, share resource rules, and collaborate autonomously.

The technical layers above answer the question, "What is MC made of?" However, whether a protocol system can become infrastructure does not depend on how many layers it has. It depends on whether it can remain viable across different industries, cost constraints, and conditions of technological evolution.

The following sections explain the design rationale for MC from three perspectives.

### 8.6 Why Can MC Become an Infrastructure for IoT Communication?

Existing IoT systems have not ignored these problems.

Platform-based solutions achieve cross-device collaboration through centralized data models and business logic, but collaboration costs tend to rise as device types and application scenarios increase. Gateway-based solutions achieve interoperability through point-to-point protocol translation, but each additional protocol may introduce another set of adaptation and maintenance costs. Industry standards can be effective within specific domains, but cross-industry reuse still faces differences in resource models and business semantics.

MC does not seek to reject these approaches. Instead, it aims to separate collaboration rules and resource mapping from specific platform and gateway implementations, placing them within a common protocol system to reduce the pressure of collaboration costs as the number of devices and scenarios grows.

Whether a communication protocol can become infrastructure depends not only on its ability to connect devices, but also on its ability to adapt to different industries, reduce device collaboration costs, and leave sufficient room for future technological expansion.

MC considers this problem from three perspectives.

#### 1. Universality: Simple Communication and Complete Semantic Mapping

MC uses lightweight communication based on addresses, values, and operations. It does not require the communication protocol itself to carry all the complex business semantics of every industry.

The business meanings of different devices and industries can be mapped through predefined industry specifications, resource models, and semantic mappings.

For example, industrial control, building automation, energy management, and smart homes have different device types, data models, and business terminology. However, their device resources can all be mapped into a common communication and resource system.

This keeps the communication foundation simple while allowing industry semantics to be defined independently and continuously extended.

**Communication does not need to understand every industry, but it can achieve complete mapping of different industry semantics through predefined industry specifications.**

#### 2. Low-Cost Collaboration: Let Rules Replace Complex Platform Development

Traditional IoT systems often require complex platform development, device models, data conversion, and business logic to achieve cross-device collaboration.

MC aims to separate a large part of this collaboration logic from independent platform development through unified resource addressing and a common rule system.

The rule engine primarily processes resources, values, conditions, and logical relationships. It does not need to understand the complete business model of every device.

This allows cross-device collaboration to be built on a simpler and more lightweight technical foundation, reducing development costs for device manufacturers, developers, and system integrators.

This does not mean that all IoT platforms will become unnecessary. Rather, it means that basic device collaboration does not have to depend on building a complex platform.

**Let collaboration rely on common rules, rather than on continually expanding platform development.**

#### 3. Comprehensive Extensibility: Enable Protocol Interoperability Through Simple Mapping

The technological landscape of the Internet of Things will continue to evolve. New communication media, device models, industry specifications, and application protocols will continue to emerge.

If every new protocol requires a complex point-to-point translation system with every other protocol, interoperability costs will continue to grow as the number of protocols increases.

MC takes this expansion complexity into account in its architecture design.

Through a unified resource system, semantic mapping, and layered communication mechanisms, different protocols can establish corresponding relationships with the MC common system according to their own data structures and resource definitions.

Our goal is not to turn all protocols into the same protocol, nor to require different protocols to understand all of one another's internal structures. It is to achieve the necessary information interoperability and collaboration through standardized resource mapping and simple conversion.

The "conversion" here does not simply mean changing message formats. It aims to avoid complex and repetitive translations of business semantics wherever possible. Different protocols retain their own characteristics while establishing connections through common resources and rules.

**There is no need to make all protocols identical. Different protocols should be able to understand one another at a lower cost.**

#### Three Perspectives, One Infrastructure Value

- **Universality** addresses whether different devices and industries can enter a common system.
- **Low-cost collaboration** addresses whether large numbers of devices can establish collaborative relationships at an affordable cost.
- **Extensibility** addresses whether new technologies and protocols can continue to enter the system in the future.

MC aims to establish not a protocol limited to a particular type of device, industry, or communication medium, but an open infrastructure capable of accommodating different technologies, participants, and application scenarios over the long term.

**Simple communication brings universality. Unified rules enable low-cost collaboration. Open mapping provides extensibility.**

Together, these three conditions form the design rationale for MC as a common infrastructure for IoT communication and collaboration.

---

**Keep devices simple, keep rules unified, and make collaboration independent of the boundaries between devices and manufacturers.**

---

## 09. A Common Open Foundation

MC does not belong to any single device manufacturer, nor does it require all participants to adopt the same business model.

Individual developers can participate through technical contributions. Companies can develop products and services based on the protocol. Organizations can provide funding, equipment, testing, and technical support.

MC does not prescribe how companies should create commercial value. Its purpose is to establish a technical foundation that allows different companies to create commercial value on fair terms.

We respect interests, but do not treat the maximization of interests as the highest principle governing every action.

Public protocols provide a common starting point, while commercial implementations create differentiated value. Through open, transparent, and sustainable cooperation mechanisms, we hope that technology contributors, device manufacturers, developers, and users can all benefit from the growth of the ecosystem.

The name MC is derived from Menchius (Mencius), carrying the meaning of "the people are the most important."

We believe the value of technology lies not only in what it can accomplish, but also in how many people can use it, participate in building it, and create value of their own through it.

**Let technology serve more people, let those who create value receive returns, and let open public technology grow together with the business world.**

---

## 10. Principles of Integrity and Responsibility

MC is committed to seeking truth from facts, respecting facts and knowledge, and recognizing the genuine contributions of every participant. Who proposes an idea, who completes a design, who implements the code, and who provides validation should all be accurately recorded.

We do not avoid technical problems, conceal design flaws, exaggerate implementation capabilities, or substitute unverified goals for actual results.

We take responsibility for our technical judgments. We discuss and correct discovered problems in a timely and open manner. We maintain independent judgment on technical principles that have been thoroughly examined.

**Contributions must not be erased. Responsibility must not be evaded. Facts must not be avoided. Principles must not change under pressure.**

---

**Project:** MC Protocol  
**Full Name:** Menchius Communication Protocol  
**Status:** v0.1 Draft / Open Development  
**Last Updated:** 2026-12-01  
**License:** See `governance/LICENSE_v0.1_draft001.md`  
**Repository:** MC Protocol on GitHub