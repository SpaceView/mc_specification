# MC-T-MODBUS Extension Instruction Specification

**Version:** V0.1_draft001  
**Date:** 2026-12-03  
**Designed by:** Tan Mengxi

**Scope:** Built on standard Modbus RTU/TCP slave devices, this specification adds device-initiated reporting, subscription configuration, shared-bus token scheduling, and work-mode management.

**Compatibility Principle:** The behavior of standard function codes (01–06, 15, 16, etc.) remains completely unchanged. T-MODBUS only adds private function codes `0x41–0x4A`. A standard Modbus (`STANDARD`) device returns the standard exception code `0x01` for `0x45`, allowing the gateway to identify and fall back to standard polling. All other private function codes are silently discarded.

---

## 0. Basic Extension Objectives

This chapter uses RS485 communication as an example.

**Objective:** Enable devices to initiate communication and reduce unnecessary communication bytes.

The limitation of traditional CLASSIC Modbus communication is its request-response model: Master polling requests are repeatedly transmitted across the bus, consuming a large amount of bandwidth.

![png]CLASSIC_MODBUS![.png](CLASSIC_MODBUS.png)

### MC-T-MODBUS improvements

For each polling round, the Master sends only one address-free shared token frame to specify the sequence. Each subsequent Slave responds according to its position in the sequence, after the preceding device has completed its response.

![img](MC-T-MODBUS.png)

**Note:** This address-free shared token frame is defined by Token-Stack. T-MODBUS only invokes Token-Stack APIs to start and participate in token circulation. It does not redefine the token frame format, commands, or state machine.

### Comparison

| Item          | Traditional Modbus                                                                     | MC-T-MODBUS                                                                                            |
| ------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Key mechanism | One shared RS485 bus; every message in either direction must carry an explicit address | One shared RS485 bus; one address-free shared token frame, with addresses carried in response messages |
| Example       | 100 devices × one request and one response each = 200 communications                   | One token frame + 100 device responses = 101 communications                                            |
| Difference    | Standard Modbus protocol stack                                                         | One protocol stack with two operating modes; seamless compatibility with standard Modbus               |

- Standard Modbus protocol stack: selected when `TOKEN_MODBUS == 0`.
- Extended token protocol stack: selected when `TOKEN_MODBUS == 1`.

---

## 1. Work Modes (New)

T-MODBUS introduces **WorkMode** as a device-level configuration to explicitly define the communication model currently used by a device.

The work mode is determined by device capabilities and can either be locked or made configurable by the gateway.

### 1.1 Mode Definitions

| Value  | Name        | Applicable Physical Layer | Behavior                                                                                                                                     |
| ------ | ----------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `0x00` | STANDARD    | Any                       | Pure standard Modbus. Does not support T-MODBUS and does not respond to `0x41–0x4A` (`0x45` returns `0x01`).                                 |
| `0x01` | TCP_ACTIVE  | TCP/IP, Wi-Fi, 4G/5G      | The device directly sends T-Notify according to its T-Subscribe configuration, without using a token.                                        |
| `0x02` | RS485_TOKEN | Shared RS485 bus          | The gateway publishes T-Schedule through Token-Stack and starts the current round. Devices report in the token order managed by Token-Stack. |
| `0x03` | AUTO        | Dual-mode devices         | Automatically selects the mode according to the physical interface: Ethernet → TCP_ACTIVE; RS485 → RS485_TOKEN.                              |

### 1.2 Device Types and Factory Defaults

| Device Type                    | Supported Modes        | Factory Default     | Configurable              |
| ------------------------------ | ---------------------- | ------------------- | ------------------------- |
| RS485-only device              | `0x02`                 | `0x02`              | Locked; cannot be changed |
| TCP-only device                | `0x01`                 | `0x01`              | Locked; cannot be changed |
| Dual-mode device (LAN + RS485) | `0x01`, `0x02`, `0x03` | `0x01` (TCP_ACTIVE) | User-configurable         |
| Standard Modbus device         | `0x00`                 | `0x00`              | Not applicable            |

Rules:

- Single-mode devices are locked at the factory. T-SetWorkMode returns `0x02` (mode locked).
- Dual-mode devices default to TCP_ACTIVE and can be switched to RS485_TOKEN or AUTO through T-SetWorkMode (`0x4A`).
- STANDARD means that the device does not support T-MODBUS. It is not a configurable target mode.
- Work-mode configuration must be persisted in non-volatile device storage and restored after reboot.

### 1.3 Applicability of Commands by Mode

| Command                                                       | STANDARD       | TCP_ACTIVE                   | RS485_TOKEN                            | AUTO                                  |
| ------------------------------------------------------------- | -------------- | ---------------------------- | -------------------------------------- | ------------------------------------- |
| T-Subscribe (`0x41`)                                          | No response    | Used                         | Used                                   | Used                                  |
| T-Notify (`0x42`)                                             | —              | Sent directly by device      | Sent when the token reaches the device | According to the resolved actual mode |
| T-NotifyConfirmed (`0x43`)                                    | —              | Sent directly by device      | Sent when the token reaches the device | According to the resolved actual mode |
| T-ReadCapability (`0x45`)                                     | Returns `0x01` | Responds                     | Responds                               | Responds                              |
| T-Schedule (`0x46`)                                           | No response    | Ignored                      | Used                                   | According to the actual mode          |
| T-Token (`0x47`)                                              | No response    | Ignored                      | Used                                   | According to the actual mode          |
| T-Recover (`0x48`)                                            | No response    | Ignored                      | Used                                   | According to the actual mode          |
| T-Resume (`0x49`)                                             | No response    | Ignored                      | Used                                   | According to the actual mode          |
| T-SetWorkMode (`0x4A`)                                        | No response    | Dual-mode devices can switch | Dual-mode devices can switch           | Dual-mode devices can switch          |
| Token mechanism (T-Schedule / T-Token / T-Recover / T-Resume) | No response    | Ignored                      | Handled by Token-Stack; see Chapter 9  | According to the actual mode          |

**AUTO mode resolution:** The device determines its actual behavior according to the currently active physical interface. When the Ethernet link is active, it operates as TCP_ACTIVE. When the RS485 link is active, it operates as RS485_TOKEN. Only one link is active at a time to avoid ambiguity. The gateway can read the device's actual resolved mode through the Current WorkMode field returned by T-ReadCapability.

**Important note**

T-NotifyConfirmed is intended for events where loss has consequences but duplicate delivery is acceptable. Its semantics are at-least-once delivery plus application-layer acknowledgment. Deduplication relies on Subscriber ID + Report Sequence. A gateway ACK means that the report has been accepted into the application queue; it does not mean that processing has been completed.

---

## 2. General Conventions

### 2.1 Byte Order and Frame Structure

- All multi-byte fields (2B and 4B) use **Big-Endian** byte order.
- RTU mode uses the standard Modbus RTU frame: `[Slave Address 1B][Function Code 1B][PDU][CRC 2B]`.
- TCP mode retains the MBAP header, with the same function-code and PDU structures.
- Frame termination reuses the native Modbus RTU rule: a silence interval of 3.5 character times indicates the end of a frame. This is approximately 3.65 ms at 9600 bps and 1.83 ms at 19200 bps.

### 2.2 Address Descriptor (5B)

| Offset | Length | Field    | Description                                                           |
| ------:| ------:| -------- | --------------------------------------------------------------------- |
| 0      | 1B     | AddrKind | Data-area type; see 2.3                                               |
| 1      | 2B     | Start    | 0-based protocol offset, 0–65535                                      |
| 3      | 2B     | Count    | Number of points, 1–65535; 1 = single point, N = N consecutive points |

Convention: `Count=1` means a single point; `Count>1` means a continuous range. No separate single-point/range switch is defined. Human-readable notation (such as `C0002.0010`) is converted from the configuration table and is not part of the protocol.

### 2.3 AddrKind

| Value  | Data Area        | Standard Function Codes |
| ------ | ---------------- | ----------------------- |
| `0x01` | Coil             | 01 / 05 / 15            |
| `0x02` | Discrete Input   | 02                      |
| `0x03` | Holding Register | 03 / 06 / 16            |
| `0x04` | Input Register   | 04                      |

### 2.4 TCP Active-Frame MBAP Rules

#### 2.4.1 Standard Modbus TCP MBAP Convention

Standard Modbus TCP follows a strict request-response model:

```text
[Transaction ID 2B][Protocol ID 2B][Length 2B][Unit ID 1B][Function Code 1B][PDU]
```

| Field          | Standard Convention                                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Transaction ID | Generated by the Master. The Slave copies it unchanged into the response, allowing the Master to match requests and responses. |
| Protocol ID    | Fixed at `0x0000`.                                                                                                             |
| Length         | Number of bytes following this field: Unit ID + PDU.                                                                           |
| Unit ID        | Usually set by the gateway/Master to `0xFF` or the Slave address.                                                              |

This mechanism assumes that every frame is a response to a specific request and that the Transaction ID has a clear owner. Devices do not initiate frames.

#### 2.4.2 New T-MODBUS Frame Types

In TCP_ACTIVE mode, devices can actively send `0x42` and `0x43`, while the gateway can actively send `0x44`. These frames are not responses to any request.

Therefore, T-MODBUS classifies TCP frames into five types:

| Type                         | Direction           | Function Codes                                     | Response to a Request?      |
| ---------------------------- | ------------------- | -------------------------------------------------- | --------------------------- |
| Gateway request              | Gateway → Device    | `0x41`, `0x45`, `0x4A`, standard 01–06/15/16, etc. | —                           |
| Gateway broadcast            | Gateway → Broadcast | `0x46`, `0x48`, `0x49`                             | —                           |
| Device response              | Device → Gateway    | Corresponding function code for the request        | Yes; copies the request TID |
| Device-initiated frame       | Device → Gateway    | `0x42`, `0x43`                                     | No                          |
| Gateway acknowledgment frame | Gateway → Device    | `0x44`                                             | No; acknowledges `0x43`     |

Key conventions:

- `0x42` and `0x43` are always device-initiated frames and are never responses to requests.
- `0x44` is always a gateway-initiated acknowledgment frame and is never a response to a request.
- All other function codes follow standard request-response handling.

#### 2.4.3 MBAP Field Values

| Frame Type                           | Transaction ID                                                                      | Protocol ID | Unit ID               |
| ------------------------------------ | ----------------------------------------------------------------------------------- | ----------- | --------------------- |
| Gateway request                      | Generated by gateway, monotonically increasing                                      | `0x0000`    | Target device address |
| Device response                      | Copies TID from the request                                                         | `0x0000`    | Device's own address  |
| Device-initiated frame `0x42`/`0x43` | Generated by device, independently counted, monotonically increasing, 2B wraparound | `0x0000`    | Device's own address  |
| Gateway acknowledgment frame `0x44`  | Copies the TID of the acknowledged `0x43`                                           | `0x0000`    | Device's own address  |

Constraints:

- The TID space for device-initiated frames is independent of the TID space for gateway requests. Devices do not refer to the gateway's TID counter, and the gateway must not treat an active-frame TID as a request it previously sent.
- Copying the `0x43` TID into `0x44` is an acknowledgment-pairing convention, not standard response semantics. A device must not process `0x44` as a response to a request.
- Protocol ID is fixed at `0x0000`. Length is calculated according to the MBAP standard.

#### 2.4.4 Pairing and Deduplication Rules

| Pairing Relationship                 | Matching Key                                                                                 |
| ------------------------------------ | -------------------------------------------------------------------------------------------- |
| Device response ↔ Gateway request    | Transaction ID                                                                               |
| Gateway `0x44` ↔ Device `0x43`       | Transaction ID (copied) + Subscriber ID + Report Sequence; all three must match              |
| Device-initiated frame deduplication | Subscriber ID + Report Sequence (TID is used only for `0x44` pairing, not for deduplication) |

`0x42` and `0x43` use the same Subscriber ID + Report Sequence sequence space. If `0x43` times out, the subsequent `0x42` error notification uses a new sequence number and does not carry the original sequence number (see 6.1).

#### 2.4.5 Gateway Processing Constraints

1. When the gateway receives `0x42` or `0x43`, it must not discard the frame merely because its TID does not appear in the list of requests it has sent. The TID of an active frame is unrelated to gateway requests.
2. When the gateway receives `0x44`, it performs the three-way match defined in 2.4.4. If matching fails, it discards the frame as an unknown acknowledgment and records the event.
3. When the gateway acts as a client connecting to a device (the secondary connection model), device-initiated frames must still use the MBAP fields defined in this section. When the gateway acts as the server, it must likewise not filter active frames by request TID.
4. If a device receives a `0x44` whose TID does not correspond to its own active-frame counter, it treats the acknowledgment as a mismatch. Other entries are unaffected.

### 2.5 Timeout Constants

The system defines two timeout constants. Both have a recommended default of 3 seconds, are configurable, and are used independently within the program:

- `REPORT_TIMEOUT = 3s`: Timeout for waiting for `0x44` after the device sends `0x43`.
- `TOKEN_WAIT_TIMEOUT = 3s`: Timeout for a successor Slave waiting for its predecessor's token frame.

`TOKEN_WAIT_TIMEOUT` has different semantics from Token-Stack's `TOKEN_TIMEOUT`:

- `TOKEN_WAIT_TIMEOUT` is a local device-side timeout for waiting for the predecessor's token.
- `TOKEN_TIMEOUT` is the threshold used by the Master to determine that token circulation has stalled and that takeover is required. It is defined in Token-Stack Chapter 9.

These two timeouts are configured independently and do not replace each other. The first Slave does not set a timeout while waiting for the gateway's initial token.

### 2.6 Terminology

- **Gateway (Master):** The bus Master. It sends T-Schedule, sends the initial T-Token, and performs fault recovery. The gateway is not a "station", does not participate in token forwarding, and does not require a predecessor.
- **First Slave:** The first Slave device in the address list of the current T-Schedule. Its predecessor address is fixed at `0x00`, meaning that it is waiting for the gateway's initial T-Token. The first Slave is a device, not the gateway.
- **Successor Slave:** Any Slave device in the list other than the first Slave. Its predecessor address is the address of the preceding entry in the list.
- **Predecessor:** The sender from which a device is waiting to receive its T-Token. For the first Slave, the predecessor is the gateway's virtual address `0x00`. For a successor Slave, the predecessor is the preceding Slave.

`0x00` appears in T-Token only as the "gateway virtual predecessor address". It does not mean that the gateway is a station or a predecessor station. It simply indicates that the gateway is responsible for sending the initial token.

The terminology in this section describes only T-MODBUS's local understanding of token order. Actual token creation, forwarding, and takeover are handled by Token-Stack. A device stores only the next target node parsed by Token-Stack.

The **Round Seq** mentioned in this document is Token-Stack's `TOKEN_SEQ`.

---

## 3. Function Code Allocation

| Function Code | Name              | Direction               | Applicable WorkMode                                             |
| ------------- | ----------------- | ----------------------- | --------------------------------------------------------------- |
| `0x41`        | T-Subscribe       | Gateway → Device        | TCP_ACTIVE / RS485_TOKEN / AUTO                                 |
| `0x42`        | T-Notify          | Device → Gateway        | TCP_ACTIVE / RS485_TOKEN / AUTO                                 |
| `0x43`        | T-NotifyConfirmed | Device → Gateway        | TCP_ACTIVE / RS485_TOKEN / AUTO                                 |
| `0x44`        | T-NotifyAck       | Gateway → Device        | TCP_ACTIVE / RS485_TOKEN / AUTO                                 |
| `0x45`        | T-ReadCapability  | Gateway → Device        | All T-MODBUS devices                                            |
| `0x46`        | T-Schedule        | Gateway → Broadcast     | RS485_TOKEN only                                                |
| `0x47`        | T-Token           | Gateway/Device → Device | RS485_TOKEN only (gateway sends the initial token using `0x00`) |
| `0x48`        | T-Recover         | Gateway → Broadcast     | RS485_TOKEN only                                                |
| `0x49`        | T-Resume          | Gateway → Broadcast     | RS485_TOKEN only                                                |
| `0x4A`        | T-SetWorkMode     | Gateway → Device        | Dual-mode devices                                               |
| `0x46–0x49`   | Reserved          | —                       | Defined by Token-Stack; not redefined by T-MODBUS               |

---

## 4. T-Subscribe (`0x41`)

The gateway sends subscription policies to a device. A single request can carry multiple entries.

### 4.1 Request PDU

```text
[Subscriber ID 2B] [Operation 1B] [Entry Count 1B] [Entry 1..N]
```

| Field         | Length  | Description                                                                          |
| ------------- | -------:| ------------------------------------------------------------------------------------ |
| Subscriber ID | 2B      | Generated by the gateway to identify the subscription context. `0x0000` is reserved. |
| Operation     | 1B      | `0x01` = create/refresh; `0x02` = cancel all; `0x03` = cancel specified entries      |
| Entry Count   | 1B      | Number of entries carried in this request. Must be 0 when Operation = `0x02`.        |
| Entry         | 22B × N | Subscription entry; see 4.2                                                          |

### 4.2 Subscription Entry (22B)

| Offset | Length | Field         | Description                                                                    |
| ------:| ------:| ------------- | ------------------------------------------------------------------------------ |
| 0      | 5B     | Address       | Address descriptor; see 2.2                                                    |
| 5      | 1B     | Report Mode   | Reporting mode; see 4.3                                                        |
| 6      | 2B     | Flags         | Flags; see 4.4                                                                 |
| 8      | 4B     | Deadband      | Change deadband. For Coil/DI, set to `0x00000001` to trigger on state changes. |
| 12     | 2B     | Period        | Periodic reporting interval in seconds; used by PERIODIC mode                  |
| 14     | 2B     | Min Interval  | Minimum reporting interval in seconds; applies to all modes. `0` = unlimited   |
| 16     | 2B     | Heartbeat     | Maximum silence interval in seconds. `0` = heartbeat disabled                  |
| 18     | 2B     | Event Rule ID | References an event rule on the device. `0` = none                             |
| 20     | 2B     | Reserved      | Reserved; set to `0x0000`                                                      |

### 4.3 Report Mode

| Value  | Mode                     | Behavior                                                                                                               |
| ------ | ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `0x00` | DISABLED                 | No ordinary reports are generated. If `Flags.bit3=1`, events can still trigger reports.                                |
| `0x01` | PERIODIC                 | Reports at the interval specified by Period. Deadband and Heartbeat are ignored.                                       |
| `0x02` | ON_CHANGE                | Reports when the value changes beyond Deadband and the time since the previous report is ≥ Min Interval.               |
| `0x03` | ON_CHANGE_WITH_HEARTBEAT | Reports on changes; if no report occurs within Heartbeat, the current value is forcibly reported. Recommended default. |
| `0x04` | EVENT_ONLY               | Reserved and not recommended. Equivalent to DISABLED + `Flags.bit3=1`.                                                 |

### 4.4 Flags

| Bit     | Name               | Description                                                   |
| ------- | ------------------ | ------------------------------------------------------------- |
| bit0    | CONFIRMED          | Ordinary reports use T-NotifyConfirmed                        |
| bit1    | WITH_TIMESTAMP     | Reports include a 4B timestamp                                |
| bit2    | WITH_QUALITY       | Reports include a quality code                                |
| bit3    | EVENT_ENABLE       | Enables event reporting; can be combined with any Report Mode |
| bit4    | EVENT_CONFIRMED    | Event reports use T-NotifyConfirmed                           |
| bit5    | HEARTBEAT_AS_EVENT | Marks heartbeat reports as event-type reports                 |
| bit6–15 | Reserved           | Set to 0                                                      |

Event reporting is an additional enable switch; it does not replace Report Mode. `ON_CHANGE_WITH_HEARTBEAT + EVENT_ENABLE` is the most practical combination.

### 4.5 Operation Semantics

| Operation | Behavior                                                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `0x01`    | Matches entries by Address. If an entry already exists, refreshes its parameters and resets its lease. Otherwise, adds a new entry. |
| `0x02`    | Cancels all entries under the specified Subscriber ID. Entry Count = 0.                                                             |
| `0x03`    | Cancels only entries matching Address. Nonexistent entries are skipped.                                                             |

### 4.6 Response

Success:

`0x41 + Subscriber ID (2B) + 0x00`

Failure: Private exception response format. The operation is atomic: if any entry fails, no entries are created. The response returns the index of the first failed entry.

```text
[0x41 | 0x80] [Exception Code 1B] [Failed Entry Index 1B]
```

Notes:

- In RTU mode, Entry Count must be ≤ 11. In TCP mode, Entry Count must be ≤ 255.
- If the number of entries exceeds the limit, the gateway sends multiple Operation=`0x01` requests. Multiple `0x01` requests using the same Subscriber ID have append/refresh semantics; atomicity across separate requests is not required.
- Atomicity applies only within a single request. The gateway is responsible for coordinating multiple requests. If a request fails, the gateway sends Operation=`0x02` to clear the Subscriber ID.

### 4.7 Lease

- The device maintains a lease for each Subscriber ID. The default is 600 seconds (readable through T-ReadCapability or configurable through Holding Registers).
- The gateway should send an Operation=`0x01` refresh at the halfway point of the lease.
- If the lease expires without being refreshed, the device automatically deletes all entries under that Subscriber ID and stops reporting them.
- All subscriptions are lost after a device reboot and must be sent again by the gateway.

---

## 5. T-Notify (`0x42`)

Device-initiated reporting. No ACK is required.

### 5.1 PDU

```text
[Subscriber ID 2B] [Report Sequence 2B] [Fragment Index 1B] [Fragment Total 1B]
[Timestamp 4B]                 (optional, when Flags.bit1=1)
[Entry Count 1B]
[Entry 1..N]
```

### 5.2 Reporting Entry

| Field       | Length   | Description                                                                                                       |
| ----------- | --------:| ----------------------------------------------------------------------------------------------------------------- |
| Address     | 5B       | Address descriptor                                                                                                |
| Value       | Variable | See 5.3                                                                                                           |
| Quality     | 1B       | Optional: 0 = normal, 1 = fault, 2 = stale, 3 = forced                                                            |
| Flags       | 1B       | bit0 = heartbeat; bit1 = event; bit2 = includes change mask; bit3 = last frame; bit4 = ACK_TIMEOUT_ERROR [Note 1] |
| Change Mask | Variable | Optional, `ceil(Count/8)` bytes. Bit i corresponds to a change at Start+i.                                        |

Report Sequence is generated by the device and increases monotonically. It is used for deduplication and out-of-order detection.

**[Note 1]** This frame is an error notification for a T-NotifyConfirmed (`0x43`) acknowledgment timeout. It is used in both TCP_ACTIVE and RS485_TOKEN modes. In token mode, this is the final frame sent before the device stops transmitting.

### 5.3 Value Encoding

| AddrKind    | Value Length          | Encoding                  |
| ----------- | --------------------- | ------------------------- |
| `0x01` Coil | `ceil(Count/8)` bytes | Lower address → lower bit |
| `0x02` DI   | `ceil(Count/8)` bytes | Lower address → lower bit |
| `0x03` HR   | `Count × 2B`          | Big-Endian                |
| `0x04` IR   | `Count × 2B`          | Big-Endian                |

### 5.4 Fragmentation

A single-frame PDU must not exceed the Modbus RTU ADU limit (256B).

If the data is too long, it is split into fragments:

- Fragment Index: `0–N-1`
- Fragment Total: `N`
- All fragments use the same Report Sequence.
- All entries in the final fragment set `Flags.bit3=1`.

The gateway merges the fragments after receiving all of them. If the fragments are not fully received before timeout, the incomplete report is discarded and the fragment loss is recorded.

---

## 6. T-NotifyConfirmed (`0x43`) and T-NotifyAck (`0x44`)

### 6.1 T-NotifyConfirmed

The PDU is identical to T-Notify; the function code is `0x43`.

After sending `0x43`, the device waits for a matching T-NotifyAck (`0x44`). The timeout is `REPORT_TIMEOUT`. Retransmission is not allowed.

**Handling when `0x44` is not received before timeout:**

- **RS485_TOKEN:** The device first sends one `0x42` error notification (`Entry Flags.bit4=ACK_TIMEOUT_ERROR`, carrying the original Subscriber ID; Report Sequence uses a new monotonically increasing value and does not carry the original Seq). It then does not send T-Token and enters **acknowledgment-fault silence**. It sends neither data nor tokens and waits for the gateway's T-Recover or a new T-Schedule. The `0x42` error notification is the final transmission from the device before it stops transmitting.
- **TCP_ACTIVE:** The device sends one `0x42` error notification (`Entry Flags.bit4=ACK_TIMEOUT_ERROR`, carrying the original Subscriber ID and using a new sequence number). The connection remains active, and other entries continue to communicate normally.

`Entry Flags.bit4=1` in an error notification means that acknowledgment of the most recent `0x43` for that entry failed. The gateway can match the entry by its address. The device records the failure count. Whether the entry continues to use `0x43` is determined by the gateway through a new T-Subscribe request.

The error notification has `Entry Count=1`. Address is set to the address of the entry corresponding to the original `0x43`. The gateway matches the notification by this address.

### 6.2 T-NotifyAck

```text
[Subscriber ID 2B] [Report Sequence 2B] [Status 1B]
```

| Status | Meaning                                                         |
| ------ | --------------------------------------------------------------- |
| `0x00` | Received and processed                                          |
| `0x01` | Received but discarded (for example, because the cache is full) |
| `0x02` | Subscription has become invalid                                 |

Notes:

- When the device receives `0x02`, it stops confirmed reporting for that Subscriber ID and waits for a new T-Subscribe.
- When the gateway receives ACK_TIMEOUT_ERROR, it records the fault. The gateway decides whether to subscribe again.

---

## 7. T-ReadCapability (`0x45`)

The gateway reads device capabilities before subscribing or changing the work mode, allowing it to select an appropriate fallback strategy.

### 7.1 Request

```text
[0x45]
```

### 7.2 Response

```text
[0x45] [Byte Count 1B] [Capability Data]
```

| Offset | Length | Field               | Description                                                                                                                                                                         |
| ------:| ------:| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | 1B     | Version Major       | T-MODBUS major version                                                                                                                                                              |
| 1      | 1B     | Version Minor       | T-MODBUS minor version                                                                                                                                                              |
| 2      | 1B     | Supported WorkModes | Bitmap: bit0 = STANDARD, bit1 = TCP_ACTIVE, bit2 = RS485_TOKEN, bit3 = AUTO                                                                                                         |
| 3      | 1B     | Current WorkMode    | Currently active mode. In AUTO mode, this is the actual resolved mode.                                                                                                              |
| 4      | 1B     | Default WorkMode    | Factory-default mode                                                                                                                                                                |
| 5      | 1B     | WorkMode Flags      | bit0 = mode locked (cannot be changed); bit1 = AUTO resolved; bit2 = supports hot switching                                                                                         |
| 6      | 1B     | Supported Modes     | bit0 = PERIODIC, bit1 = ON_CHANGE, bit2 = ON_CHANGE_WITH_HEARTBEAT                                                                                                                  |
| 7      | 1B     | Supported AddrKind  | bit0 = C, bit1 = D, bit2 = H, bit3 = I                                                                                                                                              |
| 8      | 2B     | Max Entries         | Maximum number of subscription entries                                                                                                                                              |
| 10     | 1B     | Max Subscriber IDs  | Maximum number of concurrent Subscriber IDs                                                                                                                                         |
| 11     | 2B     | Max Heartbeat       | Maximum heartbeat interval in seconds                                                                                                                                               |
| 13     | 1B     | Feature Flags       | bit0 = timestamp; bit1 = quality code; bit2 = confirmed reporting; bit3 = fragmentation; bit4 = events; bit5 = floating-point Deadband; bit6 = token mode; bit7 = CanInitiateNotify |
| 14     | 2B     | Default Lease       | Default lease duration in seconds                                                                                                                                                   |
| 16     | 1B     | Turnaround Time     | Send/receive turnaround time in ms; token mode only                                                                                                                                 |

**Gateway parsing rules:**

1. If Supported WorkModes contains only bit1, the device is TCP-only and uses TCP_ACTIVE.
2. If it contains only bit2, the device is RS485-only and uses RS485_TOKEN.
3. If it contains bit1 + bit2 + bit3, the device is dual-mode and follows Current WorkMode. If a mode change is required, send T-SetWorkMode.
4. If no T-MODBUS mode bit is present, or the device returns exception `0x01`, it is a standard Modbus device and standard polling is used.

---

## 8. T-SetWorkMode (`0x4A`)

Dual-mode devices allow the gateway to switch their work mode. Single-mode devices return a mode-locked error.

### 8.1 Request

```text
[0x4A] [Target WorkMode 1B]
```

| Field             | Description                                              |
| ----------------- | -------------------------------------------------------- |
| Target WorkMode   | `0x01` = TCP_ACTIVE, `0x02` = RS485_TOKEN, `0x03` = AUTO |
| `0x00` (STANDARD) | Cannot be used as a target value.                        |

### 8.2 Response

```text
[0x4A] [Status 1B] [Current WorkMode 1B]
```

| Status | Meaning                                                                              |
| ------ | ------------------------------------------------------------------------------------ |
| `0x00` | Success; mode has taken effect                                                       |
| `0x01` | Mode not supported                                                                   |
| `0x02` | Mode locked; cannot be changed (single-mode device)                                  |
| `0x03` | Switching in progress; takes effect later. Confirm by querying Current WorkMode.     |
| `0x04` | Active subscriptions or a token round currently exist. Cancel them before switching. |

### 8.3 Switching Semantics

- **Switch to TCP_ACTIVE:** The device stops the token state machine and ignores T-Schedule/T-Token. It sends T-Notify directly according to its subscription configuration.
- **Switch to RS485_TOKEN:** The device stops sending T-Notify autonomously, clears its token state, and waits for the next T-Schedule.
- **Switch to AUTO:** The device resolves its actual mode according to the currently active physical interface.
- All subscriptions should be canceled before switching (T-Subscribe Op=`0x02`) to avoid lost or duplicate reports during the transition. The gateway is responsible for orchestration: cancel subscriptions → switch mode → subscribe again.
- The mode configuration is persistent and restored after reboot.

---

## 9. RS485 Token Adaptation

MC-T-MODBUS is built on two foundations: standard Modbus and Token-Stack.

- **Modbus:** Responsible for standard Modbus RTU communication and data exchange.
- **Token-Stack:** Responsible for token creation, scheduling, forwarding, state management, and exception recovery.

MC-T-MODBUS combines token management with the Modbus communication process by invoking the APIs provided by Token-Stack. During program execution, the relevant APIs are called repeatedly according to the communication flow, coordinating token control with Modbus data exchange.

All token-related commands, frame formats, state management, and operating rules follow the public Token-Stack specification. MC-T-MODBUS no longer independently defines token instructions such as T-Schedule, T-Token, T-Recover, or T-Resume, nor does it define a separate token state machine.

### 9.1 Token Frame

The token frame uses the fixed MAGIC value `0xF8`. Its frame format, CRC16, and field semantics follow Token-Stack sections 4.1 and 4.2. T-MODBUS does not define an additional token-frame structure.

### 9.2 Schedule Table

The node schedule table is published through Token-Stack's `CMD_TOKEN_SCHEDULE`. Refer to Token-Stack sections 5.3.1 and 8.6 for the detailed definition.

The gateway completes publication by calling:

- `token_set_station_list()`
- `token_publish_schedule()`

### 9.3 Device-Side Token Processing

A device does not maintain the complete token list. It stores only the next target node, `token_next_station_id`, as parsed by Token-Stack.

The device participates in token circulation through:

- `station_token_process()`
- `token_acquire()`
- `token_release()`

If the next target node is unknown, the device reports `CMD_TOKEN_STATUS + ERROR` according to Token-Stack section 3.3, allowing the Master to take over.

**Implementation constraint:** A device should release the token within `TOKEN_WAIT_TIMEOUT` after completing transmission of its business data. An acknowledgment timeout while waiting for `0x43` must follow the Token-Stack exception path and must not block token release.

### 9.4 Exception Recovery

Token creation, release, forwarding, timeout handling, and exception recovery are all handled by Token-Stack.

When the Master takes over after an exception, it uses Token-Stack's `CMD_TOKEN_RECOVER`. To resume the current round, it uses `CMD_TOKEN_RELEASE` without updating `TOKEN_SEQ`.

T-MODBUS does not define T-Recover/T-Resume or their frame formats.

This chapter applies only to RS485_TOKEN mode and to AUTO mode when it resolves to RS485 Token mode. It does not apply to TCP_ACTIVE mode.

---

## 10. TCP_ACTIVE Mode Behavior

The device and gateway communicate over an independent full-duplex connection. The device can send T-Notify at any time, without a token.

**Recommended connection model:** The device acts as a TCP client and actively connects to the gateway's T-MODBUS port, maintaining a persistent connection. The device can send T-Notify at any time over this connection, while the gateway can send T-Subscribe and standard read requests over the same connection.

**Secondary connection model:** The gateway acts as a client and connects to the device. The device firmware must explicitly allow it to send `0x42`/`0x43` autonomously over an established connection and declare `CanInitiateNotify` in Feature Flags.

Device behavior:

- Ignore T-Schedule / T-Token / T-Recover / T-Resume.
- Determine whether to report according to T-Subscribe configuration and send T-Notify directly.
- When receiving T-SetWorkMode(`0x02`), if the device is dual-mode, switch modes according to 8.3.

The MBAP fields for active frames are defined in 2.4.

---

## 11. AUTO Mode Resolution

When a dual-mode device is set to AUTO, its actual behavior is determined by the currently active physical interface:

- Ethernet link active → operate as TCP_ACTIVE.
- RS485 link active → operate as RS485_TOKEN.
- Only one link is active at a time. When the link changes, the device resolves the mode again and clears subscription state and token state from the previous mode.
- The gateway reads the actual resolved mode through Current WorkMode in T-ReadCapability. `WorkMode Flags.bit1=1` indicates that AUTO has been resolved.

When a link switch occurs while a T-Notify transmission is in progress, the device discards incomplete fragments and does not retransmit them. The gateway should cancel subscriptions before switching, following the orchestration sequence in 8.3.

---

## 12. Relationship Between Reporting Modes and Effective Parameters

| Mode                     | Period  | Deadband | Min Interval | Heartbeat | EVENT_ENABLE                        |
| ------------------------ | ------- | -------- | ------------ | --------- | ----------------------------------- |
| DISABLED                 | —       | —        | —            | —         | Can be combined; event reports only |
| PERIODIC                 | Used    | Ignored  | Effective    | Ignored   | Can be combined                     |
| ON_CHANGE                | Ignored | Used     | Effective    | Ignored   | Can be combined                     |
| ON_CHANGE_WITH_HEARTBEAT | Ignored | Used     | Effective    | Used      | Can be combined                     |

- Min Interval applies to all ordinary reports. Event reports are not restricted by it.
- Deadband is compared using the absolute difference between raw Value values. Coil/DI always use state changes. When Feature Flags.bit5=1, register Deadband is interpreted as IEEE754 floating-point; otherwise, it is interpreted as an unsigned fixed-point integer.
- In TCP_ACTIVE mode, the device evaluates reporting conditions and reports autonomously. In RS485_TOKEN mode, the device evaluates and reports when the token reaches it. The evaluation criteria are identical.

---

## 13. Error Codes

### 13.1 Standard Modbus Exception Codes

| Code   | Meaning                                   |
| ------ | ----------------------------------------- |
| `0x01` | Illegal Function (T-MODBUS not supported) |
| `0x02` | Illegal Data Address                      |
| `0x03` | Illegal Data Value                        |
| `0x04` | Slave Device Failure                      |

### 13.2 Private Exception Codes

| Code   | Meaning                                                          |
| ------ | ---------------------------------------------------------------- |
| `0x81` | Unsupported Report Mode                                          |
| `0x82` | Insufficient subscription resources                              |
| `0x83` | Point does not support reporting                                 |
| `0x84` | Unsupported AddrKind                                             |
| `0x85` | Invalid Subscriber ID                                            |
| `0x86` | Subscription expired                                             |
| `0x87` | Incomplete fragmentation or out-of-order sequence                |
| `0x88` | Invalid Event Rule ID                                            |
| `0x89` | Unsupported target WorkMode                                      |
| `0x8A` | WorkMode locked; cannot be changed                               |
| `0x8B` | Mode-switch conflict (active subscription or token round exists) |

Token-mechanism exceptions are uniformly reported by Token-Stack through `TOKEN_WORD.ERROR` or `token_error_code`. T-MODBUS does not define private exception codes for token-related errors.

---

## 14. Typical Interaction Sequences

### 14.1 Gateway Identifies Device Mode

```text
Gateway → Device   T-ReadCapability (0x45)
Device → Gateway   Capability Response

Gateway parses:
  Supported WorkModes=0x04, Current=0x02 → RS485-only device; use token mode
  Supported WorkModes=0x02, Current=0x01 → TCP-only device; use active reporting
  Supported WorkModes=0x0E, Current=0x01 → Dual-mode device; currently TCP_ACTIVE
  Exception 0x01 returned → Standard Modbus device; use standard polling
```

### 14.2 Dual-Mode Device Switches from TCP_ACTIVE to RS485_TOKEN

```text
Gateway → Device    T-Subscribe (0x41, Op=0x02, SubID=0x0001)   # Cancel subscription
Device → Gateway    0x41 ACK
Gateway → Device    T-SetWorkMode (0x4A, Target=0x02)
Device → Gateway    0x4A Status=0x00, Current=0x02
Gateway → Broadcast T-Schedule (0x46, Round Seq=1, [device list])
Device → Bus        Reports according to token order
```

### 14.3 TCP_ACTIVE Mode: Create Subscription and Report Actively

```text
Gateway → Device   T-ReadCapability (0x45)
Device → Gateway   Capability Response (Current=0x01)

Gateway → Device   T-Subscribe (0x41, Op=0x01, SubID=0x0001,
                   Entries=[C 00 02 00 01, H 00 64 00 04])
Device → Gateway   0x41 ACK

Device → Gateway   T-Notify (0x42, SubID=0x0001, Seq=1, ...)
(Value changes)
Device → Gateway   T-Notify (0x42, SubID=0x0001, Seq=2, Flags.bit2=1,
                   includes change mask)
(Heartbeat expires without changes)
Device → Gateway   T-Notify (0x42, SubID=0x0001, Seq=3, Flags.bit0=1,
                   heartbeat)
```

### 14.4 RS485_TOKEN Mode: One Complete Scheduling Round

**Description:** The gateway controls the start time of a token round, the response window for the first node, and the restart timing after recovery through Token-Stack.

Unified device-side rule: All Slaves wait for a `CMD_TOKEN_RELEASE` parsed by Token-Stack and addressed to the local node. The first node is designated by the Master through `CMD_TOKEN_RELEASE`.

```text
Gateway → Broadcast  CMD_TOKEN_SCHEDULE
                     (TOKEN_SEQ=5, TOKEN_LIST=[01,02,03,...,64])

Gateway waits ≥ Turnaround Time + schedule-processing margin

Gateway → Bus        CMD_TOKEN_RELEASE
                     (TOKEN_SEQ=5, STATION_ID=01, StationParamFlag=0)

Device 01 → Bus      T-Notify(0x42) + CMD_TOKEN_RELEASE
                     (TOKEN_SEQ=5, STATION_ID=02, StationParamFlag=1)

Device 02 → Bus      T-Notify(0x42) + CMD_TOKEN_RELEASE
                     (TOKEN_SEQ=5, STATION_ID=03, StationParamFlag=1)

Device 03 → Bus      T-Notify(0x42) + CMD_TOKEN_RELEASE
                     (TOKEN_SEQ=5, STATION_ID=04, StationParamFlag=1)

...

Device 64 → Bus      T-Notify(0x42) + CMD_TOKEN_RELEASE
                     (TOKEN_SEQ=5, STATION_ID=00, StationParamFlag=1)

Gateway: After the round ends, it may insert the discovery window described
         in 16.3. The next round's CMD_TOKEN_SCHEDULE may include newly
         discovered devices.
```

### 14.5 RS485_TOKEN Mode: Recovery from Device Failure

```text
Device 05 fails and does not release the token.

Gateway timeout → CMD_TOKEN_RECOVER (TOKEN_SEQ=6, STATION_ID=05)

Gateway performs a standard read test on Device 05 → No response

Gateway → CMD_TOKEN_RELEASE
          (TOKEN_SEQ=6, STATION_ID=06, StationParamFlag=0)
          to start a new round

Device 06 acts as the first node of the new round, and token circulation continues.

In the next round, the gateway's CMD_TOKEN_SCHEDULE removes Device 05.
```

If a device's `0x43` acknowledgment times out in RS485_TOKEN mode, that device stops transmitting and does not release the token. The current round therefore incurs the cost of waiting for the Master to detect the timeout and take over through `CMD_TOKEN_RECOVER`. Whether the device is removed from or retained in the next round's schedule table is determined by the gateway.

---

## 15. Compatibility with Standard Modbus

1. The behavior of standard function codes 01/02/03/04/05/06/15/16 remains unchanged. The gateway can directly read any point at any time, regardless of subscription state or work mode.
2. A standard Modbus device that does not support T-MODBUS returns `0x01` for `0x45`. The gateway then falls back to standard batch-read polling. All other private function codes are silently discarded.
3. Points in subscription entries must exist in the device address space. An out-of-range address returns `0x02`.
4. Subscription contexts (Subscriber ID, entries, and leases) may be lost on power failure. Default point policies and work-mode configuration are persistent and define local behavior when no subscription exists.
5. If the same physical point is subscribed to by multiple Subscriber IDs, the device reports separately for each subscription and does not merge them. Insufficient resources return `0x82`.
6. Token mode can coexist with standard reads: the gateway does not send standard reads during a token round. Standard read tests and debugging are allowed between token rounds or during T-Recover processing.

---

## 16. Device Joining and Automatic Network Formation

### 16.1 Overall Model

Each token-mode round consists of two parts:

1. **Scheduling round:** The gateway broadcasts T-Schedule, and devices in the list report in token order. This is the primary communication phase.
2. **Inter-round discovery window:** After the current T-Schedule has completed and before the next round starts, the gateway actively unicasts probes to selected addresses according to its configuration to discover new devices and add them to the next T-Schedule.

The format of `CMD_TOKEN_SCHEDULE` remains unchanged (see Token-Stack 5.3.1). Discovery is an independent unicast exchange at the round boundary. It does not occupy the token flow or modify the schedule-table structure.

Devices do not need to know about "automatic network formation". They do only two things:

- On receiving T-Schedule, execute the procedure in 9.3.
- On receiving `0x45` or a standard read request, respond normally.

All discovery logic resides on the gateway.

### 16.2 Discovery Configuration

The following parameters belong to the gateway-side network-formation configuration. They should be persisted in the gateway's non-volatile storage and restored after reboot. Devices are unaware of these parameters.

| Parameter           | Description                                                                     | Default          |
| ------------------- | ------------------------------------------------------------------------------- | ---------------- |
| Discovery Count (N) | Number of addresses probed after each round. `0` = automatic discovery disabled | 2                |
| Discovery Timeout   | Response timeout for an individual discovery frame                              | 1s, configurable |
| Discovery Mode      | Method for generating the scan set: ALL / RANGE / LIST                          | ALL              |
| Discovery Range     | Valid when Mode=RANGE. Inclusive Start–End range, `1≤Start≤End≤247`             | 1–247            |
| Discovery List      | Explicit address list, valid when Mode=LIST, up to 247 entries                  | Empty            |
| Discovery Frame     | Unicast T-ReadCapability (`0x45`)                                               | `0x45`           |
| Scan Cursor         | Current position within the scan set                                            | First entry      |

When N=0, the gateway runs only the preconfigured T-Schedule and performs no probing. This is equivalent to purely manual configuration.

### 16.3 Per-Round Procedure

```text
Round R:

  Gateway → Broadcast
      CMD_TOKEN_SCHEDULE
      (TOKEN_SEQ=R, TOKEN_LIST=[current device list])

  If Device Count > 0:
      Gateway → Bus
          CMD_TOKEN_RELEASE
          (TOKEN_SEQ=R, STATION_ID=first node, StationParamFlag=0)
          # Initial token

      Devices in the list report in token order.

      The last device sends the token back to the Master.
      The current round ends.

  If Device Count = 0:
      Skip the initial CMD_TOKEN_RELEASE and enter the discovery window directly.


Inter-round discovery window (up to N probes, where N=Discovery Count;
send one probe at a time and wait for each response):

  Gateway → Unicast
      T-ReadCapability (0x45) to the address currently pointed to by Scan Cursor

  Wait for Discovery Timeout:

      Normal capability response received:
          Add address to the "pending additions" set.

      Exception 0x01 received:
          Exclude the address and record that it is a standard Modbus device.

      No response before timeout:
          Skip the address.

  Advance Scan Cursor by one position.

  Repeat until all N addresses for this round have been probed.


Round R+1:

  TOKEN_LIST in CMD_TOKEN_SCHEDULE =
      original list + devices in the current round's "pending additions" set.

  Regenerate the scan set, excluding devices already added to the network.

  Continue.
```

**Example:** Four devices, addresses 1–4, are currently configured. Discovery Mode=ALL and N=2.

After the first round completes:

- The gateway sends `0x45` to address 5. No response is received before timeout.
- The gateway sends `0x45` to address 6. A normal capability response is received, so address 6 is added to the pending-additions set.
- The next round's T-Schedule includes address 6.

Discovery is performed one address at a time: send one probe and wait for its response before sending the next. It is not broadcast. Each discovery frame has an independent timeout, and timeouts do not affect one another.

### 16.4 Scan Set and Cursor Rules

#### 16.4.1 Scan Set Generation

| Discovery Mode | Set Contents                                                     | Example                   |
| -------------- | ---------------------------------------------------------------- | ------------------------- |
| ALL            | All addresses from 1–247                                         | Full scan by default      |
| RANGE          | All addresses within the inclusive Discovery Range               | 10–20 → 11 addresses      |
| LIST           | Discovery List sorted in ascending order with duplicates removed | [5,6,10,20] → 4 addresses |

After generation, perform the following three operations:

1. Remove duplicates and sort addresses in ascending order.
2. Remove addresses already present in the current schedule table. Devices already in the network do not need to be queried again.
3. If the result is empty, do not perform discovery during this round. Keep Scan Cursor unchanged until the configuration or schedule table changes, at which point the scan set is regenerated.

#### 16.4.2 Cursor Rules (Shared by All Three Modes)

1. Scan Cursor points to a position within the scan set, not to an absolute address.
2. After each round, take up to N addresses starting from the cursor position. Send a unicast `0x45` to each address and wait for its Discovery Timeout before proceeding.
3. After each probe, advance the cursor by one position. Wrap to the first entry when the end of the set is reached.
4. After wrapping, continue to skip addresses already in the schedule table. Such addresses are removed when the scan set is generated. Devices added during runtime are removed when the scan set is regenerated in the next round.
5. If the set is empty or N=0, do not perform discovery. Token rounds continue normally.
6. An address that has already responded and entered the pending-additions set during the current round is not queried again within that round.

#### 16.4.3 Configuration Examples

| Scenario                     | Configuration         | Behavior                                                                                                            |
| ---------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Fully automatic discovery    | ALL, N=2              | Probe 2 addresses per round, starting at 1 and wrapping after 247                                                   |
| Only interested in 10–20     | RANGE 10–20, N=2      | Probe 2 addresses per round from the set [10..20]. All 11 addresses are scanned in 6 rounds, then the cursor wraps. |
| Several specified candidates | LIST [5,6,10,20], N=2 | Round 1 probes 5 and 6; Round 2 probes 10 and 20; then wraps.                                                       |
| Pure preconfiguration        | N=0 or empty scan set | No discovery                                                                                                        |

#### 16.4.4 Interaction with Existing Devices and Schedule-Table Changes

- After a device is added to the schedule table, it is automatically removed when the scan set is regenerated for the next round and is no longer queried.
- If a device is removed from the schedule table and its address is within the scan set, it is included again in the next round and can be rediscovered.
- When the user changes Discovery Mode / Range / List, regenerate the scan set immediately and reset Scan Cursor to the first entry.
- Changing N does not reset the cursor; it only changes the number of addresses probed per round.
- A device discovered and added during runtime does not affect the scan set already generated for the current round. It is removed when the set is regenerated in the next round.

### 16.5 How Discovered Devices Are Added

- A device that returns a normal capability response enters the pending-additions set. A device returning exception `0x01` is excluded. An address that times out is skipped.
- The next round's T-Schedule includes these devices. Their order is determined by the gateway; appending them in ascending address order is recommended.
- After receiving `CMD_TOKEN_SCHEDULE`, a new device determines its own position and next target node according to Token-Stack 8.6 and begins participating in token forwarding from the next round.
- Before receiving T-Schedule, a new device remains in bypass state. It can respond to `0x45` and standard read requests, as specified in 9.1, and can therefore be discovered.
- The gateway confirms that a device supports T-MODBUS when it receives a `0x45` response. If exception `0x01` is returned, the device is excluded and not added.
- After a device is added, its address is automatically removed from the scan set in the next round to avoid repeated probing.
- If a device responds but the schedule table is full (≥247) or its address conflicts with an existing device, the gateway records an exception and does not add it. Manual handling is required.

### 16.6 Mixed Mode: Preconfiguration + Automatic Discovery

| User Configuration                                         | Discovery Configuration | Behavior                                                                                   |
| ---------------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------ |
| Fully configure 100 devices                                | N=0                     | Pure preconfiguration; no probing                                                          |
| Configure 4 devices and discover the rest automatically    | ALL, N=2                | Run devices 1–4, then scan the full address space between rounds and gradually add devices |
| Configure 4 devices and only supplement the 10–20 range    | RANGE 10–20, N=2        | Run devices 1–4, then probe only addresses 10–20 between rounds                            |
| Configure 4 devices and supplement only several candidates | LIST [5,6,10,20], N=2   | Run devices 1–4, then query only those four addresses between rounds                       |
| Empty configuration; discover only specified devices       | LIST [...], N>0         | Run an empty round, then discover devices one by one from the specified list               |
| Empty configuration; fully automatic network formation     | ALL, N=2                | Run an empty round, then discover devices one by one starting at address 1                 |

Manual configuration and automatic discovery can coexist. The user can set N to 0 at any time to disable automatic discovery and run only the current schedule table.

### 16.7 First Round and Empty Lists

- **Empty list:** `TOKEN_LIST_COUNT=0` in CMD_TOKEN_SCHEDULE. The gateway does not send an initial CMD_TOKEN_RELEASE and enters the discovery window directly. Discovered devices are added to the next round, and normal token circulation begins in the second round.
- **Single device:** That device is the first Slave, with predecessor `0x00`. After receiving the initial token, it reports and sends the token back to the Master. When the gateway receives it, the round ends and discovery begins.
- **The first round is not special:** It is an ordinary round. The only difference is whether the list is complete. The protocol does not distinguish a "first round".
- **Device powers on after the first round:** After powering on, the device enters bypass state and waits for T-Schedule. It can respond to standard reads. The gateway discovers and adds it in a subsequent scan. The device is not required to retransmit historical data.

### 16.8 Compatibility

- Discovery uses unicast `0x45`. Standard Modbus devices return `0x01`, allowing the gateway to exclude them.
- Discovery does not change the T-Schedule format, add function codes, or conflict with token circulation.
- There is no token flow on the bus during discovery. Standard reads and `0x45` do not conflict. Chapter 15, item 6, already specifies that standard reads are allowed between rounds.
- A new device can respond to standard reads while in bypass state. This is a direct application of 9.1 and does not require the device to implement any additional "joining protocol".
- Devices do not need to know Discovery Mode / Range / List / Count. They only need to respond to `0x45`.

### 16.9 Boundaries and Exceptions

1. A discovery response is received, but its address conflicts with an existing device: record the conflict and do not add the device. Manual handling is required.
2. A device goes offline after responding but before the next round: the next token round times out at that device, and its successor does not receive the token. The system follows T-Recover and removes the device in the next round.
3. A discovery frame times out: skip the address according to Discovery Timeout and advance the cursor. Token circulation is unaffected.
4. The schedule table reaches its maximum device count (≤247): stop adding devices. Discovery may continue for recording purposes or be skipped according to configuration.
5. N is greater than the number of remaining unscanned addresses: probe only the remaining addresses in this round. The next round wraps to the first entry in the scan set.
6. Range is out of bounds: fall back to ALL and record a warning.
7. List contains address 0 or an address greater than 247: remove invalid entries. If all entries are invalid, the scan set is empty.
8. List contains duplicate addresses: remove duplicates.
9. The number of entries in List is not an integer multiple of N: the final round probes only the remaining entries, then wraps.
10. Two cases in which the generated scan set is empty must be distinguished:
    - The configuration itself is empty (for example, LIST is empty): discovery is disabled.
    - The set becomes empty after removing devices already in the network (for example, all addresses in RANGE 10–20 are already registered): no discovery is performed in this round. A subsequent schedule-table change may create new candidates.

### 16.10 Configuration Persistence

Discovery Mode / Range / List / Count / Timeout are gateway-side network-formation parameters. They should be persisted in the gateway's non-volatile storage and restored after reboot.

Devices are not required to know these parameters. A device only responds to `0x45`; it does not know whether it was discovered through a full scan, a range scan, or a list scan.

### 16.11 Relationship with T-Join (Reserved for Phase 3)

Phases 1 and 2 use inter-round active probing to discover devices. Devices do not need to request admission actively.

In Phase 3, T-Join may be introduced to allow devices to announce their presence to the gateway after powering on, reducing scanning overhead. T-Join does not change the token mechanism described in this document; it is only an additional discovery method. Discovery Mode / Range / List can be retained as fallback scanning mechanisms.

---

## 17. Recommended Implementation Path

### Phase 1: Work Modes + TCP Active Reporting

- T-ReadCapability exposes Supported WorkModes / Current / Default / Locked.
- T-SetWorkMode supports switching on dual-mode devices; single-mode devices remain locked.
- T-Subscribe + T-Notify + lease refresh cover PERIODIC, ON_CHANGE, and ON_CHANGE_WITH_HEARTBEAT.
- TCP-only devices use TCP_ACTIVE; standard Modbus devices use polling.

### Phase 2: RS485 Token Foundation

- Integrate Token-Stack and call `token_set_station_list()` / `token_publish_schedule()` / `token_start()` to start each round.
- Devices call `station_token_process()` / `token_acquire()` / `token_release()` to participate in token circulation.
- T-MODBUS does not implement its own token state machine. T-Schedule / T-Token / T-Recover / T-Resume are all provided by Token-Stack.
- RS485-only devices use RS485_TOKEN. Dual-mode devices can be switched to RS485_TOKEN.
- Implement gradual device admission through inter-round unicast discovery (`0x45`). Discovery Mode/Range/List/Count are configurable; Count=0 means pure preconfiguration.

### Phase 3: Confirmed Reporting and Advanced Features

- T-NotifyConfirmed + T-NotifyAck. On timeout, report failure through an error notification. Retransmission is not allowed.
- Event rule engine, Event Rule ID references, event debouncing, and event priorities.
- Device-initiated joining (T-Join) to reduce gateway scanning overhead.
- AUTO-mode link switching and state cleanup.

---

## 18. Key Design Constraints

1. **Work mode is a device-level configuration:** Single-mode devices are locked. Dual-mode devices default to TCP_ACTIVE and allow configuration. STANDARD cannot be selected as a target mode.
2. **Devices do not maintain a token ring:** Token creation, order coordination, and lost-token recovery are all handled by Token-Stack. T-MODBUS only calls Token-Stack APIs.
3. **Devices only need to know the next target:** After receiving CMD_TOKEN_SCHEDULE, a device stores only the next target node parsed by Token-Stack. It does not store the entire list.
4. **Timeout means silence, not token seizure:** When a device does not receive a token, it waits silently. The Master in Token-Stack executes CMD_TOKEN_RECOVER.
5. **Token order remains stable within a round:** This is guaranteed by Token-Stack's TOKEN_SEQ. T-MODBUS does not change the order midway through a round.
6. **Cancel subscriptions before switching modes:** This avoids lost or duplicate reports during switching. The gateway orchestrates the sequence.
7. **Preserve standard reads:** Do not send standard reads during a token round. Debugging and testing are allowed between rounds or during recovery.
8. **Event reporting is an additional enable switch:** It does not replace Report Mode.
9. **The address descriptor is fixed at 5B:** AddrKind + Start (2B) + Count (2B). Count=1 means a single point.
10. **Frame termination reuses 3.5 character times of silence:** No additional length field is introduced. Device receive logic remains consistent with standard Modbus.

---

**End of Document**

This specification covers T-MODBUS work-mode management (STANDARD / TCP_ACTIVE / RS485_TOKEN / AUTO), active reporting over non-exclusive media, centralized token scheduling over shared buses, mode switching, error handling, and fallback paths.

Work modes define clear behavioral boundaries:

- RS485-only devices are locked to token mode.
- TCP-only devices are locked to active reporting.
- Dual-mode devices default to active reporting and allow switching.
- Standard Modbus devices follow the standard Modbus path entirely.

---

## 19. Implementation Notes

1. **The ordering constraint between T-Notify and token release is not explicitly fixed.** The device is expected to "finish sending data before releasing the token". If T-Notify is split into multiple fragments, or if an ACK timeout occurs while waiting for `0x43`, token release may be delayed. It is recommended to add the following clarification to 9.3: the device should release the token within `TOKEN_WAIT_TIMEOUT` after completing transmission of its business data. An ACK timeout while waiting for `0x43` must follow the Token-Stack exception path and must not block token release.

2. **After a `0x43` acknowledgment timeout, "not sending the token and entering silence" incurs the cost of losing an entire round.** This is a design choice, but the document should state it explicitly: the device exits the current round. After detecting the timeout, the Master executes CMD_TOKEN_RECOVER. Whether the device is removed from or retained in the next round's schedule table is decided by the gateway. Section 6.1 currently describes the silent state but does not explicitly state the cost to the current round or who decides the device's status in the next round.

3. **The relationship between subscription leases and token-round periods is not specified.** The default lease is 600 seconds. This is not an issue if token rounds occur much more frequently than the lease. However, if a device remains outside the schedule table for an extended period, its subscription may expire, and the gateway needs to be aware of this. It is recommended to add the following clarification to 4.7: lease refresh is independent of token rounds. The gateway is responsible for refreshing subscriptions at the halfway point of the lease, regardless of whether the device is currently participating in token circulation.

4. **The reliability boundary of `0x43` in TCP_ACTIVE mode needs to be stated clearly because retransmission is not allowed.** The document describes the semantics as "at-least-once delivery + application-layer acknowledgment", but after `0x43` times out, the device only sends an error notification and does not retransmit. The actual semantics are therefore "at-most-once delivery + failure notification". This is a valid design, but the wording must be precise to avoid users assuming that retransmission is guaranteed.

5. **AUTO-mode link switching clears state, but the handling of an in-progress T-Notify is not specified.** Chapter 11 states that subscriptions and token state from the previous mode are cleared when switching, but it does not specify what happens if a T-Notify is being transmitted at the moment of switching. It is recommended to add the following clarification: before switching, the gateway first cancels subscriptions (the orchestration sequence is already defined in 8.3). On the device side, incomplete fragments are discarded and are not retransmitted.
