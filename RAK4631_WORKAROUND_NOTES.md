# RAK4631 EEPROM workaround notes

This branch contains a local investigation workaround for running RNode Firmware on a RAK4631 mounted on a RAK19007 WisBlock base board.

It is not intended as a final production patch.

## Context

Related issue:

https://github.com/liberatedsystems/RNode_Firmware_CE/issues/113

The official RNode Firmware 1.86 flashed correctly, but the RAK4631 did not respond to `rnodeconf --info`.

Debugging showed that the firmware booted, USB serial worked, the SX1262 modem was detected, and `LoRa->preInit()` succeeded. The firmware then hung while reading the emulated EEPROM from `InternalFS`/LittleFS, specifically inside:

```text
eeprom_lock_set() -> eeprom_read() -> file.read()

Formatting and recreating the InternalFS EEPROM file avoided the hang and allowed the firmware to reach the unprovisioned state.

However, provisioning through rnodeconf --rom still failed to produce a valid persistent EEPROM.

What this branch changes

This branch includes workaround changes used only for investigation:

disables display support for the RAK4631 test build
disables BLE support for the RAK4631 test build
adds a local self-provisioning path for RAK4631 / 868 MHz EEPROM data
creates a valid EEPROM checksum but uses an invalid placeholder signature
bypasses NRF52 device_init() so that hw_ready becomes true and the radio can go online

With these changes, Reticulum can bring up the RNode interface:

RNodeInterface[RAK4631 RNode 868] is configured and powered up

MeshChatX was able to exchange LoRa messages with a Heltec V4 RNode using:

Frequency:        868000000
Bandwidth:        125000
Spreading factor: 8
Coding rate:      5
TX power:         7 dBm
Important warning

This is not a proper final fix.

The current workaround bypasses verification/trust logic and creates a self-provisioned device with an invalid signature.

A proper fix should probably focus on:

robust handling of the emulated EEPROM file on NRF52/RAK4631
validating/recreating the EEPROM file if it is missing or corrupt
avoiding hangs in file.read()
making rnodeconf --rom provisioning reliable on RAK4631
preserving the normal device verification and signature flow
