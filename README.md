# Universal BLE HIL peripheral

This nRF52 firmware is the peripheral for the `universal_ble`
hardware-in-the-loop (HIL) baseline and fault injection tests (FIT).

This is fixture v2 (contract revision 2), following the original v1 contract.
Use the matching v2 Flutter HIL harness; it rejects a mismatched revision.

The nRF52DK advertises as `UniversalBLE-HIL` and exposes one custom GATT service.
Windows HIL uses USB UART for fixture control. The BLE control characteristic
remains available for Android, Web, and older harnesses.

## 1. Hardware and software

- Nordic nRF52 DK with an nRF52832
- Zephyr 4.4.2
- Zephyr SDK with the `arm-zephyr-eabi` toolchain
- Python 3.12 and West
- SEGGER J-Link software
- USB connection for flashing, Windows fixture control, and Zephyr logs
- A Windows computer with Bluetooth LE, or Chrome with Web Bluetooth

The first-time setup is a little long because Zephyr needs its own workspace,
SDK, and Python environment. It is documented in [`docs/setup.md`](docs/setup.md).

## 2. Build and flash

Activate the local Python environment and enter the Zephyr workspace:

```powershell
.\.venv\Scripts\Activate.ps1
cd .zephyr-workspace
```

Then build and flash:

```powershell
west build -d ..\build
west flash -d ..\build -r jlink
```

After boot, the nRF52 DK prints the HIL contract revision and starts advertising.
The matching Flutter application is in `hil/` in the `universal_ble`
repository.

Use a pristine build after changing the board, Kconfig, or CMake files:

```powershell
west build `
  -p always `
  -b nrf52dk/nrf52832 `
  -d ..\build `
  ..
```

### Prebuilt firmware

GitHub Actions builds the firmware for `nrf52dk/nrf52832` on every push and
pull request, and keeps `zephyr.hex`, `zephyr.bin` and `SHA256SUMS.txt` as a
workflow artifact. Pushing a tag that starts with `v` also publishes them as a
[GitHub Release](https://github.com/Navideck/universal_ble_hil_firmware/releases/latest).

To flash a release without building, connect the DK through its debugger USB
port and copy `zephyr.hex` to the `JLINK` drive it mounts. The board resets
and starts advertising when the copy finishes.

## 3. Implemented fixture behavior

The firmware has:

- a readable value that tests can replace
- writes with and without response
- independent read-only mirrors and accepted-write counters
- notification and indication characteristics
- sequenced notification bursts with retry on temporary Zephyr buffer pressure
- scripted sequences with deliberate gaps, duplicates, or reordering
- readable CCC subscription state and negotiated ATT MTU
- scheduled peripheral disconnects
- one-shot read and write plans with an ATT error, callback delay, and optional
  disconnect delay
- a dynamic auxiliary service for exercising the standard Service Changed path
- indication scenarios, CCC-callback faults, a next-connection fault and a
  service-declaration fault for discovery
- a notification-pressure command that exhausts Zephyr's notification buffers
- long values up to 512 bytes, and a custom read/write descriptor
- an optional HID over GATT service, which Windows reserves for its own driver
- an advertising pause, to simulate a device leaving range and returning
- opt-in Just Works pairing, with bonds kept in RAM
- a telemetry characteristic with fault, pressure and disconnect counters
- UART-only `READY` and `TELEMETRY` queries that work without a BLE connection
- a reset command that restores the fixture state between tests

The complete byte-level contract is documented in
[`docs/protocol.md`](docs/protocol.md).

## 4. Fault injection semantics

A fault plan is sent over UART (or the legacy BLE control characteristic) and consumed by the next
matching read or write. The fixture can return an ATT error, delay the callback,
or disconnect while the operation is still pending. All timing happens on the
nRF52 instead of using a sleep on the host.

Reset clears values, counters, scheduled work, and fault plans. It keeps the
active BLE connection and current CCC state because changing either would also
change the test itself.

## 5. Scope and limitations

The firmware uses the stock Zephyr Bluetooth Host and Nordic SoftDevice
Controller. It can produce awkward timing and legal ATT errors, but it cannot
generate malformed ATT or link-layer packets.

The fixture accepts one BLE connection at a time, so HIL tests must run
serially.

UART is independent of the BLE connection. It does not provide power cycling
or recovery when the firmware itself stops responding.

See [the fixture protocol](docs/protocol.md#2-control-commands) for the UART
framing and commands.
