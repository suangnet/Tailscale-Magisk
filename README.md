# Tailscale Daemon for Magisk

![Magisk](https://img.shields.io/badge/Magisk-Module-green) ![Tailscale](https://img.shields.io/badge/Tailscale-v1.98.8-blue) [![GitHub release](https://img.shields.io/github/v/release/suangnet/Tailscale-Magisk?style=flat&color=blue&label=Release)](https://github.com/suangnet/Tailscale-Magisk/releases/latest)

A standalone Tailscale daemon module for rooted Android devices, powered by Magisk.
It runs `tailscaled` as a system service at boot, without the Tailscale Android app.

Current module version: **v1.4.4**, with Tailscale **v1.98.8** binaries.

## Features

- **Architecture Support:** ARM (32-bit) and ARM64 (64-bit). x86 and x64 are not supported.
- **Auto-Start:** Starts automatically after boot through a global service script in `/data/adb/service.d/`.
- **Data Preserved on Update:** Installing a newer module version keeps the existing `var/` directory, including the Tailscale state.
- **CLI Included:** A `tailscale` command is placed in `system/bin` and is already pointed at the daemon socket.
- **Local Proxies:** The daemon listens on SOCKS5 `localhost:1055` and an outbound HTTP proxy at `localhost:3838`.
- **Service Control:** Start, stop, restart, status, login, and version commands through `ts_run`. Status shows PID, Tailscale IPv4 address, RAM usage, and uptime.
- **Magisk OTA Updates:** The module checks for updates through `update.json`.

## Requirements

- Rooted Android device
- **Magisk** installed
- **BusyBox** available to the root shell (Magisk, KernelSU, APatch, and system BusyBox paths are detected)

## Installation

1. Download [`tailscale-magisk-v1.4.4.zip`](https://github.com/suangnet/Tailscale-Magisk/releases/download/v1.4.4/tailscale-magisk-v1.4.4.zip).
2. Open **Magisk**.
3. Go to the **Modules** tab.
4. Tap **"Install from storage"** and select the zip file.
5. Reboot your device.

The daemon starts automatically after boot. On first use, log in from a root terminal:

```bash
/data/adb/modules/tailscale/bin/ts_run login
```

Follow the login URL shown in the terminal to add the device to your tailnet.

## Manual Usage (Terminal)

Control the daemon manually using `su` via Terminal (Termux/ADB):

**Check Status (PID, IP, RAM, uptime):**

```bash
/data/adb/modules/tailscale/bin/ts_run status
```

**Start Daemon:**

```bash
/data/adb/modules/tailscale/bin/ts_run start
```

**Stop Daemon:**

```bash
/data/adb/modules/tailscale/bin/ts_run stop
```

**Restart Daemon:**

```bash
/data/adb/modules/tailscale/bin/ts_run restart
```

**Show Version:**

```bash
/data/adb/modules/tailscale/bin/ts_run version
```

The regular Tailscale CLI also works directly, for example:

```bash
tailscale status
tailscale ip -4
```

## Configuration & Paths

After installation, the module resides in `/data/adb/modules/tailscale/`.

| Item | Path |
| :--- | :--- |
| **Daemon State** | `/data/adb/modules/tailscale/var/state/` |
| **Socket & PID** | `/data/adb/modules/tailscale/var/run/` |
| **Log File** | `/data/adb/modules/tailscale/var/log/tailscale.log` |
| **Binary & Scripts** | `/data/adb/modules/tailscale/bin/` |
| **Boot Service** | `/data/adb/service.d/tailscale_service.sh` |

The daemon runs with `--tun=tailscale0` and `--port=41641`. A `Taildrop` folder is created at `/sdcard/Download/Taildrop` when the service starts.

## Notes

- On start, the script disables IPv6 through `sysctl` (`net.ipv6.conf.all.disable_ipv6=1`) to prevent IPv6 hotspot leaks on kernels without `IP6_NF_NAT`. Keep this in mind if your setup depends on IPv6.
- The daemon runs with `TS_DEBUG_FIREWALL_MODE=nop`, which avoids stuck routing on some Android kernels.
- Uninstalling the module also removes the boot service script from `/data/adb/service.d/`.

## Changelog

See [changelog.md](changelog.md) for the version history.

## Support

- Telegram: [t.me/suangnet](https://t.me/suangnet)

## License

The Tailscale binaries are subject to the upstream Tailscale license. The license for the module scripts is not stated yet.
