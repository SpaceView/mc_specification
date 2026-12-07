# Token-Stack Internal Architecture Design

**Version:** v0.1_draft001  
**Date:** 2026-12-03  
**Designed by:** Tan Mengxi

---

## 1. Design Objectives

Token-Stack is an independent, general-purpose token management component designed to manage token ownership, token transfer, and operational states among multiple nodes.

Token-Stack does not depend on any specific communication protocol or network topology. By implementing an adaptation layer, it can operate over different communication systems, including RS485, CAN, BLE, and MC-MESH.

**Design Principles:**

1. Token-Stack defines how tokens are created, transferred, taken over, and managed.
2. The user implements the adaptation layer to determine how tokens are transmitted through the underlying communication system.
3. Token management logic is decoupled from the underlying communication method.
4. Existing communication protocols and data formats should be reused wherever possible, avoiding unnecessary compatibility extensions.
5. The Master is the sole manager of the entire token system.

## 2. System Roles and Basic Rules

### 2.1 Master

Only one Master is allowed in a Token-Stack system.

The Master is a configured role with the following privileges:

- Create tokens.
- Start a new round of token circulation.
- Take over tokens in abnormal situations.
- Modify the token generation sequence, TOKEN_SEQ.
- Manage TokenParams such as SUSPEND.
- Configure token operation parameters for individual nodes.
- Maintain the complete list of token nodes.

The Master may hold the token indefinitely. Whether to start the next round, when to start it, the duration and number of node delays, and whether to modify the node list are all determined by the Master.

### 2.2 Ordinary Nodes

An ordinary node obtains execution permission by acquiring the token.

An ordinary node may:

- Hold the token and execute its own tasks.
- Send ordinary management messages while holding the token.
- Report BUSY to the Master.
- Report ERROR to the Master.
- Release the token to its configured next target node.

An ordinary node must not:

- Create tokens.
- Modify TOKEN_SEQ.
- Set or clear SUSPEND.
- Attempt to seize the token after a token-related exception.

### 2.3 Token Ownership Rules

Holding the token means that the node currently has token execution permission. Token ownership and token validity are no longer treated as two separate concepts.

While holding the token, a node may send ordinary management messages, but it must not initiate another token release operation.

Ordinary management messages do not change token ownership. For example, BACnet operations such as `probe_master`, `probe_ack`, `ping_slave`, and `pong_ack` are not part of token circulation.

## 3. Addresses and Node List

### 3.1 Address Definitions

Ordinary node addresses are consistent with Modbus addresses.

| Address | Definition |
|---|---|
| `0x00` | Master logical address |
| `0x01–0xF7` | Ordinary node addresses |
| `0xF8–0xFE` | Reserved |
| `0xFF` | Broadcast configuration target |

### 3.2 Master Node List

The Master maintains a complete ordered node list:

```c
uint8_t  token_station_list[256];
uint16_t token_station_count;
```

Example:

```c
token_station_list = {1, 8, 10, 4};
token_station_count = 4;
```

The node list is an ordered, non-circular list.

The token is transferred in the following order:

```text
Master → 1 → 8 → 10 → 4 → Master
```

After the last node releases the token, it returns to the Master. It does not automatically return to the first node.

The Master calculates the preceding and following nodes based on the node list. No additional previous-node address needs to be stored.

### 3.3 Next Target of an Ordinary Node

An ordinary node only needs to know its next target node. It does not need to maintain the complete token node list.

The node stores locally:

```c
uint8_t token_next_station_id;
```

If a node does not know its next target, it sends `CMD_TOKEN_STATUS` with the following settings:

- `TokenParam = CMD_TOKEN_STATUS`
- `StationParamFlag = 1`
- `TokenStatus.ERROR` set to a non-zero error code
- `StationIdFlag = 1`, carrying its own `station_id`

It must not send `CMD_TOKEN_RELEASE`.

After receiving this message, the Master takes over, updates `TOKEN_SEQ`, and retrieves the token through `CMD_TOKEN_RECOVER`.

## 4. Token Frame Structure

### 4.1 Frame Format

General frame structure:

| Field | Length |
|---|---:|
| TOKEN_MAGIC | 3 bytes |
| SEQ | 1 byte |
| TOKEN_WORD | 4 bytes |
| station_id | 1 byte (optional) |
| TOKEN_CTRL | 4 bytes (optional) |
| PARAMETER DATA | Variable (optional) |

RS485-specific frame structure:

| Field | Length | Description |
|---|---:|---|
| TOKEN_MAGIC | 1 byte | Fixed at `0xF8` |
| SEQ | 1 byte | |
| TOKEN_WORD | 4 bytes | |
| station_id | 1 byte | Optional |
| TOKEN_CTRL | 4 bytes | Optional |
| PARAMETER DATA | Variable | Optional |
| CRC16 | 2 bytes | |

**Notes:**

- CRC16 exists only at the end of the RS485 adaptation-layer frame. It is not part of Token-Stack field parsing.
- CRC16 covers all bytes from the first byte of TOKEN_MAGIC through the last byte of PARAMETER DATA, excluding CRC16 itself.
- CRC16 uses the Modbus RTU CRC16 algorithm, with the low byte transmitted first and the high byte second.
- If validation fails, the receiving end discards the entire frame. The frame is not passed to Token-Stack for parsing and must not cause any token state change.
- Whether TCP or other adaptation layers use CRC is determined by the adaptation layer and is not part of the Token-Stack general frame structure.

### 4.2 TOKEN_MAGIC

TOKEN_MAGIC identifies a Token-Stack data frame. Its specific format depends on the underlying communication method.

**TCP:**

TOKEN_MAGIC consists of three user-defined bytes.

Token-Stack does not specify the actual TOKEN_MAGIC value. The user configures it according to the communication environment.

It is configured through:

```c
token_set_magic(uint32_t)
```

Only the lower 24 bits of the parameter are used.

**RS485 (Modbus RTU):**

RS485 uses a fixed, single-byte TOKEN_MAGIC: `0xF8`. It does not use the user-configured three-byte TOKEN_MAGIC.

The value `0xF8` originates from the Modbus address definition:

- `0x00`: Broadcast address.
- `0x01–0xF7`: Valid slave addresses.
- `0xF8–0xFF`: Reserved addresses, not used for normal slave addressing.

Token-Stack selects `0xF8` as the RS485-specific frame identifier, using the reserved Modbus address range to distinguish token frames from ordinary Modbus frames.

Under RS485, token frames do not use the Modbus Slave Address field and do not introduce the Modbus master-slave addressing structure. Frame boundaries are still identified according to Modbus RTU character timing rules, and frames are validated using the trailing CRC16.

The RS485 adaptation layer must always use `0xF8`, regardless of the configuration made through `token_set_magic()`.

**TOKEN_MAGIC media adaptation principles:**

- TCP: 3 bytes, user-configured.
- RS485: 1 byte, fixed at `0xF8`.

The specific encoding of TOKEN_MAGIC is handled by the underlying adaptation layer. The semantics of TOKEN_SEQ, TOKEN_WORD, and all subsequent token fields remain consistent.

**RS485 frame independence:**

Under RS485, a Token frame is an independent frame and is not processed as a Modbus business frame.

`0xF8` is an exclusive identifier for Token frames. It distinguishes them from normal Modbus slave addresses (`0x01–0xF7`), the broadcast address (`0x00`), and the reserved address range (`0xF8–0xFF`).

A Token frame does not use the Modbus Slave Address field and does not enter the Modbus function-code parsing process. It only reuses Modbus RTU character timing rules to identify frame boundaries and uses a trailing CRC16 for frame validation.

`0x00` has different meanings in Token-Stack and Modbus:

- In Token-Stack, `STATION_ID = 0x00` in a Token frame means that the token is being returned to the Master.
- In Modbus, `0x00` is the broadcast address.

The Modbus broadcast semantics of `0x00` do not apply to Token frames.

In Token-Stack, `0xFF` is used only as a broadcast configuration target (`TARGET_STATION_ID = 0xFF`). It must not be used as the protocol `STATION_ID` for token circulation or as a Modbus slave address in a Token frame.

CRC16 is appended by the RS485 adaptation layer during transmission and validated during reception. The Token-Stack core does not parse the CRC16 field. However, the adaptation layer must complete CRC validation before passing a frame to `port->receive()`. Frames that fail validation must not be reported to Token-Stack.

### 4.3 TOKEN_SEQ

TOKEN_SEQ is an 8-bit token generation sequence number.

Rules:

- Only the Master can modify TOKEN_SEQ.
- TOKEN_SEQ remains unchanged during token transfers within the same generation.
- The Master updates TOKEN_SEQ when creating a new token round or rebuilding the token.
- Ordinary nodes can only forward TOKEN_MAGIC and TOKEN_SEQ unchanged.
- A node accepts only frames with the current TOKEN_SEQ. Frames with any other TOKEN_SEQ are discarded directly.

TOKEN_SEQ identifies the token generation. It is not a sequence number for individual token transfers.

TOKEN_SEQ is 8-bit and is allowed to wrap around naturally. No API is required to manage wraparound, and no separate generation field is introduced.

Token-Stack does not provide a TOKEN_SEQ retransmission or synchronization mechanism. A node that restarts, joins the system, or loses its schedule table can only synchronize naturally when the Master starts the next round.

## 5. TOKEN_WORD

### 5.1 Data Structure

TOKEN_WORD is 32-bit:

```c
uint32_t token_word;
```

Bit definitions:

| Bit Range | Field | Bits | Description |
|---|---|---:|---|
| 31–28 | TokenType | 4 | Token type |
| 27 | ControlFlag | 1 | Whether this frame carries TOKEN_CTRL information (`0` = NO, `1` = YES) |
| 26 | StationIdFlag | 1 | Whether a StationId follows this TOKEN_WORD (`0` = NO, `1` = YES) |
| 25 | StationParamFlag | 1 | Whether the current control parameter is set by a Station (`0` = Master, `1` = Station) |
| 24–16 | TokenParam | 9 | Control parameter |
| 15–8 | ERROR | 8 | Error code |
| 7–3 | RESERVED | 5 | Reserved |
| 2 | SUSPEND | 1 | Suspend the token mechanism |
| 1 | BUSY | 1 | Current node is busy |
| 0 | PRESENT | 1 | Current node holds the token |

The lower 16 bits represent Token Status.

### 5.1.1 Token Frame Parsing Priority

Token frames must be parsed in the following order. Once the frame type is determined at a higher level, subsequent fields are interpreted according to that type rather than being unconditionally parsed as ordinary token status.

1. **TokenType:** Determines the general frame category. Types such as REPORT, EXECUTE, and USER_DEFINED enter their respective parsing paths. Unknown types are reported as specified in Section 10.1.
2. **TokenParam:** Within the context of the identified TokenType, determines the specific command. Commands such as CMD_TOKEN_RELEASE, CMD_TOKEN_RECOVER, CMD_TOKEN_STATUS, and CMD_TOKEN_SCHEDULE are parsed according to their respective rules.
3. **TokenStatus (lower 16 bits):** Interpreted only when the current TokenType / TokenParam combination defines these bits as token status. Dedicated formats such as CMD_TOKEN_SCHEDULE do not interpret this field as TokenStatus.
4. **STATION_ID / TOKEN_CTRL / SET Payload:** Parsed according to StationIdFlag, ControlFlag, and the specific rules associated with TokenParam.

Therefore, TokenStatus is not a globally applicable field that must always be interpreted. A node must not determine PRESENT, BUSY, SUSPEND, or ERROR solely from the lower 16 bits before identifying TokenType and TokenParam.

### 5.2 TokenType

TokenType occupies 4 bits.

| Value | Definition |
|---|---|
| `0x0` | NONE |
| `0x1` | REPORT |
| `0x2` | EXECUTE |
| `0x3–0x7` | RESERVED |
| `0x8–0xF` | USER_DEFINED |

Where:

- `0x0–0x7` are system-defined or reserved.
- `0x8–0xF` are user-defined types.

### 5.3 TokenParam

TokenParam occupies 9 bits.

| Value | Name | Definition |
|---|---|---|
| 0 | NONE | No control parameter |
| 1 | CMD_TOKEN_RELEASE | Release the token, or allow the Master to normally start a new round / resume the current round |
| 2 | CMD_TOKEN_RECOVER | Master takes over the token abnormally |
| 3 | CMD_TOKEN_STATUS | Determined by TokenStatus |
| 4 | CMD_TOKEN_SCHEDULE | Master publishes the token node schedule, broadcasting TOKEN_STATION_LIST to all nodes |
| 5–511 | RESERVED | Reserved |

**Notes:**

Only the Master may set CMD_TOKEN_RECOVER. If `StationParamFlag = 1` for this command, the command is invalid and results in `ERR_RECOVER_FLAG_CONFLICT`.

### 5.3.1 CMD_TOKEN_SCHEDULE

Only the Master may set CMD_TOKEN_SCHEDULE. Ordinary nodes must not publish or modify the schedule.

Two concepts must be distinguished here: CMD_TOKEN_SCHEDULE is a command, while T-Schedule is the schedule publication mechanism executed by that command.

For the specific encoding of the schedule data, refer to Section 8.6.

CMD_TOKEN_SCHEDULE uses a dedicated data format. It does not follow the ordinary TOKEN_CTRL parameter parsing process.

When `TokenParam = CMD_TOKEN_SCHEDULE`, the command format is:

| Field | Length |
|---|---:|
| MAGIC | 1 byte (fixed at `0xF8` for RS485) or 3 bytes (TCP) |
| TOKEN_SEQ | 1 byte |
| TOKEN_WORD | 4 bytes |
| TOKEN_LIST_COUNT | 1 byte |
| TOKEN_LIST | TOKEN_LIST_COUNT × 1 byte |

The following rules apply:

- `StationParamFlag = 0`
- `StationIdFlag = 0`
- `ControlFlag = 0`
- The lower 16 bits of TOKEN_WORD are fixed at `0x0001`.
- No STATION_ID or TOKEN_CTRL follows TOKEN_WORD.
- The schedule data follows TOKEN_WORD directly.
- `TOKEN_LIST_COUNT` indicates the number of nodes in the schedule.
- `TOKEN_LIST` contains the node STATION_ID list in token transfer order.

The lower 16 bits of TOKEN_WORD are fixed at `0x0001`. This value must not be interpreted as TokenStatus. Refer to the parsing priority in Section 5.1.1 to avoid incorrectly treating it as a token-holding frame with PRESENT = 1.

### 5.4 StationParamFlag

StationParamFlag occupies 1 bit and indicates who sets the current TokenParam, or where it originates.

- `0` = Master
- `1` = Station

### 5.5 StationIdFlag

StationIdFlag occupies 1 bit.

It indicates whether a StationId follows TOKEN_WORD:

- `0` = NO
- `1` = YES

### 5.6 ControlFlag

ControlFlag occupies 1 bit.

It indicates whether TOKEN_CTRL follows TOKEN_WORD:

- `0` = NO
- `1` = YES

### 5.7 Token Status

The lower 16 bits are defined as follows:

| Bit | Name | Description |
|---:|---|---|
| 0 | PRESENT | Current node holds the token |
| 1 | BUSY | Current node is executing a task |
| 2 | SUSPEND | Suspend token circulation |
| 3–7 | RESERVED | Reserved |
| 8–15 | ERROR | Error code |

ERROR occupies 8 bits:

- `0`: No error.
- Non-zero: Error code.

TIMEOUT is represented as an ERROR type and does not occupy a separate status bit.

When an ordinary node releases the token normally, TokenStatus is:

```c
0x0001
```

That is, PRESENT = 1, and all other status bits are 0.

## 6. STATION_ID and TOKEN_CTRL

### 6.1 STATION_ID (Optional)

STATION_ID occupies 1 byte and is present only when `StationIdFlag = 1`.

Its meaning must be defined separately because it varies according to the command.

**CMD_TOKEN_RELEASE:**

This field indicates the destination StationId to which the token is being transferred.

`TOKEN_WORD.StationIdFlag` must be set to 1. Otherwise, an ERROR occurs and the Master takes back management control.

**CMD_TOKEN_RECOVER:**

This field indicates the StationId from which the token originated, identifying the node that encountered a problem and whose token has already been taken over by the Master.

`TOKEN_WORD.StationIdFlag` may be 0. In this case, the problematic node is unknown, but the Master still takes back management control.

**CMD_TOKEN_STATUS:**

Case 1: `TokenStatus.BUSY = 1` and `TOKEN_WORD.StationIdFlag = 1`.

In this case, STATION_ID contains the reporting node's own StationID, indicating that the current token holder does not have enough time and is requesting an extension. The Master does not need to respond to this command.

If the extension is denied or expires (for example, because the requested delay is too long or exceeds the predefined limit), the Master forcibly takes over by sending CMD_TOKEN_RECOVER.

On a bus-based communication system, all nodes must stop attempting to transmit messages on the bus after the Master takes over. Under TCP, nodes are allowed to report exceptions.

**CMD_TOKEN_STATUS + ERROR:**

The command is configured as follows:

- `TokenParam = CMD_TOKEN_STATUS`
- `StationParamFlag = 1`
- `TokenStatus.ERROR` is non-zero
- `StationIdFlag = 1`, carrying the reporting node's own `station_id`

The Master identifies the reporting node from this field and performs the takeover.

### 6.2 TOKEN_CTRL (Optional)

This parameter exists only when `TOKEN_WORD.ControlFlag = 1`.

#### 6.2.1 Data Structure

TOKEN_CTRL is 32-bit:

```c
uint32_t token_ctrl_word;
```

Bit definitions:

| Bit | Name | Description | Following Length |
|---:|---|---|---:|
| 0 | SRC_STATION_ID_BITFLAG | Indicates that an SRC parameter follows; semantics depend on the command | 1 byte |
| 1 | TARGET_STATION_ID_BITFLAG | Indicates that a TARGET parameter follows; semantics depend on the command | 1 byte |
| 2 | HOLD_PERIOD_BITFLAG | Indicates that the minimum holding time follows | 4 bytes |
| 3–30 | RESERVED | Reserved | — |
| 31 | SET | Indicates that a variable-length configuration Payload follows | Variable |

**Note:** The final semantics of SRC_STATION_ID and TARGET_STATION_ID depend on the specific command. For system commands (COMMAND 0–127), Token-Stack interprets them. For user commands (COMMAND 128–255), the user interprets them.

#### 6.2.2 Parameter Parsing Order

Parameters are arranged in ascending bit order.

Multi-byte parameters use Little-Endian encoding.

Parsing rules:

1. Parse fixed-length parameters according to the flags set in Bits 0–30.
2. When `SET = 1`, Bits 0–30 remain valid. The data following the fixed-length parameters is the variable-length Payload.
3. Parse all fixed-length parameters first, followed by the SET Payload.

SET does not replace the preceding parameter flags.

For example:

```c
0x80000006
```

Indicates:

- A 1-byte target Station ID is present.
- A 4-byte HOLD_PERIOD is present.
- A SET Payload follows.

If an unknown Control Word flag is set, report ERROR and return the token to the Master.

## 7. SET Payload (Optional)

### 7.1 Data Structure

```text
TOTAL_COUNT  1 Byte
COMMAND      1 Byte
COMMAND_PAYLOAD Variable
```

### 7.2 Field Definitions

**TOTAL_COUNT**

Indicates the total length of the entire SET Payload in bytes, including TOTAL_COUNT itself and COMMAND.

Value range:

- Minimum: 2.
- Maximum: 255.

The COMMAND_PAYLOAD length is:

```c
COMMAND_PAYLOAD_LEN = TOTAL_COUNT - 2;
```

COMMAND_PAYLOAD may be empty.

**COMMAND**

Command number allocation:

| Range | Definition |
|---|---|
| 0–127 | System predefined commands |
| 128–255 | User-defined commands |

System configuration command naming convention:

```text
ts_cfg_<name>
```

Here, `ts` stands for Token-Stack.

### 7.3 Defined System Configuration Commands

| Command Name | Definition |
|---|---|
| ts_cfg_timeout | TOKEN_TIMEOUT duration |
| ts_cfg_timeout_times | Allowed number of additional delays |
| ts_cfg_hold | Minimum holding time |

Specific command IDs will be assigned when the commands are formally allocated.

### 7.4 Configuration Targets

The configuration target is carried by TARGET_STATION_ID_BITFLAG in TOKEN_CTRL.

- `0xFF`: Broadcast configuration.
- A specific station_id: Configure the specified node.

The configuration target is not repeated in each COMMAND_PAYLOAD.

Configuration may first broadcast common parameters and then individually override parameters for specific nodes.

## 8. Token Creation and Circulation

### 8.1 Token Creation

Token creation is an operation exclusive to the Master.

The Master starts a new round of token circulation through TOKEN_RELEASE and specifies the first node to receive the token.

CMD_TOKEN_RELEASE:

```text
TokenParam = CMD_TOKEN_RELEASE
StationParamFlag = 0
```

The following fields must also be set:

**1. TOKEN_WORD.StationIdFlag = 1**

The STATION_ID field follows TOKEN_WORD and indicates the `station_id` of the next target.

The receiving node validates the target address and determines whether it should acquire the token.

**2. TOKEN_SEQ**

The Master updates TOKEN_SEQ to identify the new token round.

When the Master sends CMD_TOKEN_RELEASE to start a new round or resume the current round, TokenStatus is set to `0x0001` (PRESENT = 1, all other bits cleared).

When the Master sends CMD_TOKEN_RECOVER, TokenStatus is also set to `0x0001`. `StationParamFlag = 0`, and StationIdFlag follows the rules in Section 6.

### 8.2 Release by an Ordinary Node

When an ordinary node releases the token normally:

```text
TokenStatus = 0x0001
TokenParam  = CMD_TOKEN_RELEASE
StationParamFlag = 1
```

The following field must also be set:

```text
TOKEN_WORD.StationIdFlag = 1
```

The STATION_ID field follows TOKEN_WORD and indicates the `station_id` of the next target.

The receiving node validates the target address and determines whether it should acquire the token.

### 8.3 Returning the Token to the Master

The token can be returned to the Master under the following circumstances:

1. The current node is the last node in the list. It releases the token normally with `station_id = 0x00` as the target address.
2. The current node does not know its next target. It follows Section 3.3 and sends CMD_TOKEN_STATUS + ERROR (`StationParamFlag = 1`, `StationIdFlag = 1`, carrying its own `station_id`). It must not send CMD_TOKEN_RELEASE. The Master takes over.

### 8.4 Token Circulation and Ordinary Messages

Ordinary messages unrelated to the token use a different TOKEN_MAGIC and are ignored directly. They are not included in token management.

Ordinary management messages do not change token ownership.

Token release is an independent operation. A node may send ordinary management messages while holding the token, but it must not initiate another release operation.

Receiving a duplicate token release is an exception. The Master takes over directly. Under non-broadcast communication methods such as TCP, the node must report the exception using ERR.

Duplicate release detection is performed only by the Master, based on the state of the current holder under the current TOKEN_SEQ. If another CMD_TOKEN_RELEASE targeting the same destination is received within the same TOKEN_SEQ after the current holder has already released the token, it is treated as a duplicate release, and the Master takes over directly.

This detection mechanism does not guarantee identification of link-layer retransmissions. If the adaptation layer supports retransmission, it must provide a deduplication contract, or the Master must use the above rule as a fallback.

SUSPEND recovery and duplicate release detection are both determined centrally by the Master. Based on the current TOKEN_SEQ, holder, and SUSPEND state, the Master distinguishes between resuming the current round and detecting a duplicate release. Ordinary nodes do not participate in this determination.

### 8.5 Communication Methods

Token communication uses broadcast by default, but is not restricted to broadcast. Point-to-point communication is also allowed.

The specific communication method is determined by the underlying adaptation layer.

Token-Stack command semantics do not depend on any specific communication topology.

### 8.6 T-Schedule: Token Node Schedule

T-Schedule is a public scheduling mechanism of Token-Stack, centrally managed and published by the Master.

The Master maintains the complete ordered node list:

```text
TOKEN_STATION_LIST
```

T-Schedule broadcasts this list to all nodes so that every node has a consistent token circulation order.

Schedule contents:

- `TOKEN_STATION_COUNT`: Number of nodes participating in the current token round.
- `TOKEN_STATION_LIST`: Node address list arranged in token transfer order.

Example:

```c
token_station_list = {1, 8, 10, 4};
token_station_count = 4;
```

The corresponding token circulation order is:

```text
Master → 1 → 8 → 10 → 4 → Master
```

**Schedule publication rules:**

1. T-Schedule is published by the Master. Ordinary nodes must not modify or publish the schedule.
2. The Master broadcasts the complete TOKEN_STATION_LIST to all nodes.
3. After receiving it, each ordinary node determines its position and next target in the list based on its own `station_id`.
4. Nodes not included in the list do not participate in the current token round.
5. The Master may adjust the node list as required. An updated list is broadcast through a new T-Schedule.
6. The node list is an ordered, non-circular list. The last node returns the token to the Master.

**STATION_SEQ definition:**

STATION_SEQ indicates the position of a node in TOKEN_STATION_LIST.

This field is not currently involved in Token-Stack token circulation and does not need to be carried in token frames in the current version. It is defined only as a reserved concept for the overall architecture.

STATION_SEQ and TOKEN_SEQ are completely independent:

- TOKEN_SEQ: Identifies the token generation.
- STATION_SEQ: Identifies the node's position in the schedule list.

**Relationship with token creation:**

After publishing T-Schedule, the Master specifies the first node to receive the token through CMD_TOKEN_RELEASE and starts token circulation.

T-Schedule publishes the node order, while CMD_TOKEN_RELEASE actually starts token circulation. The two have different responsibilities.

### 8.7 Receive Processing and Main Loop Interfaces

#### 8.7.1 Objectives

Token-Stack must have a single, well-defined entry point for frame reception, parsing, and state progression. This avoids having the user implement separate main loops in `token_acquire()`, `token_wait()`, or the adaptation layer.

The following interfaces are therefore defined:

- The Master uses `master_token_poll()`, called periodically by the main loop. It handles frame reception, parsing, state progression, and exception detection.
- Ordinary nodes use `station_token_process()`, called by message-driven events and timer interrupts. It handles frame reception, parsing, timer events, and state progression.
- `token_acquire()` does not handle frame reception. It only confirms local token ownership after `master_token_poll()` / `station_token_process()` has parsed a valid token addressed to this node.
- `token_wait()` only waits for events. It does not perform complete frame reception or parsing.

#### 8.7.2 Main Responsibilities of master_token_poll()

`master_token_poll()` is called periodically by the Master's main loop. It must be non-blocking or use bounded blocking. Each call processes a limited number of frames and then returns to avoid starving other business tasks.

Its main responsibilities are:

1. Call `port->receive()` to retrieve Token-Stack frames. Return immediately if no data is available.
2. Perform frame identification, length validation, confirmation of RS485 CRC16 validation results, and TOKEN_MAGIC filtering.
3. Filter frames by TOKEN_SEQ. Discard frames from any non-current generation.
4. Parse TOKEN_WORD, optional STATION_ID, optional TOKEN_CTRL, and SET Payload.
5. Process CMD_TOKEN_STATUS reported by ordinary nodes, including BUSY, ERROR, and unknown next-target conditions.
6. Process CMD_TOKEN_RELEASE frames returning the token to the Master, updating the current holder, release state, and conditions for starting the next round.
7. Maintain BUSY timers, TOKEN_TIMEOUT, Tmax, duplicate release detection, and SUSPEND state.
8. Execute the takeover path when an exception occurs: update TOKEN_SEQ and prepare CMD_TOKEN_RECOVER.
9. Process the publication result of CMD_TOKEN_SCHEDULE and status confirmation after configuration broadcasts.
10. Set the corresponding events for `token_wait()` or application-level queries.

`master_token_poll()` does not execute business tasks and does not replace the active operations `token_start()`, `token_recover()`, or `ts_cfg_*`.

#### 8.7.3 Main Responsibilities of station_token_process()

Ordinary nodes call `station_token_process()` using a message-driven and timer-interrupt-driven model.

- **Message-driven:** Called by the adaptation layer when a Token-Stack frame arrives or a complete-frame event is detected.
- **Timer-interrupt-driven:** Called when timer events occur, such as HOLD_PERIOD expiration, BUSY deadlines, TOKEN_TIMEOUT timing, or SUSPEND waiting.

If `port->send()` cannot be called from an interrupt context, the interrupt handler must only set an event flag. The main loop then calls `station_token_process()` to complete transmission and state progression.

Main responsibilities of `station_token_process()`:

1. Call `port->receive()` to retrieve pending frames. If no frame is available, process timer events only.
2. Perform frame identification, length validation, CRC confirmation, and TOKEN_MAGIC filtering.
3. Filter frames against the current TOKEN_SEQ. Discard mismatched frames directly.
4. Parse TOKEN_WORD, STATION_ID, TOKEN_CTRL, and SET Payload.
5. When receiving CMD_TOKEN_RELEASE with `StationIdFlag = 1`, STATION_ID equal to the local node, matching TOKEN_SEQ, and no SUSPEND state, set the "token available for acquisition" event for `token_acquire()` to confirm.
6. Process SUSPEND setting and recovery: pause token operations when set; when resumed, continue with the original holder without acquiring the token again.
7. Process HOLD_PERIOD expiration to prevent release before the minimum holding time has elapsed.
8. Process BUSY timers and timeout events, preparing CMD_TOKEN_STATUS + BUSY or CMD_TOKEN_STATUS + ERROR when necessary.
9. Handle an unknown next target node through the `TOKEN_ERR_NO_NEXT_STATION` path defined in Section 3.3. Do not send CMD_TOKEN_RELEASE.
10. Maintain local TOKEN_CTRL parameters, configuration parameters, and internal diagnostic codes.

#### 8.7.4 Relationship with token_acquire() / token_wait() / token_release()

- `master_token_poll()` / `station_token_process()` are responsible for receiving and parsing a valid CMD_TOKEN_RELEASE addressed to the local node, and setting the local "token available for acquisition" event.
- `token_acquire()` only checks this event, TOKEN_SEQ, SUSPEND state, and target address. If all conditions are satisfied, it confirms local token ownership and returns TOKEN_OK. It does not call `receive()` or parse frames.
- `token_wait()` waits for events generated by `master_token_poll()` / `station_token_process()`. Returning TOKEN_OK means the token has been acquired; TOKEN_PENDING means a state change occurred but the token was not acquired; TOKEN_SUSPENDED means token circulation is paused.
- `token_release()` is actively called by the holder after completing its business tasks. It assembles and sends the frame. Return-frame processing, duplicate release detection, and exception takeover are still handled by `master_token_poll()` / `station_token_process()`.

#### 8.7.5 Invocation Constraints

1. Only the Master may call `master_token_poll()`. If an ordinary node calls it, return TOKEN_ERR_NOT_MASTER.
2. Only ordinary nodes may call `station_token_process()`. If the Master calls it, return TOKEN_ERR_STATE.
3. Both functions must be non-reentrant. Shared state must be protected by `Token_Port.lock/unlock` during execution.
4. Each call must limit the number of frames processed or execution time to ensure that the business main loop is not blocked.
5. The adaptation layer must not call Token-Stack core APIs in reverse from within `send()` / `receive()`, to avoid recursion and deadlocks.
6. Duplicate release detection, SUSPEND recovery, and exception takeover state decisions are handled centrally by `master_token_poll()`. Ordinary nodes must not independently infer takeover conditions.

## 9. BUSY and TIMEOUT

### 9.1 BUSY

BUSY indicates that the current node is executing a task and that the current TOKEN_TIMEOUT period is insufficient. The Master must recalculate the token waiting time.

BUSY does not change token ownership.

When a node reports BUSY:

- Set the BUSY status bit.
- Set `TOKEN_WORD.StationIdFlag = 1`.
- Set the STATION_ID field to the node's own StationId.
- Carry the reporting node's own `station_id` in the parameter area.

### 9.2 TOKEN_TIMEOUT

TOKEN_TIMEOUT is the time threshold used by the Master to determine whether the token has been waiting abnormally long.

The Master can configure different numbers of additional delay attempts for different station_id values.

The Master maintains a delay list.

### 9.3 Timeout Configuration

`ts_cfg_timeout`: TOKEN_TIMEOUT duration, in milliseconds.

`ts_cfg_timeout_times`: Number of additional delay attempts allowed, configured by the Master. Different values may be configured for individual station_id values.

See Section 11.2 for details.

### 9.4 Time Calculation

Maximum waiting time:

```c
Tmax = TOKEN_TIMEOUT * (1 + TIMEOUT_TIMES)
```

For example, when TOKEN_TIMEOUT = 100 ms:

| TIMEOUT_TIMES | Maximum Waiting Time |
|---:|---:|
| 0 | 100 ms |
| 1 | 200 ms |
| 2 | 300 ms |

The Master recalculates the time based on the received BUSY status and configuration.

For example, if a node is configured with `TIMEOUT_TIMES = 1`, it is allowed at most one additional delay.

If the node cannot finish within the first TOKEN_TIMEOUT period, it must send a BUSY request. The Master checks its configuration list and, if the node has `TIMEOUT_TIMES = 1`, approves the extension without sending any response.

If the node still cannot release the token after the second TOKEN_TIMEOUT period, the Master determines that an exception has occurred and directly takes over the token through CMD_TOKEN_RECOVER.

At this point, regardless of whether the node has reported BUSY, the situation is treated as an exception. The Master reports the exception, and the business layer takes over. After the business layer completes troubleshooting and recovery, the Master starts the next round.

**Note:** Exception investigation and recovery are outside the scope of Token-Stack.

**BUSY timing rules:**

The n-th TOKEN_TIMEOUT period starts when the (n-1)-th TOKEN_TIMEOUT period ends. Each valid BUSY message extends the Master deadline by one TOKEN_TIMEOUT period. The accumulated number of valid BUSY messages must not exceed TIMEOUT_TIMES.

Repeated BUSY messages received before the deadline are valid. A BUSY message received after the deadline is considered a timeout, and the Master takes over directly.

A BUSY message arriving exactly at the timeout boundary is treated as having arrived after timeout.

### 9.5 HOLD_PERIOD

HOLD_PERIOD is the minimum time a node must hold the token after acquiring it, in milliseconds.

It can be configured through `ts_cfg_hold` or HOLD_PERIOD_BITFLAG.

If HOLD_PERIOD is not configured, no minimum holding-time restriction is imposed. The node may release the token immediately after completing its own business tasks or reporting data to the Master.

The Master is not subject to the minimum holding-time restriction imposed on ordinary nodes.

TOKEN_TIMEOUT must be greater than the current node's HOLD_PERIOD to avoid incorrectly treating normal token holding as a timeout.

### 9.6 SUSPEND

SUSPEND indicates that the token mechanism is paused.

Only the Master may set or clear it.

After SUSPEND is set:

- All nodes pause token circulation.
- Nodes temporarily stop performing token-related actions.
- The existing token ownership relationship is retained.

After the Master clears SUSPEND, the original process resumes.

SUSPEND is a pause, not a token takeover. It does not change the current token ownership relationship. Even if the waiting time exceeds TOKEN_TIMEOUT, the Master does not take over the token.

After the Master completes its transaction, it resumes the original process through CMD_TOKEN_RELEASE. The original token holder continues its previous task and then proceeds with token circulation.

SUSPEND forcibly interrupts the original circulation process. On a wired bus, to avoid communication conflicts, the command must be sent within the minimum time following the most recent token circulation command. It has the highest priority and must not be preempted, thereby avoiding bus conflicts caused by further token circulation. Normally, this command must be sent within the minimum HOLD_PERIOD.

**Setting SUSPEND:**

The Master sends CMD_TOKEN_STATUS with:

- `TokenParam = CMD_TOKEN_STATUS`
- `StationParamFlag = 0`
- `TokenStatus.SUSPEND = 1`
- `StationIdFlag = 0`

**Clearing SUSPEND and resuming the original process:**

The Master sends CMD_TOKEN_RELEASE with:

- `TokenParam = CMD_TOKEN_RELEASE`
- `StationParamFlag = 0`
- `TokenStatus = 0x0001`
- `StationIdFlag = 1`
- STATION_ID set to the original token holder.

TOKEN_SEQ is not updated, indicating that the current round is being resumed rather than a new round being started.

The original holder treats the received frame as a continuation of its existing token ownership and does not acquire the token again.

When CMD_TOKEN_RELEASE is sent by the Master:

- If TOKEN_SEQ has been updated, it indicates that a new round is being started.
- If TOKEN_SEQ has not been updated and the system is currently in SUSPEND state, it indicates that the current round is being resumed.

In both cases, STATION_ID contains the next target node. When resuming the current round, it contains the original token holder.

## 10. ERROR Status and Internal Diagnostic Codes

Token-Stack defines two independent types of error information. They describe, respectively, exceptions in the token management mechanism itself and exceptions occurring during internal Token-Stack business execution.

### 10.1 TOKEN_WORD.ERROR: Token Mechanism Errors

ERROR in TOKEN_WORD occupies 8 bits and is part of the Token-Stack protocol status.

Any node may report ERROR. ERROR is reported through CMD_TOKEN_STATUS, with `StationParamFlag = 1` and `StationIdFlag = 1`, carrying the reporting node's own `station_id`. See Section 6.1 for the frame format.

This error indicates that the Token-Stack mechanism itself has encountered an exception that prevents token circulation from continuing according to the original process.

Its main characteristics are:

- It belongs to the Token-Stack core mechanism.
- It is externally represented through TOKEN_WORD.
- It uses a unified 8-bit error status code.
- It participates in token state determination and exception takeover.
- After receiving ERROR, the Master takes over the token, updates SEQ, and starts a new token generation through TOKEN_RECOVER.

Examples include:

- A protocol state error during token circulation.
- An operation received that does not conform to the current token state.
- A duplicate token release.
- An unrecognized control flag in TOKEN_CTRL.

These are exceptions in the token management mechanism, not failures in specific business operations.

### 10.2 token_error_code: Internal Business Diagnostic Code

`token_error_code` is an internal diagnostic field in the TokenStack structure, with type `uint16_t`.

It is not part of TOKEN_WORD, does not participate in token status-bit definitions, and is not used as a token circulation control condition.

This field records problems arising during internal Token-Stack business execution, especially exceptions occurring during interactions between Token-Stack and external systems.

Its main characteristics are:

- It belongs to internal Token-Stack diagnostic information.
- It does not occupy any TOKEN_WORD status bits.
- It is not restricted by the 8-bit ERROR encoding range in TOKEN_WORD.
- It records specific business execution or external interaction problems.
- It can be read through an external interface for diagnosis, analysis, and handling.

Examples include:

- Failure of an external business interface call.
- Failure to submit external data.
- An abnormal result returned by an external system.
- Errors occurring during business data processing.

These problems require internal diagnostic codes to record their specific causes, but they do not necessarily mean that the Token-Stack token management mechanism itself has failed.

### 10.3 Differences Between the Two Error Types

| Comparison | TOKEN_WORD.ERROR | token_error_code |
|---|---|---|
| Scope | Token-Stack core mechanism | Internal Token-Stack business |
| Data type | 8 bit | uint16_t |
| Location | TOKEN_WORD | TokenStack structure |
| Protocol status | Yes | No |
| Participates in token state determination | Yes | No |
| Main purpose | Reporting token mechanism exceptions | Recording internal business problems |
| Handling | Master takes over the token | Handled according to the specific business problem |
| Directly triggers TOKEN_RECOVER | Yes | No |

### 10.4 Relationship Between the Two Error Types

The two error systems are independent of each other.

A business execution failure does not necessarily cause a token mechanism error. Likewise, a token mechanism error does not require an associated business diagnostic error.

When an external business interaction fails, Token-Stack can record the specific cause through `token_error_code`, while the token management mechanism continues to operate normally.

Only when an exception further affects the Token-Stack token management mechanism and prevents the original token circulation process from continuing should it be reported through TOKEN_WORD.ERROR.

Therefore:

TOKEN_WORD.ERROR handles exception control within the token mechanism, while token_error_code records internal business problems. They are independent and do not replace one another.

## 11. Transaction Management

### 11.1 Token-Stack Parameters

#### 11.1.1 TokenConfig

```c
/* Token role */
typedef enum
{
    TOKEN_ROLE_STATION = 0,   /* Ordinary node */
    TOKEN_ROLE_MASTER  = 1    /* Master, unique in the entire system */
} TokenRole;

/* Configuration for token_init */
typedef struct
{
    TokenRole role;                  /* Local role: Master / ordinary node */

    uint8_t   station_id;            /* Master: 0x00; ordinary node: 0x01–0xF7 */

    uint32_t  magic;                 /* Three-byte TOKEN_MAGIC; only lower 24 bits are valid */

    uint8_t   initial_seq;           /* Initial token generation TOKEN_SEQ, 8-bit; may be ignored by ordinary nodes */

    uint32_t  token_timeout;         /* Default TOKEN_TIMEOUT, in ms */
    uint32_t  token_hold_period;     /* Default minimum holding time, in ms; 0 means unrestricted */
    uint16_t  timeout_times;         /* Default number of allowed additional delays */

    uint8_t   token_next_station_id; /* Next target of an ordinary node */
    uint8_t   token_next_station_valid; /* 0 means unknown; report ERROR according to Sections 3.3 / 8.3 for Master takeover */

#ifdef THIS_IS_MASTER
    const uint8_t  *token_station_list;   /* Pointer to an external read-only array used to configure TokenStack */
    uint16_t        token_station_count;  /* <= MAX_STATION_NUMBER */
#endif

    const Token_Port *port;          /* Set of callback function pointers; must not be NULL */

} TokenConfig;
```

#### 11.1.2 TokenStack

The following internal structure is recommended:

```c
#define MAX_STATION_NUMBER  256

typedef struct
{
    bool      is_master;                // Identifies the local node role
    uint32_t  token_word;               // Stores current token status and attributes
    uint8_t   station_id;               // Local station_id; 0 for Master
    uint8_t   token_station_id;         // Protocol STATION_ID field parsed from the most recent valid token frame
    uint8_t   token_next_station_id;    // Next target when this node holds the token
    uint32_t  token_ctrl_word;          // Stores token circulation control parameters
    uint8_t   ctrl_src_station_id;      // Parameter carried by TOKEN_CTRL.SRC_STATION_ID_BITFLAG=1; semantics depend on the command
    uint8_t   ctrl_tgt_station_id;      // Parameter carried by TOKEN_CTRL.TARGET_STATION_ID_BITFLAG=1; semantics depend on the command
    uint32_t  token_timeout;            // Timeout threshold for abnormal waiting, in ms
    uint32_t  token_hold_period;        // Minimum holding time, in ms
    uint16_t  token_error_code;         // Stores detailed internal error information

#ifdef THIS_IS_MASTER
    // Stores the complete token order list and the number of valid nodes
    uint8_t   token_station_list[MAX_STATION_NUMBER];
    uint8_t   token_timeout_times_list[MAX_STATION_NUMBER];
    uint32_t  token_timeout_list[MAX_STATION_NUMBER];
    uint32_t  token_hold_list[MAX_STATION_NUMBER];
    uint16_t  token_station_count;      // <= MAX_STATION_NUMBER
#endif

    const Token_Port *port;             // Copied from TokenConfig by token_init; read-only at runtime

} TokenStack;
```

This structure is an internal model draft. Whether every field must be retained in all implementations will ultimately depend on the standard interfaces and state machine design.

#### 11.1.3 TokenResult

```c
/* Unified Token-Stack return code
 * 0    : Success
 * >0   : Non-fatal status; operation accepted or completed with a condition to note
 * <0   : Failure / error
 */
typedef int32_t TokenResult;

/* Success */
#define TOKEN_OK                    0

/* Non-fatal status (>0) */
#define TOKEN_PENDING               1   /* Operation accepted but not completed; e.g. token_wait detects a state change without acquiring the token */
#define TOKEN_BUSY_RETRY            2   /* Temporarily busy; retry is possible */
#define TOKEN_SUSPENDED              3   /* Token circulation is currently suspended */

/* General errors (<0) */
#define TOKEN_ERR_INVALID_PARAM    (-1)  /* Invalid parameter, e.g. station_id out of range or port is NULL */
#define TOKEN_ERR_NOT_INIT         (-2)  /* token_init has not been called or initialization failed */
#define TOKEN_ERR_NOT_MASTER       (-3)  /* A non-Master called a Master-only API */
#define TOKEN_ERR_NO_TOKEN         (-4)  /* The current node does not hold the token */
#define TOKEN_ERR_TIMEOUT          (-5)  /* Wait timeout */
#define TOKEN_ERR_TOKEN_SEQ_MISMATCH     (-6)  /* TOKEN_SEQ mismatch; frame discarded */
#define TOKEN_ERR_DUPLICATE_RELEASE (-7) /* Duplicate release detected */
#define TOKEN_ERR_CTRL_UNKNOWN     (-8)  /* Unknown flag set in TOKEN_CTRL */
#define TOKEN_ERR_PORT             (-9)  /* Token_Port send/receive failure */
#define TOKEN_ERR_STATE            (-10) /* Operation not allowed in the current state */
#define TOKEN_ERR_NO_NEXT_STATION  (-11) /* Next target node is unknown */
#define TOKEN_ERR_RECOVER_FLAG_CONFLICT (-12) /* StationParamFlag=1 for CMD_TOKEN_RECOVER */
#define TOKEN_ERR_INTERNAL         (-13) /* Internal error; see token_error_code */

/* Business diagnostic errors (< -1000), corresponding to token_error_code.
 * These do not participate in token mechanism state determination.
 * Specific business codes are allocated by the implementer below -1000,
 * with ranges assigned by business module, for example:
 *   TOKEN_ERR_BUSINESS_EXT_IF  (-1001)  External interface call failed
 *   TOKEN_ERR_BUSINESS_DATA    (-1002)  Business data processing failed
 */
#define TOKEN_ERR_BUSINESS_BASE    (-1000)
```

#### 11.1.4 Responsibility Boundaries of the Three Types of station_id

Token-Stack contains three types of address information. They belong to different layers and must not be used interchangeably.

| Name | Source | Control Bit | Semantic Ownership |
|---|---|---|---|
| Protocol STATION_ID | After TOKEN_WORD | StationIdFlag | Determined by TokenParam; interpreted by Token-Stack for system commands |
| SRC_STATION_ID parameter | TOKEN_CTRL parameter area | SRC_STATION_ID_BITFLAG | Business flow parameter; interpreted by Token-Stack for system commands and by the user for user commands |
| TARGET_STATION_ID parameter | TOKEN_CTRL parameter area | TARGET_STATION_ID_BITFLAG | Business flow parameter; interpreted by Token-Stack for system commands and by the user for user commands |

`TokenStack.station_id` represents the local node's own address. It is part of the local runtime context, not a field in the frame.

**Protocol STATION_ID is not a general-purpose source address.** Its meaning is entirely determined by TokenParam. For example:

- In CMD_TOKEN_RELEASE, it represents the next target.
- In CMD_TOKEN_RECOVER, it identifies the problematic node.
- In CMD_TOKEN_STATUS + BUSY, it identifies the reporting node itself.

It must not be unconditionally interpreted as the sender address.

**SRC_STATION_ID / TARGET_STATION_ID are business flow parameters, not protocol-layer addresses.** Token-Stack only parses them according to the corresponding flags and provides their values unchanged. It does not interpret the business meaning of user commands.

Semantic ownership is determined by the command number:

- COMMAND 0–127: System commands defined by Token-Stack.
- COMMAND 128–255: User commands defined by the user.

**Business scenarios reserve mechanisms without defining semantics.**

For example, when node A holds the token and performs an operation on node B, the frame combinations, command numbers, Payload formats, and acknowledgment rules for such node-to-node business interactions are all defined by the user.

Token-Stack only provides the carrying mechanisms through ControlFlag, SRC_STATION_ID_BITFLAG, TARGET_STATION_ID_BITFLAG, and the user command range of SET Payload. It does not specify their concrete usage.

The business model cannot be fully predicted at this stage. Defining it prematurely would create a de facto business standard. Therefore, only the mechanisms are reserved, without imposing constraints on their usage.

Business frames must not change token ownership:

- They must not trigger token release through `TokenStatus = 0x0001`.
- They must not trigger takeover through TOKEN_WORD.ERROR unless the problem is genuinely a token mechanism exception.
- They must not modify TOKEN_SEQ.
- They must not set or clear SUSPEND.

**Constraint:** The protocol STATION_ID used for token circulation can only be `0x00` or `0x01–0xF7`. `0xFF` must not be used. `0xFF` is reserved exclusively for broadcast configuration.

### 11.2 Internal Transaction Configuration Functions

`ts_cfg_timeout()`, `ts_cfg_timeout_times()`, and `ts_cfg_hold()` are internal Master transaction configuration functions. They only update the Master's local configuration table and do not generate bus frames.

Remote configuration is sent through `token_config_station()` defined in Section 12.4.4.

The Master's own parameters are configured locally through `ts_cfg_*` and are not sent over the bus.

**ts_cfg_timeout**

```c
// station_id: Configuration target; 0xFF means broadcast configuration
// timeout_ms: Token timeout duration, in ms
TokenResult ts_cfg_timeout(uint8_t station_id, uint32_t timeout_ms);
```

Sets TOKEN_TIMEOUT for the specified node.

The Master uses this time to determine whether a node has exceeded its normal token waiting period, and combines it with `ts_cfg_timeout_times` to determine the maximum waiting time.

A typical configuration sequence is to first set a common timeout for all nodes and then override it for nodes requiring a different timeout:

```c
ts_cfg_timeout(0xFF, t1_shared_by_all);
ts_cfg_timeout(StationiId, t2_for_specific_station);
```

**Note:** The Master's TOKEN_TIMEOUT must be greater than or equal to `max(t1_shared_by_all, t2_for_specific_station)`.

**ts_cfg_timeout_times**

```c
// station_id: Configuration target; 0xFF means broadcast configuration
// timeout_times: Number of additional delay attempts allowed
TokenResult ts_cfg_timeout_times(uint8_t station_id, uint32_t timeout_times);
```

Sets the number of additional delay attempts allowed for the specified node.

After receiving the node's BUSY status, the Master recalculates the maximum waiting time based on this configuration.

Maximum waiting time:

```c
Tmax = TOKEN_TIMEOUT * (1 + TIMEOUT_TIMES)
```

**ts_cfg_hold**

```c
// station_id: Configuration target; 0xFF means broadcast configuration
// hold_period_ms: Minimum token holding time, in ms
TokenResult ts_cfg_hold(uint8_t station_id, uint32_t hold_period_ms);
```

Sets the minimum holding time after the specified node acquires the token.

The node must not release the token before this minimum holding time has elapsed. If no value is configured, no minimum holding-time restriction is imposed.

## 12. External API Definitions

Token-Stack provides core management APIs and connects to the underlying communication system through the Token_Port interface.

### 12.1 Core APIs

The following APIs are based on the internal model defined in Chapter 11. All APIs use the unified TokenResult return type.

**token_init**

```c
TokenResult token_init(const TokenConfig *config);
// config: Token-Stack initialization configuration
```

Initializes Token-Stack, loads system configuration, and completes component initialization.

**token_set_magic**

```c
TokenResult token_set_magic(uint32_t magic);
// magic: Three-byte TOKEN_MAGIC; only the lower 24 bits are used
```

Sets the TOKEN_MAGIC used by Token-Stack.

**token_start**

```c
TokenResult token_start(uint8_t token_seq);
// token_seq: TOKEN_SEQ for the new token round
```

Starts a new round of token circulation.

`token_seq` overrides `initial_seq`. The Master must provide a new TOKEN_SEQ each time it starts a new round.

**token_acquire**

```c
TokenResult token_acquire(void);
// No parameters; uses the current TokenStack state to determine whether the token can be acquired
```

Acquires the token.

The operation succeeds only when the local node determines that the current frame is addressed to it, TOKEN_SEQ matches, and SUSPEND is not active. Otherwise, the corresponding error code is returned.

**token_release**

```c
TokenResult token_release(void);
// No parameters; uses the current TokenStack state
```

Releases the token currently held by the local node.

If called by a node that does not hold the token, it returns TOKEN_ERR_NO_TOKEN.

**token_wait**

```c
TokenResult token_wait(uint32_t timeout);
// timeout: Waiting timeout, in ms
```

Waits for the token or for a relevant state change.

Return values:

```text
0 (TOKEN_OK)        Token acquired
TOKEN_PENDING       A state change occurred, but the token was not acquired
TOKEN_SUSPENDED     Token circulation is suspended
TOKEN_ERR_TIMEOUT   Wait timeout
```

**token_recover**

```c
TokenResult token_recover(uint8_t token_seq);
// token_seq: TOKEN_SEQ for the recovered token generation
```

Executed by the Master to take over and recreate the token, updating the token generation sequence number.

`token_seq` must differ from the current TOKEN_SEQ to identify a new token generation. If it is the same, return TOKEN_ERR_SEQ_MISMATCH.

**T-Schedule and Remote Configuration**

```c
TokenResult token_set_station_list(const uint8_t *station_list,
                                   uint16_t station_count);

TokenResult token_publish_schedule(void);

TokenResult token_set_station_list_and_publish(const uint8_t *station_list,
                                               uint16_t station_count);

TokenResult token_config_station(uint8_t target_station_id,
                                 uint8_t command,
                                 const void *payload,
                                 uint16_t payload_len);
```

**Frame Reception and Processing**

```c
TokenResult master_token_poll(void);      /* Master only; called periodically by the main loop */
TokenResult station_token_process(void);  /* Ordinary nodes only; driven by messages and timer events */
```

### 12.2 Underlying Adaptation Interface

**Token_Port**

Token-Stack interacts with the underlying communication system through Token_Port. The user implements the following interface according to the actual communication environment.

Token_Port function pointer definitions:

```c
typedef struct
{
    /* Send one Token-Stack data frame.
     * Return 0 on success, negative value on failure.
     * data/len represent the complete frame. The implementation must not modify the frame content. */
    int (*send)(const void *data, uint16_t len);

    /* Receive one Token-Stack data frame.
     * Return 0 on success, negative value on failure or when no data is available.
     * *len is the buffer capacity on entry and the actual frame length on return. */
    int (*receive)(void *data, uint16_t *len);

    /* Get the current time in milliseconds; must be monotonically increasing. */
    uint32_t (*get_time_ms)(void);

    /* Lock to protect TokenStack internal state. */
    void (*lock)(void);

    /* Unlock; must be paired with lock. */
    void (*unlock)(void);

} Token_Port;
```

Key points:

- `send` / `receive` return `int`, using 0 for success and negative values for failure. Token-Stack determines internally whether to retry or report an error.
- `get_time_ms` returns a `uint32_t` monotonic millisecond value. It is used for TOKEN_TIMEOUT, HOLD_PERIOD, and BUSY timing. Natural `uint32_t` wraparound must be handled.
- `lock` / `unlock` return `void`. They may be implemented as empty functions in a single-threaded environment, but must always be called in pairs.
- These function pointers are provided by the user through `TokenConfig.port`. Token-Stack only invokes the callbacks and does not directly depend on the underlying communication protocol.

Interface responsibilities:

| Interface | Function |
|---|---|
| send | Send a Token-Stack data frame |
| receive | Receive a Token-Stack data frame |
| get_time_ms | Get the current time in milliseconds |
| lock | Lock |
| unlock | Unlock |

### 12.3 Interface Usage Principles

1. Token-Stack core APIs are called by the user.
2. Token_Port is implemented by the user according to the underlying communication system.
3. Token-Stack does not directly depend on any specific communication protocol.
4. Master-only operations can only be performed by the Master.
5. After ERROR, the Master performs takeover. No Resume interface is provided.

### 12.4 T-Schedule and Remote Configuration Interface Description

This section only describes the T-Schedule and remote configuration interfaces added in Section 12.1.

The frame reception, parsing, state progression, invocation methods, and constraints of `master_token_poll()` / `station_token_process()` are defined in Section 8.7 and are not repeated here.

`ts_cfg_timeout()`, `ts_cfg_timeout_times()`, and `ts_cfg_hold()` are internal Master transaction configuration functions defined in Chapter 11. They only update the Master's local configuration table and do not generate bus frames. Remote configuration is sent through `token_config_station()`.

#### 12.4.1 token_set_station_list()

```c
TokenResult token_set_station_list(const uint8_t *station_list,
                                   uint16_t station_count);
```

- **Permission:** Master only. If called by an ordinary node, return TOKEN_ERR_NOT_MASTER.
- **Function:** Locally replaces the Master's `token_station_list` and `token_station_count`. It does not send any bus frame, update TOKEN_SEQ, or start a new round.
- **Parameter validation:**
  - `station_count <= MAX_STATION_NUMBER`; otherwise return TOKEN_ERR_INVALID_PARAM.
  - If `station_count > 0`, `station_list` must not be NULL.
  - Every address must be within `0x01–0xF7`. Addresses `0x00` and `0xF8–0xFF` are not allowed.
  - Duplicate addresses are not allowed.
  - The list order defines the token transfer order. It is non-circular; the next target of the last node is `0x00` (Master).
- `station_count = 0` and `station_list = NULL` may be used to clear the schedule. After clearing, `token_start()` returns TOKEN_ERR_STATE.
- Returns TOKEN_OK on success.

#### 12.4.2 token_publish_schedule()

```c
TokenResult token_publish_schedule(void);
```

- **Permission:** Master only.
- **Function:** Uses the current `token_station_list`, `token_station_count`, and TOKEN_SEQ to assemble a CMD_TOKEN_SCHEDULE frame according to Section 5.3.1 and broadcast it. It does not update TOKEN_SEQ or start token circulation.
- **Invocation constraints:**
  - The Master may publish while holding the token or while in SUSPEND state.
  - The Master should not publish a new schedule while an ordinary node holds the token. The implementation may return TOKEN_ERR_STATE.
  - Successful publication only means that the frame has been handed to `Token_Port.send()`. It does not wait for node acknowledgments.
  - If transmission fails, return TOKEN_ERR_PORT.
- **Rules for ordinary nodes after receiving the schedule (processed inside `station_token_process()`):**
  1. Validate the frame format, TOKEN_SEQ, and CMD_TOKEN_SCHEDULE.
  2. If the node has not yet synchronized TOKEN_SEQ, accept the schedule and record its TOKEN_SEQ. A node that is already synchronized accepts only a schedule whose TOKEN_SEQ matches its current value; otherwise, discard it.
  3. Search TOKEN_LIST for the node's own `station_id`.
  4. If found, set `token_next_station_id` to the next node in the list. If the node is the last one, set it to `0x00`. Set `token_next_station_valid = 1`.
  5. If not found, set `token_next_station_valid = 0`. The node does not participate in the current round.
  6. Do not change current token ownership and do not send CMD_TOKEN_RELEASE.
- After publishing the schedule, the Master must still call `token_start(token_seq)` to specify the first receiving node and start a new round.
- It is recommended to revise Section 5.3.1 accordingly: the lower 16 bits of TOKEN_WORD in the schedule frame should use `0x0000` to avoid contaminating the PRESENT = 1 semantics. If this is not adopted for the time being, nodes must first check `TokenParam == CMD_TOKEN_SCHEDULE` and must not interpret the field as ordinary token status.

#### 12.4.3 token_set_station_list_and_publish()

```c
TokenResult token_set_station_list_and_publish(const uint8_t *station_list,
                                               uint16_t station_count);
```

- **Permission:** Master only.
- **Function:** Combines calls to `token_set_station_list()` and `token_publish_schedule()`. It uses an internal lock to prevent the list from being modified concurrently between setting and publication.
- **Failure semantics:** Returns TOKEN_ERR_INVALID_PARAM if parameter validation fails, or TOKEN_ERR_PORT if publication fails. If publication fails, the local list has already been updated, and the caller may retry `token_publish_schedule()`.
- Returns TOKEN_OK on success.

#### 12.4.4 token_config_station()

```c
TokenResult token_config_station(uint8_t target_station_id,
                                 uint8_t command,
                                 const void *payload,
                                 uint16_t payload_len);
```

- **Permission:** Master only. If called by an ordinary node, return TOKEN_ERR_NOT_MASTER.
- **Function:** Sends system configuration commands through SET Payload. It does not change token ownership or update TOKEN_SEQ.
- **Parameters:**
  - `target_station_id`: `0xFF` means broadcast configuration; `0x01–0xF7` identifies a specific node. Other values return TOKEN_ERR_INVALID_PARAM.
  - `command`: System configuration command number, in the range 0–127. User commands are outside the scope of this API.
  - `payload`: COMMAND_PAYLOAD, excluding TOTAL_COUNT and COMMAND. It may be NULL when `payload_len = 0`.
  - `payload_len <= 253`, because `TOTAL_COUNT = 2 + payload_len` and the maximum value is 255.
- **Frame assembly rules:**
  - `ControlFlag = 1`, and `TOKEN_CTRL.SET = 1`.
  - Set `TOKEN_CTRL.TARGET_STATION_ID_BITFLAG = 1` and include `target_station_id`.
  - In SET Payload, `TOTAL_COUNT = 2 + payload_len`, followed by COMMAND and COMMAND_PAYLOAD.
  - Use the current TOKEN_SEQ without updating it.
- **Invocation constraints:**
  - It is recommended that the Master send configuration while holding the token or in SUSPEND state. Broadcast configuration is recommended during SUSPEND or before starting a new round.
  - Successful transmission only means that the frame has been handed to the adaptation layer. Delivery is not guaranteed. The current version does not define a configuration acknowledgment.
  - Ordinary nodes parse the frame in `station_token_process()`. If `target_station_id` is `0xFF` or matches their own `station_id`, they update their local parameters according to `command`; otherwise, they ignore the frame. Configuration frames do not change token ownership.
  - Nodes that have not synchronized TOKEN_SEQ discard configuration frames. They must first synchronize through T-Schedule.
- **Relationship with ts_cfg_*:**
  - `ts_cfg_timeout()`, `ts_cfg_timeout_times()`, and `ts_cfg_hold()` only update the Master's local configuration table and do not send anything.
  - Remote application requires an additional call to `token_config_station()`.
  - The Master's own parameters are configured locally through `ts_cfg_*`. Do not use `token_config_station(0x00, ...)` for the Master itself.

Typical usage:

```c
/* Update the Master's local configuration table */
ts_cfg_timeout(0xFF, t1_shared_by_all);
ts_cfg_timeout(specific_station_id, t2_for_specific_station);
ts_cfg_timeout_times(0xFF, 1);
ts_cfg_hold(0xFF, hold_ms);

/* Broadcast common parameters, then override for a specific node */
token_config_station(0xFF, TS_CFG_TIMEOUT, &t1_shared_by_all, sizeof(t1_shared_by_all));
token_config_station(specific_station_id, TS_CFG_TIMEOUT,
                     &t2_for_specific_station, sizeof(t2_for_specific_station));
```

#### 12.4.5 Frame Reception Processing Interface

The function prototypes for `master_token_poll()` and `station_token_process()` are listed in Section 12.1.

Their frame reception, parsing, state progression, event signaling, invocation methods, and constraints are defined in Section 8.7 and are not repeated here.

#### 12.4.6 Return Value Definitions

| Return Value | Meaning |
|---|---|
| TOKEN_OK | Success |
| TOKEN_ERR_INVALID_PARAM | Invalid list, invalid target address, command number out of range, Payload too long, etc. |
| TOKEN_ERR_NOT_MASTER | A non-Master called a Master-only API |
| TOKEN_ERR_STATE | Operation not allowed in the current state |
| TOKEN_ERR_PORT | Token_Port.send() / receive() failure |

## 13. User Implementation Requirements

As an independent component, Token-Stack is integrated into a specific communication system by the user through an adaptation layer.

**The adaptation layer is responsible for:**

- Delivering Token-Stack data to the underlying communication system for transmission.
- Receiving Token-Stack data from the underlying communication system.
- Performing data transmission according to the actual communication method.
- Maintaining the frame format and field semantics defined by Token-Stack.

**Token-Stack is responsible for:**

- Token creation and transfer.
- Token ownership state management.
- Node list management.
- Token operation parameter management.
- BUSY, SUSPEND, and ERROR state management.
- TOKEN_TIMEOUT evaluation.
- Duplicate release detection, based on the current TOKEN_SEQ and current holder state.
- Token takeover and recreation.

**Token-Stack is not responsible for:**

- Implementing the underlying communication protocol.
- Physical link management.
- Master failure detection strategies.
- Executing specific user business tasks.
- Defining the internal structure of user-defined COMMAND_PAYLOAD.

## 14. Design Boundaries

Token-Stack is a general-purpose token management mechanism, not an extension of any specific communication protocol.

It does not require the underlying communication system to have a particular network structure, nor does it specify how user business data must be organized.

Its core responsibility is:

Unified management of token creation, ownership, circulation, suspension, exception takeover, and restart.

How tokens are transmitted at the underlying communication layer and how business tasks are executed are determined by the systems that use Token-Stack.