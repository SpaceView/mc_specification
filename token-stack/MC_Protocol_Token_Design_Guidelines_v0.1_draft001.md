# MC Protocol Token Design Guidelines

**Version:** v0.1_draft001  
**Author:** Mengxi Tan (谭孟曦)  
**Scope:** MC Protocol Family

## 1. Purpose and Scope

Token is a common coordination mechanism designed for the entire MC Protocol family.

Its purpose is to provide a unified mechanism for managing token ownership, transfer, execution permission, suspension, and abnormal recovery across different MC protocols and communication environments.

This design is not specific to T-MODBUS or MC-MESH.

All MC protocols that introduce token-based coordination should follow the common token semantics defined by Token-Stack, rather than independently defining their own token management mechanisms.

This guideline currently focuses on the relationship between MC-MESH and T-MODBUS, while providing a common design reference for future MC protocols.

## 2. Common Token Semantics

Token-Stack defines the common token management semantics for the MC Protocol family.

Its responsibilities include:

- Token creation and ownership.
- Token transfer and circulation.
- Token acquisition and release.
- Token runtime state management.
- BUSY and SUSPEND handling.
- Timeout detection and abnormal recovery.
- Master authority and node management.

These semantics are independent of the underlying communication protocol.

Individual MC protocols must not independently redefine these common mechanisms in ways that introduce incompatible token semantics.

## 3. Common Semantics, Independent Implementations

All MC protocols share the same token management semantics, but their communication implementations may differ.

The following aspects may be implemented independently according to the characteristics of each protocol:

- Frame format and encapsulation.
- Token transmission method.
- Point-to-point or broadcast delivery.
- Single-hop or multi-hop forwarding.
- Link-layer acknowledgment.
- Transmission timing and delay.
- Timeout detection and communication recovery.
- Duplicate message handling.

These differences are implementation choices, not differences in token semantics.

The underlying communication mechanism must not change the meaning of token ownership, acquisition, release, or recovery.

## 4. MC Protocol Adaptation

### 4.1 T-MODBUS

T-MODBUS operates primarily over a shared communication bus.

Its token implementation must consider:

- Sequential token transfer between nodes.
- Bus access coordination.
- Transmission timing and timeout.
- Avoiding communication conflicts.
- Compatibility with the existing Modbus communication model.

T-MODBUS may use its own frame encapsulation and communication procedures to implement the common Token-Stack semantics.

### 4.2 MC-MESH

MC-MESH operates in a network environment that supports multi-node and multi-hop communication.

Its token implementation must consider:

- Token delivery through the MC-MESH network.
- Node addressing and forwarding.
- Link-layer acknowledgment or equivalent confirmation.
- Message deduplication.
- Communication delay and timeout.
- Coordination with MC-MESH topology and Layer mechanisms.

Token circulation controls the execution order of participating nodes. It does not replace the network forwarding and routing mechanisms of MC-MESH.

### 4.3 Other MC Protocols

Other MC protocols may introduce token-based coordination when required.

They should reuse the common Token-Stack semantics and implement their own communication adaptation.

No protocol should assume that the token mechanism exists only for T-MODBUS, or that its design must follow the specific transmission characteristics of T-MODBUS.

## 5. Reliability and Responsibility Boundaries

Token management and business reliability are separate responsibilities.

Token-Stack is responsible for token ownership and circulation. It does not provide business-level message reliability.

Business-level reliability, including message identification, execution deduplication, acknowledgment, and retry, is determined by the corresponding business protocol.

Token messages must not be treated as ordinary business execution messages.

Each MC protocol must preserve this responsibility boundary when integrating Token-Stack.

## 6. Design Constraints

The following principles apply to all MC protocols using Token-Stack:

1. **Unified semantics:** Token ownership, acquisition, release, suspension, and recovery must retain consistent meanings.
2. **Independent adaptation:** Each protocol may implement its own transmission and communication procedures.
3. **No unnecessary duplication:** Do not independently implement another token management mechanism when the common mechanism already provides the required capability.
4. **No protocol-specific assumptions:** The common token design must not depend on the addressing, topology, or transmission characteristics of a single MC protocol.
5. **Clear responsibility boundaries:** Token management, network communication, and business execution remain separate responsibilities.
6. **Extensibility:** Future MC protocols must be able to reuse the common token mechanism without changing its fundamental semantics.

## 7. Design Objective

The purpose of this architecture is to establish one common token management mechanism for the entire MC Protocol family.

T-MODBUS, MC-MESH, and future MC protocols may use different communication implementations, but they should share the same underlying token semantics.

**One common token mechanism, multiple protocol implementations.**

This is the fundamental design principle of Token-Stack.