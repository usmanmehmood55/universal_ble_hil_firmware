# HIL fixture contract

## 1. Identity

- Device name: `UniversalBLE-HIL`
- Manufacturer ID bytes: `57 7e`
- Manufacturer payload: contract revision `02 00`
- Service UUID: `7e570001-7e57-4e57-8e57-7e5700000001`

All characteristic UUIDs share that base and change the first field:

| Suffix | Purpose                           | Properties             |
| ------ | --------------------------------- | ---------------------- |
| `0002` | Control                           | Write                  |
| `0003` | State                             | Read                   |
| `0004` | Deterministic value               | Read                   |
| `0005` | Write with response               | Write                  |
| `0006` | Write without response            | Write without response |
| `0007` | Last write-with-response value    | Read                   |
| `0008` | Last write-without-response value | Read                   |
| `0009` | Test notifications                | Notify                 |
| `000a` | Test indications                  | Indicate               |
| `000b` | Multi-property value              | Read, write, notify    |
| `000f` | Telemetry (see section 5)         | Read                   |

For example, the notification UUID is
`7e570009-7e57-4e57-8e57-7e5700000001`.

The deterministic value characteristic (`0004`) carries two descriptors: a
User Description reading `Deterministic read value`, and a custom descriptor
`000e` that can be read and written. Its reset value is UTF-8
`HIL-DESCRIPTOR-V1`.

Two more services are absent by default and added only on request:

| Service | Characteristics | Added by |
| ------- | --------------- | -------- |
| Auxiliary, `000c` | `000d`, read-only, returns `AUXILIARY-V1` | Opcodes `0b` and `0c` |
| HID over GATT, `0x1812` | HID Information and Report Map, read-only | Opcode `17` |

## 2. Control commands

The first byte is the opcode and the remaining bytes are its payload.
All 16-bit integers are little-endian. The legacy BLE transport writes those
bytes directly to the control characteristic.

For UART, open the DK's virtual COM port at 115200 baud with DTR asserted.
Send one LF-terminated line per request: eight hexadecimal request-ID digits,
a space, and the command bytes encoded as hex. For example, `00000001 01`
requests a fixture reset (not a reboot). Wait for the matching response
`HIL <id> <status>` before sending another request. Status zero means the
fixture accepted the command; a negative status means the fixture rejected
it. Acceptance does not prove a scheduled action fired.
Unrelated output is Zephyr logging. A UART-only opcode `ff` with no payload
returns `HIL <id> READY 2 <BLE address>`.
UART-only opcode `fe` with no payload returns `HIL <id> TELEMETRY <hex>`,
where the hex encodes the same 42 bytes as the BLE telemetry characteristic.
It can be read with no BLE connection.

| Opcode | Name | Payload | Effect |
| --- | --- | --- | --- |
| `01` | Reset | None | Restore values and counters; cancel scheduled work |
| `02` | Set read value | Arbitrary bytes | Replace the deterministic read value |
| `03` | Notify | Arbitrary bytes | Emit one notification with exactly this payload |
| `04` | Indicate | Arbitrary bytes | Emit one indication with exactly this payload |
| `05` | Disconnect | Delay in milliseconds, `uint16` | Peripheral-initiated disconnect after the delay |
| `06` | Notification burst | Count, size, interval; three `uint16` values | Emit sequenced notifications |
| `07` | Arm read fault | ATT error, delay, disconnect delay | Alter the next deterministic-value read |
| `08` | Arm write fault | ATT error, delay, disconnect delay | Alter the next write-with-response |
| `09` | Notification script | Size, interval, count, sequence numbers | Emit caller-selected application sequence numbers |
| `0a` | Notify on subscribe | None | Emit `CCC-ENABLED` from the next notification CCC enable callback |
| `0b` | Set auxiliary service | One byte: `00` disabled or `01` enabled | Dynamically remove or add the auxiliary GATT service |
| `0c` | Schedule auxiliary service | Enabled byte and delay, `uint16` | Change the auxiliary service after the requested delay |
| `0d` | Arm CCC delay | Delay in milliseconds, `uint16` | Delay the next notification CCC callback |
| `0e` | Arm descriptor read fault | Same five-byte fault payload | Alter the next descriptor read |
| `0f` | Arm descriptor write fault | Same five-byte fault payload | Alter the next descriptor write |
| `10` | Indicate on subscribe | None | Send `IND-CCC-ENABLED` inside the next indication CCC-enable callback |
| `11` | Indication scenario | Action byte: 1 disconnect, 2 reboot, 3 competing send | Queue `IND-FIRST`, then act before this RX callback can process its confirmation |
| `12` | Arm CCC fault | Action (1 disconnect, 2 reboot), trigger delay `uint16`, callback delay `uint16` | One-shot fault that starts inside the next notification CCC callback |
| `13` | Set long value | Length `uint16`, 0..512 | Fill the read value with byte `index & 0xff` without sending a large control write |
| `14` | Notification pressure | None | Attempt 128 notification sends with completion callbacks in one system-workqueue invocation |
| `15` | Arm next connection fault | Delay `uint16` | One-shot plan survives host disconnect and starts its disconnect timer inside the next connection callback |
| `16` | Arm service-declaration fault | Five-byte fault payload | Alter the next read of the HIL primary-service declaration, including uncached service discovery |
| `17` | Set HID service | One byte: `00` removed or `01` added | Dynamically add or remove a minimal HID over GATT service (`0x1812`) with HID Information and Report Map characteristics. Windows reserves this service for its HID driver, so it tests how a host treats a restricted service |
| `18` | Pause advertising | Duration `uint16`, optionally followed by start delay `uint16`, in milliseconds | Stop advertising immediately or after the delay, and resume after the pause. Reset cancels the pause |
| `19` | Set bonding | One byte: `00` refuse or `01` accept pairing | Accept Just Works pairing and keep the bond in RAM. Off by default so the rest of the suite runs unbonded |
| `1a` | Set advertising profile | Flags byte followed by up to four additional manufacturer bytes (two with counter enabled) | Apply on the next advertising start. `01` omits the name, `02` uses `UniversalBLE-HIL-B`, `04` advertises `7e57ff01-7e57-4e57-8e57-7e5700000001`, and `08` appends a little-endian 16-bit counter updated every 200 ms. Reset restores the default |
| `1b` | Set extended advertising | Mode byte, flags byte, pattern length byte (0 to 160) | Add a BLE 5 extended advertising set under a second address; see below |

The fault-command payload is five bytes: one ATT error byte, a `uint16`
callback delay in milliseconds, and a `uint16` peripheral-disconnect delay. An
ATT error of zero lets the operation succeed. A disconnect delay of `ffff`
disables disconnection. Each fault is consumed by exactly one matching
operation, and reset disarms both faults.

Burst notifications contain a little-endian sequence number in bytes 0 and 1.
Remaining bytes equal their zero-based byte offsets. Sizes range from 2 through
244 bytes. The firmware retries the current sequence number when Zephyr
reports transient notification-buffer backpressure, so an accepted burst
command produces exactly the requested number of frames.

The notification-script payload starts with a `uint16` payload size and a
`uint16` interval in milliseconds, followed by a one-byte count and exactly
that many little-endian `uint16` sequence numbers. The count ranges from 1
through 64. Scripted notifications use the same payload format and retry
behavior as an ordinary burst, but emit the supplied sequence numbers exactly,
including gaps, duplicates, and non-monotonic order.

Commands which need a CCC subscription fail with an ATT error when that
subscription is disabled.

`Notify on subscribe` is one-shot. It sends from the firmware's CCC callback,
before the CCC write has completed on the client. This exercises clients which
register their notification handler too late in the subscription sequence.

`Set auxiliary service` is acknowledged before delayed work changes the GATT
database. Zephyr emits the standard Service Changed indication. The auxiliary
service UUID ends in `000c`; its readable characteristic UUID ends in `000d`
and returns `AUXILIARY-V1`.

`Schedule auxiliary service` lets a Service Changed indication overlap an
active read, write, or subscription operation. `Arm CCC delay` is one-shot and
delays the next notification enable or disable callback.

`Set extended advertising` adds a second advertising set that uses extended
advertising PDUs, which a host sees only if it scans for extended
advertisements. The set advertises from a second identity: the fixture's own
static random address with the lowest bit of its last byte flipped (for
`C0:11:22:33:44:55`, `C0:11:22:33:44:54`). The two sets share one GATT
database. Like the legacy set, the extended set advertises only while no host
is connected, so a mode set over BLE goes on air after the host disconnects.

| Mode | Effect |
| ---- | ------ |
| `00` | No extended set (the reset state) |
| `01` | Non-connectable, non-scannable; the data is in the advertisement |
| `02` | Scannable; the data is only in the scan response, as BLE 5 requires of a scannable extended set |
| `03` | Connectable; replaces the legacy set until a host connects through it and that connection ends, or until 20 s pass without one |

The data is the name `UniversalBLE-HIL-X` and manufacturer data: company ID
`57 7e`, contract revision `02`, `01` (to tell it from the legacy `00`), then
the pattern, whose byte `i` is `i`. The pattern length is 0 to 160 bytes. The
set always sends extended PDUs; from 6 bytes up the data would not fit in a
legacy one in any mode, so a host that reports it all received it extended. Flag `01`
appends the same little-endian counter as `Set advertising profile`: uptime
in 200 ms steps, so both sets carry the same value at any moment.

Mode `03` exists because a connectable extended set and the connectable legacy
set would need two connection slots, and the fixture has one. While it is
active, the fixture can only be reached at the extended address.

## 3. State value

The state characteristic returns 16 bytes:

| Offset | Size | Meaning                            |
| ------ | ---- | ---------------------------------- |
| 0      | 1    | Contract revision                  |
| 1      | 1    | Notification CCC enabled           |
| 2      | 1    | Indication CCC enabled             |
| 3      | 1    | Multi-property CCC enabled         |
| 4      | 4    | Successful writes with response    |
| 8      | 4    | Successful writes without response |
| 12     | 2    | Current ATT MTU                    |
| 14     | 1    | Link security level (1 to 4)       |
| 15     | 1    | Bonds stored on the fixture        |

## 4. Reset state

- Read value: UTF-8 `HIL-READ-V1`, which also undoes a long value (`13`)
- Multi-property value: UTF-8 `MULTI-V1`
- Custom descriptor value: UTF-8 `HIL-DESCRIPTOR-V1`
- Write mirrors: empty
- Write counters: zero
- Scheduled disconnect, burst, reboot and notification-pressure work: cancelled
- Armed faults: cleared, covering reads, writes, descriptor reads and writes,
  the CCC fault (`12`), the next-connection fault (`15`) and the
  service-declaration fault (`16`)
- Notify-on-subscribe and indicate-on-subscribe plans: cleared
- Armed CCC delay: cleared
- Auxiliary service: removed through delayed work
- HID service: removed
- Bonding: refused again; existing bonds are deleted, which drops a connection to a bonded peer
- Advertising pause: ended, and a scheduled one cancelled; advertising resumes at once when not connected
- Advertising profile: the default name, service UUID and manufacturer data
- Extended advertising: off, with its three telemetry counters zero
- Telemetry event counters: zero (see section 5 for what is kept)

CCC flags continue to reflect the active connection because reset does not unsubscribe the client.

## 5. Telemetry and long values

The read-only telemetry characteristic is `7e57000f-7e57-4e57-8e57-7e5700000001`.
It returns 42 bytes, all integers little-endian:

| Offset | Type | Meaning |
| ------ | ---- | ------- |
| 0 | uint16 | Indication parameters still owned by Zephyr (0 or 1) |
| 2 | uint16 | Successfully confirmed indications |
| 4 | uint16 | Competing sends rejected while parameters were busy |
| 6 | uint16 | Indication scenario triggered while an indication was pending |
| 8 | uint16 | CCC fault callbacks triggered |
| 10 | uint32 | Boot count retained in no-init RAM across software reboot |
| 14 | uint16 | Oversized writes rejected by the fixture |
| 16 | uint16 | Pressure notifications accepted |
| 18 | uint16 | Pressure sends rejected with `-ENOMEM` |
| 20 | uint16 | Pressure notification completion callbacks |
| 22 | uint16 | Other pressure-send errors (test expects zero) |
| 24 | uint16 | Next-connection fault callbacks triggered |
| 26 | uint16 | Service-declaration fault callbacks triggered |
| 28 | uint16 | Physical disconnect callbacks since reset |
| 30 | uint16 | Disconnect timers armed since reset |
| 32 | uint16 | Disconnect timer attempts on the retained original connection |
| 34 | uint16 | Disconnect timers cancelled before execution |
| 36 | uint16 | Extended advertising set starts since reset |
| 38 | int16 | Last extended advertising error since reset (a negative errno), or 0 |
| 40 | uint16 | Connections made through the extended set since reset |

Disconnect timers retain the connection that was active when armed. Closing
that link cancels its pending timer; work already executing can only target its
retained original link. It cannot disconnect a replacement connection. Reset
cancels pending timers and clears all three timer counters. Rescheduling a timer
replaces the previous plan; the counter accounting used by CONN-007 assumes one
armed plan per reset.

Reset clears the event counters and fault plans, but never clears an indication
pending flag while Zephyr still owns its parameters. Only the indication destroy
callback releases that ownership. The boot count survives a software reboot
only. Power loss or reflashing can reset it.

Read values accept up to 512 bytes. The write-with-response value and its
mirror have a deliberately smaller 384-byte limit, allowing a valid 385-byte
ATT write to demonstrate peripheral rejection without exceeding the protocol's
512-byte limit. The telemetry counter proves that rejection reached the fixture.
The write-with-response
characteristic accepts Prepare Writes but changes the mirror only when Zephyr
executes them. Notification bursts remain
limited to 244 bytes. Oversized writes return an ATT length error.

Timing sweeps use 300 ms blocked callbacks and disconnect offsets of 0, 25, 100,
and 350 ms. The timer is started by the target callback, so BLE setup latency
does not shift the intended fault point. The 350 ms case is after callback return;
host completion can still lose the race with transport delivery of the response.

## 6. Limitations

Pairing is opt-in (opcode `19`) and uses Just Works only: there is no
passkey entry or out-of-band data, and no attribute requires encryption.
Bonds are kept in RAM, so they are lost on reboot, reset (opcode `01`) or
power loss.

Windows MTU queries read local metadata, without a server callback to interrupt.
The public host API cannot retain raw Prepare Writes to exhaust a server queue.
Successful bursts alone do not prove buffer exhaustion. The pressure command
uses `bt_gatt_notify_cb` from the system workqueue, where resource allocation is
nonblocking and completion callbacks cannot run until the batch returns. The
test requires observed `-ENOMEM`, accepted sends, completion of every accepted
send, exact received payloads, and successful notifications and GATT operations afterwards.

The next-connection fault is armed over BLE before host disconnect. Discovery
faults use a custom primary-service declaration read callback that delegates to
Zephyr's normal service reader after applying the one-shot plan. Windows tests
exercise uncached discovery inside `connect`; public `discoverServices` can
return cached metadata without reading the declaration over the radio.
The connection/discovery sweep waits for fixture advertising before its next
connect attempt. Windows can retry a connection before Dart emits a connected
event; the test therefore checks that the fixture saw the fault and at least
two physical disconnects (the deliberate host disconnect plus the fault), then
checks a usable connection. A Dart `false` event is not required for a failed
attempt that was never exposed as connected.
