# Xiaomi Smart Doorbell 3S (`MJML07-FJ`) — reverse engineering & custom firmware

Unofficial documentation and tooling for the **Xiaomi Smart Doorbell 3S**
(`MJML07-FJ`): firmware analysis, building and flashing custom images, UART
console, A/B slots, OTA.

> ⚠️ Everything is at **your own risk**. A bad flash can brick the device.
> Always take a full flash dump and keep several copies before experimenting.

## Hardware (short)

- SoC: **Ingenic T31** (MIPS32r2, Linux 3.10.14)
- Camera: **SmartSens SC301IoT** (3 MP)
- Wi-Fi/BT: **Bouffalo Lab BL616** in the `MSHWB01L-IB` module (SDIO)
- Control/power: handled by that module's firmware over UART (no separate MCU chip)
- Flash: **Zbit ZB25VQ128**, 16 MiB SPI NOR
- Power: Li-ion battery + charging board, USB-C
- Firmware: vendor **ZRT/Zeratul**, app `doorbell.out` + `imp_sync_server`

See [docs/01-hardware.md](docs/01-hardware.md) for details.

## Repository layout

| Path | Purpose |
|---|---|
| `docs/` | Hardware, partitions, image format, build, flashing (including safe re-flashing), UART, QEMU sandbox, A/B slots, OTA, network addressing, replacing the vendor application, MQTT/Home Assistant, video over RTSP, release installation |
| `tools/` | Build / verify / flash / OTA scripts |
| `firmware/` | Release notes; actual images are published as **GitHub Releases** assets |

## Quick start

1. Dump the flash and keep it safe (CH341A + SOIC-8 clip, board unpowered).
2. Unpack the image: [docs/03-firmware-format.md](docs/03-firmware-format.md).
3. Build your own rootfs: [docs/04-build.md](docs/04-build.md).
4. Test it in the QEMU sandbox: [docs/07-sandbox-qemu.md](docs/07-sandbox-qemu.md).
5. Flash the device: [docs/05-flashing.md](docs/05-flashing.md).

To install a **published release** instead of building from scratch, follow
[docs/12-install-release.md](docs/12-install-release.md): download the asset,
merge it into your own dump, flash, then configure Wi-Fi and MQTT on the device.

## Releases

- **[v0.7.0 — reliability update](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.7.0)**:
  local chime on button press, MQTT receive watchdog (40 s), reliable event
  delivery over the local JSON-RPC bus, clock synchronisation over SNTP, live
  battery telemetry, day/night control over MQTT, USB first-run provisioning
  and USB gadget switch, link watchdog and log rotation fixes. Everything from
  v0.6.0 is included (no vendor application, MQTT discovery, RTSP `/main`,
  `/sub`, `/detect`, gratuitous ARP) — see
  [firmware/README.md](firmware/README.md) and
  [docs/19-changelog-2026-12.md](docs/19-changelog-2026-12.md).

- **[v0.6.0 — video over RTSP](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.6.0)**:
  the custom daemon now also serves the encoder stream over RTSP directly from
  the device: `/main` (3 MP H.265), `/sub` (512×384) and `/detect` (key-frame
  only, about 1 fps) — no vendor application and no intermediate server, see
  [docs/17-video-rtsp.md](docs/17-video-rtsp.md). Adds Home Assistant MQTT
  discovery and gratuitous ARP announcements; keeps ring/motion/tamper/chime/
  battery/sleep/LED/IR-cut/siren control.

- **[v0.5.0 — first build without the vendor application](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.5.0)**:
  the stock `doorbell.out` is gone; a small custom daemon handles ring, motion,
  tamper, chime, battery, low-power sleep, LED, IR-cut and the tamper siren, and
  talks MQTT (retained states, commands, last-will) to any broker — see
  [docs/15-mqtt-home-assistant.md](docs/15-mqtt-home-assistant.md). No
  video/RTSP yet. Credentials are not in the image; see
  [docs/12-install-release.md](docs/12-install-release.md).
- **[v0.4.0 — minimal working build](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.4.0)**:
  stock vendor application plus one control channel, continuous logs,
  diagnostics, boot guard and a trial runner. No video/RTSP, the vendor
  application is **not** removed. See [firmware/README.md](firmware/README.md).
- **[v0.3.0 — minimal root build](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.3.0)**: stock vendor firmware with a single
  patch (the SoC stays awake) plus the control channel and `reboot.sh`; the
  smallest starting point if you only want root on your own device.
- **[v0.2.0 — first working control channel](https://github.com/brute1606/xiaomi-doorbell-3s/releases/tag/v0.2.0)**: same patch plus OTA,
  service mode and log helpers.

Only the rootfs region is published; your own dump is required for flashing
(see [docs/12-install-release.md](docs/12-install-release.md)).

## Status

Working today: the device runs **without the vendor application**. A small
static daemon receives button/PIR/tamper events, rings the chime, reproduces
the vendor's autonomous sleep sequence, and publishes everything to MQTT with
Home Assistant discovery. Video is served by the device over RTSP (`/main`,
`/sub`, `/detect`); a low-latency WebRTC live view can be built on top of a
go2rtc restream. The device clock is synchronised over SNTP for the on-screen
timestamp and recordings. A button press also plays the built-in chime
locally, and a 40-second MQTT receive watchdog reconnects a half-open session.
A/B OTA, UART console and service mode are available; both slots can hold the
same image for a rollback target. See
[docs/14-vendor-app-replacement.md](docs/14-vendor-app-replacement.md),
[docs/17-video-rtsp.md](docs/17-video-rtsp.md),
[docs/18-changelog-2026-11.md](docs/18-changelog-2026-11.md) and
[docs/19-changelog-2026-12.md](docs/19-changelog-2026-12.md).

## What's new in November 2026

- **Event delivery hardened.** The local JSON bus between the daemon and the
  media/control agent has a single downstream slot; the daemon now re-arms it
  periodically, reopens the event socket automatically and restarts itself
  after repeated idle periods. Button notifications are delivered
  continuously, including after network hiccups.
- **Time synchronisation.** The daemon sets the clock over SNTP at boot and
  every 30 minutes, so the burned-in timestamp and recordings are correct.
- **First-run provisioning over USB.** When no Wi-Fi configuration exists, the
  device exposes a USB Ethernet gadget with a minimal web page for Wi-Fi and
  MQTT settings; no vendor cloud or app is involved. With a configuration
  present, the same port offers a serial console shell instead.
- **USB gadget on/off from MQTT** (Home Assistant switch): the serial console
  can be enabled and disabled remotely.
- **Day/night mode.** The daemon now switches the image signal processor to
  its night mode together with the IR-cut filter, so IR illumination produces
  a clean monochrome picture instead of a magenta-tinted colour image.


## What's new in December 2026

- **Local chime on button press.** The doorbell plays the built-in ring tone
  itself through the audio output, rate-limited to one chime per 2 seconds; it
  works without MQTT or the network.
- **MQTT receive watchdog.** If no packet (including keep-alive replies)
  arrives from the broker for 40 seconds, the daemon drops the stale session
  and reconnects.
- **Live battery telemetry.** Battery level and charging state are polled once
  a minute and re-published on every MQTT (re)connect; `charging` is derived
  from the level trend.
- **Day/night over MQTT.** New retained state `doorbell3s/daynight` and
  command `doorbell3s/daynight/set` (`day` / `night`), exposed as a Home
  Assistant select entity.
- **Link watchdog and log rotation fixes.** Wi-Fi down for 4 minutes triggers
  a reconnect, 10 minutes resets the SoC through the hardware watchdog; the
  daemon log is trimmed and re-created correctly after 400 KB.

## What is published (and what is not)

Only the **rootfs region** (5 177 344 bytes) is published as firmware: it is
generic system software and contains no network credentials, serial numbers or
calibration data.

**Never share full 16 MiB dumps or full images.** They contain the `tag`
partition (serial number, DID, Wi-Fi data, cloud keys and per-device sensor
calibration) and the `config` partition (logs and cached settings). Build images
from **your own** dump with `tools/build-image.sh` so your device data stays with
you.

## License

MIT — see [LICENSE](LICENSE). This project is not affiliated with Xiaomi;
all trademarks belong to their owners.
