# S5 / S6 BMS Reference

Complete reference for the CAN-bus BMS used in VanMoof A5 / S5 / S6 bicycles.

Unlike the S3/S4 pack, this BMS has **no Modbus and no UART interface**. It is a node on
the bike's main CAN bus and broadcasts its telemetry autonomously; commands reach it
through the power-control board.

## Protocol Configuration

| Parameter | Value |
|-----------|-------|
| Protocol | Raw CAN (SocketCAN `can_frame`, 16 bytes) |
| Bit rate | 1 Mbps |
| Identifier | 29-bit extended (CAN_EFF, `0x80000000` set on the wire) |
| DLC | 0-8 per frame (longer records are segmented) |
| Byte order | little-endian (see [Byte Order](#byte-order)) |

---

## Addressing

Every signal on the bus has a 4-field address packed into the 29-bit identifier:

```
CAN_ID = (node << 21) | (signal << 13) | (port << 5) | (sub & 0x1F)

node   = (id >> 21) & 0xFF    // device / ECU              bits 28..21
signal = (id >> 13) & 0xFF    // sub-system / signal index  bits 20..13
port   = (id >>  5) & 0xFF    // message class              bits 12..5
sub    =  id        & 0x1F    // sub-id / register          bits  4..0
```

The whole battery/power segment uses `port = 0x82`. The `0x10` bit of `sub` is the
request/response direction flag: set = a read request that makes the node publish,
clear = incoming data.

Receivers match on `(node, signal)` only — `port` and `sub` are not part of the lookup key.

### Node Map

| Node | Device |
|------|--------|
| `0xA4` | Battery pack (primary) |
| `0xA7` | Charger |
| `0xA3` | Power-control board |
| `0xA2` | Power-pedal / e-shifter switch |
| `0x8D` | Motor controller |
| `0xC1` | E-lock |
| `0xC3` | Rear carrier |
| `0x82` | Main-module power node |

### Heartbeats

```
heartbeat_id = 0x01111000 | ((node & 0x7F) << 5)
```

| Node | Heartbeat ID |
|------|--------------|
| `0xA4` battery | `0x01111480` |
| `0xA3` power-control | `0x01111460` |
| `0xC1` e-lock | `0x01111820` |

---

## Battery Telemetry Signals (node `0xA4`)

Broadcast by the BMS, no request needed. `port = 0x82`, `sub = 0x00`, so
`CAN_ID = 0xA4<<21 | signal<<13 | 0x1040`.

| Signal | CAN ID | Length | Contents |
|--------|--------|--------|----------|
| 0x03 | `0x14807040` | 5 | Charging: charge current + charge voltage |
| 0x04 | `0x14809040` | 5 (segmented) | Per-cell voltages |
| 0x05 | `0x1480B040` | 7 | Capacity: RSOC, remaining capacity, average current |
| 0x06 | `0x1480D040` | 6 | Warning / alarm flags + cell imbalance |
| 0x07 | `0x1480F040` | 3 | Status flags + mode nibble |
| 0x08 | `0x14811040` | 8 | Pack voltage + min/max cell voltage |
| 0x09 | `0x14813040` | 0x1A | Temperatures + discharge current |
| 0x0A | `0x14815040` | 8 | Health: capacities, SOH, cycle count |
| 0x0B* | - | - | Lifetime counters (see [Lifetime Record](#lifetime-record)) |

Signals `0x01` and `0x02` are additional descriptors on the battery node (cell /
state-init series) and carry no decoded telemetry.

\* The lifetime record is read by the S6 controller as an aggregated object; its raw
signal index on the battery node has not been pinned down.

### Signal 0x03 - Charging (`0x14807040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | U16 | Charge current | mA |
| 2-3 | U16 | Charge voltage | mV |

### Signal 0x04 - Cell Voltages (`0x14809040`)

12 consecutive U16 cell voltages in mV (offsets 0-23), segmented across multiple frames
and reassembled in arrival order.

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | U16 | Cell 1 voltage | mV |
| 2-3 | U16 | Cell 2 voltage | mV |
| ... | ... | ... | ... |
| 22-23 | U16 | Cell 12 voltage | mV |

Twelve slots are always reported; an unpopulated slot on a smaller pack reads as 0. See
[Pack Configuration](#pack-configuration) for the cell-count caveat.

### Signal 0x05 - Capacity (`0x1480B040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | U16 | RSOC (relative state of charge) | % |
| 2-3 | U16 | Remaining capacity | mAh |
| 4-5 | I16 | Average current | mA |

The controller republishes offset 0 twice: once raw, once through the
[SoC Display Curve](#soc-display-curve).

### Signal 0x06 - Warning (`0x1480D040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-3 | flags | Alarm bits (see [Warning Flags](#warning-flags)) | - |
| 4 | U8 | Cell imbalance | mV |

### Signal 0x07 - Status (`0x1480F040`)

| Offset | Type | Field |
|--------|------|-------|
| 0-5 | flags | Status bits (see [Status Flags](#status-flags)) |
| 6 | mixed | Bits 0-3 = mode nibble, bits 4-7 = status flags |

Mode index = `(byte[6] & 0x0F) - 2`, used to index a 12-entry mode-name table.

### Signal 0x08 - Voltage (`0x14811040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | U16 | Total pack voltage | mV |
| 2-3 | U16 | Minimum cell voltage | mV |
| 4-5 | U16 | Maximum cell voltage | mV |

### Signal 0x09 - Temperature (`0x14813040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0 | I8 | Cell temperature 1 | °C |
| 1 | I8 | Cell temperature 2 | °C |
| 2 | I8 | Charge MOSFET temperature | °C |
| 3 | I8 | Discharge MOSFET temperature | °C |
| 4-5 | U16 | Discharge current | mA |
| 6-7 | U16 | Discharge current limit (max current) | mA |

Temperatures are signed degrees Celsius directly — there is no offset or divisor, unlike
the S3/S4 `(x-2731)/10` formula.

### Signal 0x0A - Health (`0x14815040`)

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | I16 | Nominal capacity | mAh |
| 2-3 | I16 | Full charge capacity | mAh |
| 4-5 | I16 | SOH (state of health) | % |
| 6-7 | I16 | Cycle count | count |

### Lifetime Record

Long-term protection-event counters. Read by the S6 controller as an aggregated object;
offsets are relative to the start of the record.

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | - | Unidentified | - |
| 2-3 | U16 | COCP event counter (charge over-current) | count |
| 4-5 | U16 | DOCP event counter (discharge over-current) | count |
| 6-7 | U16 | OTP event counter (over-temperature) | count |
| 8 | U8 | Self-discharge rate | % |
| 9-10 | U16 | Effective pack energy | Wh |
| 11-12 | U16 | Effective pack capacity | mAh |

---

## Battery Command Channel

Commands are not sent to the battery node directly. They go to the **power-control board**
(node `0xA3`, signal `0x01`), which relays them to the pack.

| Property | Value |
|----------|-------|
| CAN ID | `0x14603040` |
| Payload | 1 byte opcode in `data[0]`, remainder zero |

| Opcode | Command | Description |
|--------|---------|-------------|
| `0x00` | Battery OFF | Cut the pack's output power |
| `0x01` | Battery ON | Power the pack up |
| `0x05` | IdentifyCharger | Ask the pack to identify the attached charger |
| `0x06` | Battery RESET | Reset the BMS |
| `0x08` | Shipping mode | Lowest-power storage state |
| `0x09` | Clear faults | Clear latched fault flags |

```console
cansend can0 14603040#0100    # battery ON
cansend can0 14603040#0000    # battery OFF
cansend can0 14603040#0600    # battery RESET
cansend can0 14603040#0800    # shipping mode
cansend can0 14603040#0900    # clear fault flags
```

Before sending IdentifyCharger the controller first clears the charger's test & burn-in
mode (see [Charger Node](#charger-node-0xa7)), otherwise identify is blocked. Before
sending RESET it forces its own `IsPrimaryInserted` flag true so the reset does not race a
transient "not inserted" reading.

---

## Power-Control Status (node `0xA3`)

| Signal | CAN ID | Description |
|--------|--------|-------------|
| 0x02 | `0x14605040` | Power-control state / control |
| 0x04 | `0x14609040` | Power-control measurements |

The 8-byte state frame:

| Offset | Field | Values |
|--------|-------|--------|
| 0 | Power-control state | 0 = off, 1 = on, 3 = standby, 5 = identify |
| 2 bit 0 | IsPrimaryInserted | 1 = primary battery present |
| 2 bit 2 | Battery INS-DET FAIL | insertion-detect failure |

A cleared bit 0 makes the controller log *"Primary battery not detected"*.

---

## Charger Node (`0xA7`)

| Frame | CAN ID | Data | Meaning |
|-------|--------|------|---------|
| State init | `0x14E23040` | - | OD init / handshake |
| Clear test mode #1 | `0x14E23214` | `A5 5A 00` | Clear factory test & burn-in mode (sent first) |
| Clear test mode #2 | `0x14E23210` | `A5 5A 00` | Same routine, `sub` differs (sent second) |

```console
cansend can0 14E23214#A55A00
cansend can0 14E23210#A55A00
```

Charger capability / limit negotiation (clamping max voltage and current) runs on the
charger node's own object at signal `0x10`.

### Charger Status Records

Read by the S6 controller as aggregated objects; offsets relative to record start.

**Status record**

| Offset | Type | Field |
|--------|------|-------|
| 0 | U8 | Status byte |
| 1 | U8 | Status byte |
| 3 | U8 | Status byte |
| 5 | U8 | Error flags |

**Output record**

| Offset | Type | Field | Unit |
|--------|------|-------|------|
| 0-1 | U16 | Output voltage | mV |
| 2-3 | U16 | Output current | mA |
| 4-5 | U16 | Maximum voltage | mV |
| 6-7 | U16 | Maximum current | mA |

### Charger Mode Codes

The controller samples the charger once per second and derives a mode code:

| Code | Decoder result | Controller action |
|------|----------------|-------------------|
| 0 | Idle / still sampling | No change |
| 1 | Charging (`Success`) | Continue |
| 2 | `FailRetry` | Latch fault, or send IdentifyCharger |
| 3 | `InProgress` after 3 failed retries | Power battery off, return to standby |

Special cases:
- RSOC ≥ 97 % (`0x61`) with zero charge current → request charger identify once, report code 2.
- Charge current ≥ 200 mA → reset the sample counter, report code 0.
- RSOC 0 with no fault and mode nibble 2 → *"Trickle charging"*, retry counter cleared.
- Firmware update active on the charger → always report code 0.

---

## Flag Definitions

The pack's status and warning frames are pure bit-fields. The controller publishes each
bit as its own named boolean, but those names are runtime strings and are not recoverable
from the firmware image — only the **bit positions** below are confirmed. Named fields are
marked; the rest are listed by position so they can be logged and correlated against pack
behaviour.

### Status Flags

Signal 0x07, bytes 0-6.

| Byte | Bit | Meaning |
|------|-----|---------|
| 0 | 7 | **Charging active** |
| 0 | 5 | Unidentified (cached, not published) |
| 1 | 0 | Unidentified |
| 1 | 1 | Contributes to the derived UVP / empty-fault flag |
| 1 | 2 | Contributes to the derived UVP / empty-fault flag |
| 1 | 3-5 | Unidentified |
| 2 | 0-3, 5, 6 | Unidentified |
| 3 | 0-3, 5, 6 | Unidentified |
| 4 | 0-7 | Unidentified |
| 5 | 0, 1, 4, 5 | Unidentified |
| 6 | 0-3 | **Mode nibble** |
| 6 | 4 | **INS-DET FAIL** |
| 6 | 5 | **INS-DET** (battery insertion detected) |
| 6 | 6, 7 | Unidentified |

Derived flag: `uvp_fault = byte[1] bit 1 ? 1 : byte[1] bit 2`. When this is clear while
charging, the controller logs *"Battery has generic fault bit set, need to reset battery"*;
when RSOC is 0 and it is set, it logs *"Battery is empty and in fault (UVP), let's continue
with charging"*.

### Warning Flags

Signal 0x06, bytes 0-4. 18 alarm bits.

| Byte | Bits used |
|------|-----------|
| 0 | 7 |
| 1 | 1, 2, 3, 4 |
| 2 | 0, 1, 2, 3, 5 |
| 3 | 0, 1, 2, 3, 5, 6 |
| 4 | 0, 1 |

Byte 5 of this frame is the cell-imbalance value in mV, not a flag byte.

---

## SoC Display Curve

The raw RSOC the pack reports is **not** what the bike shows. The controller remaps it
through a piecewise-linear curve and interpolates between breakpoints:

| Raw % | 0 | 4 | 7 | 12 | 24 | 33 | 80 | 89 | 97 | 100 |
|-------|---|---|---|----|----|----|----|----|----|-----|
| **Displayed %** | 0 | 0 | 3 | 6 | 11 | 21 | 81 | 91 | 100 | 100 |

So a raw 4 % reads as empty, and raw 97 % already reads as full. A raw value above 100
falls off the end of the table and displays as 0.

---

## Controller-Derived Values

Values the bike's controller computes rather than reads:

| Value | Derivation |
|-------|------------|
| Power (W) | `(discharge_current / 1000) × (pack_voltage / 1000)` |
| Displayed SoC | [SoC display curve](#soc-display-curve) applied to raw RSOC |
| IsPrimaryInserted | Power-control state frame, `byte[2] & 1` |
| UVP / empty fault | Status frame, `byte[1] bit 1 ? 1 : byte[1] bit 2` |

---

## Pack Configuration

Sources disagree on the series-cell count and should be treated as pack-variant dependent:

- The cell-voltage record always exposes **12 slots**.
- Service documentation for the power path describes a **10S** pack.
- The bench A5/S5 pack this tool was verified against behaves as **13S**, nominal 47.97 V
  (13 × 3.69 V), and reports only min/max cell voltage on its broadcast frames.

Read the cell-voltage record and count non-zero slots rather than assuming a count.

---

## Byte Order

Multi-byte fields are **little-endian**: the bike's controller reads them with plain
in-memory 16-bit loads on a little-endian CPU, and its decoders assemble every U16 as
`byte[n] | byte[n+1] << 8`. The raw-SocketCAN broadcast path in this tool
(`--action can`, the `0x1480_460` frames) likewise decodes little-endian.

> **Known discrepancy:** `internal/canbus/battery.go` (the `--protocol canbus` path)
> currently decodes these OD telemetry fields as **big-endian**. That contradicts both
> references above. If `--action batteryState` prints byte-swapped nonsense (e.g. RSOC in
> the thousands, voltages around 0x9000+), this is why. Verify against a bench pack before
> relying on either path.

---

## Comparison with the S3 / S4 BMS

| | S3 / S4 | A5 / S5 / S6 |
|-|---------|--------------|
| Transport | Modbus RTU over UART, 9600 8N1 | CAN, 1 Mbps, 29-bit |
| Addressing | Slave ID `0xAA` + register index | Node `0xA4` + signal index |
| Access model | Master polls registers | Pack broadcasts autonomously |
| Commands | Modbus writes + ASCII UART strings | Opcode relayed via power-control node `0xA3` |
| Temperature | `(raw - 2731) / 10` °C | Signed °C directly |
| Byte order | Big-endian (Modbus) | Little-endian |
| Cell voltages | 10 individual registers | 12-slot segmented record |
| Serial number | ESN at register `0x0C`, 14 ASCII chars | 13 ASCII chars, split across two command frames |

See [S3_BMS_REFERENCE.md](S3_BMS_REFERENCE.md) for the S3/S4 register map.
