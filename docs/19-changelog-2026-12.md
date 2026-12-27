# Changelog — December 2026

This page summarises the changes shipped in firmware **v0.7.0**. The November
part of the list (reliable event delivery, SNTP, first-run USB provisioning,
USB gadget switch, day/night ISP mode) is described in
[docs/18-changelog-2026-11.md](18-changelog-2026-11.md). Firmware images are
published as GitHub Releases assets; only the rootfs region is shared (see
[README](../README.md)).

## Local chime on button press

The doorbell now plays the built-in ring tone itself when the button is
pressed. The daemon decodes the G.711 A-law ring sample that is already on the
device and sends it to the audio output in small PCM chunks (about 2 seconds
of audio). The chime is rate-limited to one playback per 2 seconds and does not
depend on MQTT, the broker or the network.

A `dctl bell` test command is available on the device console, and the daemon
log shows `BELL local rc=0` after a successful playback.

## MQTT receive watchdog

A half-open TCP connection to the broker can look connected while nothing is
received; commands are not delivered and state does not update. The daemon now
records the time of every received packet (including keep-alive replies) and,
if no packet has arrived for 40 seconds while connected, logs
`MQTT rx timeout` and reconnects. The broker then sees a fresh client session
and the retained states are re-published.

## Reliable event delivery

The daemon's registration on the local JSON-RPC bus is re-armed every
30 seconds, the event socket is reopened automatically if it was closed, and
the daemon restarts itself after three consecutive idle periods without
downstream traffic (90 seconds). The bus has a single downstream slot that can
be taken over by another client (for example the media server after a
reconnect), so this keeps button, PIR and tamper events flowing after network
hiccups. See [docs/18-changelog-2026-11.md](18-changelog-2026-11.md) for the
original analysis.

## Clock synchronisation (SNTP)

The device has no battery-backed real-time clock. At boot and every
30 minutes the daemon sends a minimal SNTP request (UDP port 123) to the
gateway taken from `/etc/net.env` (`STATIC_GW`) and sets the system clock, so
the burned-in timestamp and recordings carry the correct date and time. The
released region ships with a documentation placeholder (`192.0.2.1`); set
`STATIC_GW` to your gateway to enable time sync.

## Battery telemetry

The control firmware reports the battery level and charge state only when
queried. The daemon now polls both once a minute and publishes
`doorbell3s/battery` (`{"level":N,"charging":0|1}`) when the values change.
The raw charge flag is unreliable while charging, so `charging` is derived from
the level trend over the last 15 minutes: a sustained increase means charging.
The current battery state is re-published on every MQTT (re)connect, so a
stale retained value does not survive a reboot or an offline period.

## Day/night control over MQTT

Day/night mode switches not only the IR-cut filter but also the image signal
processor running mode; without the ISP step, IR illumination produces a
magenta-tinted colour image. The daemon sends the ISP running mode before
moving the filter.

New retained state `doorbell3s/daynight` (`{"mode":"day"|"night"}`) and
command topic `doorbell3s/daynight/set` (`day` / `night`) are exposed as a
Home Assistant select entity through MQTT discovery. The state is also
re-published on connect.

## Link watchdog and log rotation

- The daemon writes a heartbeat to `/config/hb.log` every 10 seconds
  (`uptime link=up|down`). If the Wi-Fi link stays down for more than
  4 minutes it asks the module to reconnect; after 10 minutes it resets the
  SoC through the hardware watchdog. Watchdog messages are throttled to one
  line per minute.
- The daemon log is trimmed correctly after it grows beyond 400 KB. Previously
  the file could disappear from its path after trimming; now the log is
  closed, removed and re-created on the next line, and the host-side log stream
  resets its read offset when the file shrinks.

## MQTT entities added after v0.6.0

| Entity | Topic | Notes |
|---|---|---|
| select `day/night` | `doorbell3s/daynight` + `/set` | `day` / `night`; ISP running mode + IR-cut |
| switch `usbgadget` | `doorbell3s/usbgadget` + `/set` | enables/disables the USB serial console shell |
| binary sensor `charging` | `doorbell3s/battery` (`charging`) | derived from the level trend |
| sensor `battery` | `doorbell3s/battery` (`level`) | polled once a minute, re-published on connect |

## Notes

- Low-power sleep is disabled by default in this release (the init script
  sets `/config/no_sleep`); the device stays reachable while powered. The
  sleep switch is still present for experiments.
- `/etc/net.env` in the released region uses documentation addresses
  (`192.0.2.x`); set `HUB` and `STATIC_GW` there if you want the optional
  control channel and time sync.
- The released image is built from the same source tree as the tested device
  firmware (version string `v0.7.0`), with private addresses replaced by
  documentation ones.
