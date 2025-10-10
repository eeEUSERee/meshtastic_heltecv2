# Meshtastic Heltec V2.1 Auto-Builds

This repository automatically builds the **Meshtastic firmware** for the **Heltec WiFi LoRa 32 V2** board every night (development branch).

## Downloads

- Go to the [Actions tab](../../actions)
- Click the latest successful workflow run
- Download the `heltec-v2_1-firmware` artifact

Each artifact includes:
- `firmware.bin` - Update firmware
- `firmware.factory.bin` - Full firmware (including bootloader)

## Flashing

1. Visit [https://flasher.meshtastic.org](https://flasher.meshtastic.org) using Chrome, Edge, or another Chromium-based browser
2. Connect your Heltec device via USB
3. Select device: **ESP32** → **DIY V1**
4. Click **Choose File** and select `firmware.factory.bin`
5. Click **Flash**
6. Follow the on-screen instructions

**Note:** Firefox and Safari do not support Web Serial API required for flashing.

## Important Notes

- These are **development builds** and may contain bugs
- Always backup your configuration before flashing
- The `firmware.factory.bin` will erase all settings

## Hardware Versions

There are two versions of Heltec WiFi LoRa 32 V2 boards that are **visually identical**:
- **V2.1** - Most common version (use firmware from this repository)
- **V2.0** - Older version with different battery voltage reading circuit

**Battery voltage not displaying correctly?**  
If battery voltage reading doesn't work after flashing, you likely have a V2.0 board. Use the firmware from this repository instead: [https://github.com/eeEUSERee/meshtastic_heltecv2](https://github.com/eeEUSERee/meshtastic_heltecv2)

## Useful Links

- [Meshtastic Documentation](https://meshtastic.org/docs/)
- [Heltec V2 Hardware Info](https://meshtastic.org/docs/hardware/devices/heltec/v2/)
- [Meshtastic Discord](https://discord.gg/meshtastic)

---

*This repository is not officially affiliated with the Meshtastic project.*