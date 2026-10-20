# BMS-Talker Examples

Practical examples for common tasks with the VanMoof / DynaPack BMS Toolkit.

## Basic Usage

### Read all BMS data (default)

```console
./bms --serial-port /dev/serial0
```

This reads all passive, DataFlash, and protection registers and displays them.

### Show essentials only

```console
./bms --serial-port /dev/serial0 --overview
```

Displays a compact overview: faults, versions, ESN, temperatures, voltage, current, SOC, capacity, cycle count, cell voltages, and warnings.

### Live monitoring

```console
./bms --serial-port /dev/serial0 --action live
```

Continuously refreshes a color-coded terminal display with all BMS values. Press `Ctrl+C` to exit.

### Debug mode

Add `--debug` to any command for verbose output:

```console
./bms --serial-port /dev/serial0 --debug
./bms --serial-port /dev/serial0 --action live --debug
```

### Retry connection indefinitely

```console
./bms --serial-port /dev/serial0 --loop
```

Useful on Raspberry Pi when the BMS is waking up or the connection is unstable.

---

## Diagnostics

### Read all registers with debug output

```console
./bms --serial-port /dev/serial0 --debug
```

Shows raw register values (0-94) plus all decoded data.

### Export BMS log to CSV

```console
./bms --serial-port /dev/serial0 --action exportLog
```

Exports 100 log entries to `bms_log_<timestamp>.csv`.

With a custom filename:

```console
./bms --serial-port /dev/serial0 --action exportLog --log-file my_battery_log.csv
```

### Convert a customer log file to CSV

```console
./bms --action convertLog --log-input customer_log.txt
```

No serial connection needed. Converts a BMS text log to structured CSV.

### List available serial ports

```console
./bms --action showPorts
```

No serial connection needed. Useful for finding the correct port.

---

## Charge & Discharge Control

### Enable charging

```console
./bms --serial-port /dev/serial0 --action chargeOn
```

### Disable charging

```console
./bms --serial-port /dev/serial0 --action chargeOff
```

### Enable discharging

```console
./bms --serial-port /dev/serial0 --action discharge
```

### Disable discharging

```console
./bms --serial-port /dev/serial0 --action dischargeoff
```

---

## Calibration

### Calibrate discharge current

```console
./bms --serial-port /dev/serial0 --action calibrateDSG --calibrate-current 1000
```

Sends `DSG CAL=1000` to the BMS. Waits 7 seconds for processing.

### Calibrate charge current

```console
./bms --serial-port /dev/serial0 --action calibrateCHG --calibrate-current 2000
```

Sends `CHG CAL=2000` to the BMS. Waits 7 seconds for processing.

---

## ESN (Electronic Serial Number)

### Write ESN and manufacture date

```console
./bms --serial-port /dev/serial0 --action writeESN --esn "VM13147A000001" --esn-date "20220115"
```

ESN must be exactly 14 characters. Date format is YYYYMMDD.

### Clear ESN via serial

```console
./bms --serial-port /dev/serial0 --action resetESN
```

### Clear ESN via Modbus

```console
./bms --serial-port /dev/serial0 --action resetESNModbus
```

---

## GPIO & Pin Control

### Enable charge port GPIO

```console
./bms --serial-port /dev/serial0 --action gpioOn
```

### Disable charge port GPIO

```console
./bms --serial-port /dev/serial0 --action gpioOff
```

### Enable detect pin

```console
./bms --serial-port /dev/serial0 --action detectOn
```

### Disable detect pin

```console
./bms --serial-port /dev/serial0 --action detectOff
```

### Enable key input

```console
./bms --serial-port /dev/serial0 --action keyInOn
```

### Disable key input

```console
./bms --serial-port /dev/serial0 --action keyInOff
```

---

## Ship Mode & Power Down

### Ship mode (disable battery output)

```console
./bms --serial-port /dev/serial0 --action shipMode
```

Puts the BMS into ship mode (lowest power state). The battery will not output power until woken up.

### Ship mode + disable discharge

```console
./bms --serial-port /dev/serial0 --action ship
```

Enters ship mode and then disables the discharge MOSFET. This is the recommended way to prepare a battery for shipping.

---

## Firmware Update

### Flash firmware to BMS

```console
./bms --serial-port /dev/serial0 --action updateFirmware --firmware-file firmware_v007.bin
```

This will:
1. Erase shadow flash
2. Write firmware in 32-byte chunks
3. Verify CRC
4. Reset the MCU
5. Wait for the BMS to reboot (up to 180 seconds)

**Use with caution.** A failed firmware update can brick the BMS. Make sure the serial connection is stable and the battery has sufficient charge.

---

## Reset & Recovery

### Clear power failure flags

```console
./bms --serial-port /dev/serial0 --action clearPF
```

Clears any stored power failure / fault flags. The BMS will reboot. Make sure the battery is physically in good condition before clearing faults.

### Clear BMS log

```console
./bms --serial-port /dev/serial0 --action clearLog
```

### Reset MCU

```console
./bms --serial-port /dev/serial0 --action resetMCU
```

Triggers a microcontroller reset.

### Factory reset BMS

```console
./bms --serial-port /dev/serial0 --action resetBMS
```

**Warning:** This removes the ESN, calibration data, and cycle count. Use only if you know what you're doing.

---

## Debug Mode

### Enable BMS debug/test mode

```console
./bms --serial-port /dev/serial0 --action debug
```

### Disable BMS debug/test mode

```console
./bms --serial-port /dev/serial0 --action debugoff
```

---

## Raspberry Pi Setup

### Typical setup on Raspberry Pi

1. Enable UART via `raspi-config` -> Interface Options -> Serial Port
2. Reboot
3. Connect wires: RX to TX, TX to RX, TEST to GND, GND to GND
4. Verify connection by toggling TEST to GND — you should see the BMS startup message
5. Run the tool:

```console
./bms --serial-port /dev/serial0 --debug --loop
```

### Using a USB-to-serial adapter

```console
./bms --serial-port /dev/ttyUSB0 --action show
```

Find the correct port with:

```console
./bms --action showPorts
```

---

## Combining Flags

### Overview with debug on Raspberry Pi with retries

```console
./bms --serial-port /dev/serial0 --overview --debug --loop
```

### Live monitoring with debug

```console
./bms --serial-port /dev/serial0 --action live --debug
```

### Export log with custom file and debug

```console
./bms --serial-port /dev/serial0 --action exportLog --log-file battery_dump.csv --debug
```

---

## CAN Bus (S5/S6 - Experimental)

CAN bus support requires a SocketCAN interface on Linux (e.g., Raspberry Pi with a CAN hat).
Register definitions are not yet available — only transport, commands, and firmware update are implemented.

### Setup CAN interface

```console
sudo ip link set can0 up type can bitrate 500000
```

### Read BMS data over CAN bus

```console
./bms --protocol canbus --can-interface can0 --action show
```

### Enable charging over CAN bus

```console
./bms --protocol canbus --can-interface can0 --action chargeOn
```

### Disable charging over CAN bus

```console
./bms --protocol canbus --can-interface can0 --action chargeOff
```

### Ship mode over CAN bus

```console
./bms --protocol canbus --can-interface can0 --action shipMode
```

### Wake BMS from standby

```console
./bms --protocol canbus --can-interface can0 --action wakeup
```

### Flash firmware via SPIN bootloader (CAN bus)

```console
./bms --protocol canbus --can-interface can0 --action updateFirmware --firmware-file firmware_s5.bin
```

### Flash AP firmware (CAN bus)

```console
./bms --protocol canbus --can-interface can0 --action updateFirmwareAP --firmware-file firmware_ap.bin
```

### Enter/exit bootloader manually

```console
./bms --protocol canbus --can-interface can0 --action enterBootloader
./bms --protocol canbus --can-interface can0 --action exitBootloader
```

### CAN bus with debug and retry

```console
./bms --protocol canbus --can-interface can0 --action show --debug --loop
```

### Using virtual CAN for testing

```console
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
./bms --protocol canbus --can-interface vcan0 --action show --debug
```
