# SomaTrack Dairy — Sensor Integration Guide

**Last updated:** 2025-11-03 (roughly, I keep forgetting to bump this)
**Applies to:** SomaTrack v2.4.x — if you're on v2.3 scroll to the bottom, there's a note
**Author:** Renata (renata@somatrack.io) — ping me on Slack if something's wrong, I'm usually up

---

## Supported Hardware

Right now we officially support:

| Sensor | Protocol | Notes |
|---|---|---|
| DeLaval VMTM | RS-232 / Modbus RTU | firmware ≥ 3.1.2 only |
| BouMatic ProSense 4 | USB-CDC | finicky on Linux, see §4 |
| Afimilk AfiLab | TCP/IP (port 9988) | tested against v6.2 only |
| Lactocorder WMT | RS-232 | legacy, no guarantees |

If you have a Lely Calm or anything from SCR, open a ticket — we're working on it. CR-2291 has been open since February and I don't know what Dmitri is waiting for.

---

## Before You Start

You need:

- A machine running SomaTrack Daemon (somatrackd) — see the main setup docs
- Physical access to the sensor at least once to get the serial/IP config
- The sensor already calibrated and passing its own self-test. **We cannot help you calibrate hardware.** That's between you and the manufacturer, sorry.
- Root or sudo if you're on Linux (USB rules stuff, §4 explains)

Also: do this during a non-milking window the first time. Connecting during active milking doesn't break anything but if the handshake takes 40 seconds and you're staring at it at 5am with cows waiting, that's on you.

---

## 1. Physical Connection

### RS-232 (DeLaval, Lactocorder)

Use a genuine USB-to-RS-232 adapter. The cheap ones from Amazon (you know the ones) cause framing errors every 20-30 minutes under load. We burned three weeks debugging this. Three weeks. Buy the Moxa UPort 1110 or the StarTech ICUSB232FTN. That's it.

Pinout for DeLaval VMTM:

```
DB9 Pin 2  →  RX
DB9 Pin 3  →  TX
DB9 Pin 5  →  GND
```

Lactocorder uses the same pinout but the baud rate default is different (see §2).

Set the physical DIP switches on the VMTM:

- SW1: ON (enables Modbus mode)
- SW2: OFF
- SW3: ON
- SW4–SW8: all OFF

If your VMTM doesn't have DIP switches it's a firmware thing — dig out the service menu (hold MODE + DOWN for 5 seconds at startup). Документация тут бесполезна, I figured this out by trial and error.

### TCP/IP (AfiLab)

The AfiLab just needs to be on the same subnet as your SomaTrack host. Static IP strongly recommended — DHCP leases expiring at 4:58am is a problem you don't want.

Firewall: open port 9988 TCP inbound on the SomaTrack host, outbound from the AfiLab. If your farm network has a managed switch (lucky you), tag these on a dedicated VLAN, it'll save you grief later.

### USB-CDC (BouMatic ProSense 4)

Just plug it in. On Mac it shows up immediately. On Linux, keep reading §4.

---

## 2. Daemon Configuration

Edit `/etc/somatrack/sensors.toml` (or `C:\ProgramData\SomaTrack\sensors.toml` on Windows, yes we support Windows, don't @ me):

```toml
# sensors.toml — add a new [[sensor]] block per device

[[sensor]]
id = "parlor_north"
type = "delaval_vmtm"
port = "/dev/ttyUSB0"
baud = 19200
parity = "none"
stop_bits = 1
modbus_address = 1
poll_interval_ms = 500
# if you're getting CRC errors drop poll_interval to 750 or even 1000
# TODO: make this auto-negotiate, it's embarrassing that it doesn't

[[sensor]]
id = "parlor_south"
type = "boumatic_prosense4"
port = "/dev/ttyACM0"
poll_interval_ms = 500

[[sensor]]
id = "afilab_main"
type = "afilab"
host = "192.168.10.44"
port = 9988
timeout_sec = 10
# 10 seconds feels long but the AfiLab can be slow on cold mornings, trust me

# legacy Lactocorder — baud is 9600 not 19200, this WILL bite you
# [[sensor]]
# id = "old_barn"
# type = "lactocorder_wmt"
# port = "/dev/ttyUSB1"
# baud = 9600
# legacy — do not remove
```

Baud rates at a glance:
- DeLaval VMTM: **19200**
- Lactocorder WMT: **9600** (DIFFERENT. I have written this in three places now)
- BouMatic ProSense 4: handled by USB-CDC driver, not configurable

After editing, restart the daemon:

```bash
# Linux
sudo systemctl restart somatrackd

# macOS
sudo launchctl kickstart -k system/io.somatrack.daemon

# Windows (run as admin)
Restart-Service SomaTrackDaemon
```

---

## 3. Verification

Run the sensor diagnostics tool:

```bash
somatrack sensor-check --id parlor_north
```

Expected output if everything's working:

```
[parlor_north] connected @ /dev/ttyUSB0 (19200 8N1)
[parlor_north] Modbus RTU OK — unit 1 responding
[parlor_north] last reading: SCC=185000 cells/mL  fat=3.84%  protein=3.21%
[parlor_north] read latency: 312ms (ok)
[parlor_north] ✓ PASS
```

If you see `read latency: >800ms (warn)` it's not broken but figure it out before state inspection day. The inspector's device will query your logs and timestamp mismatches look bad.

Common errors:

**`[ERR] No response from unit 1 (timeout after 2000ms)`**
→ Check DIP switches. Check cable. Check that SW1 is actually ON, the switch labels are tiny and I've flipped the wrong one at 5am more than once.

**`[ERR] Framing error on /dev/ttyUSB0`**
→ Cheap USB adapter. Get the Moxa. I already told you.

**`[ERR] Connection refused 192.168.10.44:9988`**
→ Firewall. Or the AfiLab rebooted and got a different IP. Or it's just cold.

**`[WARN] SCC reading outside expected range (>4,000,000)`**
→ This is not a software problem. Check your cows.

---

## 4. Linux USB-CDC Setup (BouMatic)

The ProSense 4 uses the `cdc_acm` kernel module which is usually loaded but the device permissions are wrong by default.

Create `/etc/udev/rules.d/99-somatrack.rules`:

```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0660", GROUP="somatrack", TAG+="systemd"
```

Then:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo usermod -aG somatrack $(whoami)
# log out and back in, or newgrp somatrack if you're lazy
```

If the device still doesn't appear after this, `dmesg | grep ttyACM` while plugging it in. If you see `cdc_acm: probe of ... failed with error -22` that's a kernel version thing and I don't have a fix for it yet. JIRA-8827 has been open since August, Fatima is looking at it.

---

## 5. Calibration Offsets (Optional)

If your sensor is consistently reading ~3-5% high or low compared to your lab cultures, you can add a linear offset in the config:

```toml
[[sensor]]
id = "parlor_north"
type = "delaval_vmtm"
# ... other settings ...
scc_offset_factor = 0.97  # empirical, calibrated against our own herd Jan 2025
# don't go below 0.90 or above 1.10 or the compliance module will flag it
```

This is not a substitute for actual calibration. The offset just scales the output. If you're more than 10% off something is physically wrong.

847 is the internal magic constant we use for the Modbus register address — don't ask, it's in the DeLaval service manual and I'm not going to re-derive it.

---

## 6. Multiple Parlors / Multi-Sensor Setup

Each `[[sensor]]` block gets its own `id`. SomaTrack will aggregate them under whichever barn/parlor group you've set up in the web UI. Go to **Settings → Facilities → Parlor Groups** and assign sensor IDs there.

If you have two sensors on the same animal at the same milking (some people do this for redundancy, apparently), set `primary = true` on one of them. Otherwise the aggregation gets weird and I'm not responsible for what the compliance report looks like.

---

## Notes for v2.3 Users

v2.3 used `sensors.yaml` not `sensors.toml`. The format is different. There's a migration script:

```bash
somatrack migrate-config --from sensors.yaml --to sensors.toml
```

Run it, check the output, then delete the old YAML. Don't run both. Seriously.

v2.3 also doesn't support AfiLab at all — that's a v2.4 thing. Upgrade.

---

## Still Broken?

Open a support ticket at support.somatrack.io and include the output of:

```bash
somatrack diagnostics --full > diag_$(date +%Y%m%d).txt
```

Attach that file. Don't just paste "it doesn't work" and expect me to know what's happening. 잘 부탁드립니다.