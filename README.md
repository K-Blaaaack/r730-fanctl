**English | [中文](README.zh-CN.md)**

# fanctl — Dell PowerEdge R730 IPMI Fan Control Script

A manual fan control script for the PowerEdge R730 (iDRAC8), driven by `ipmitool` and IPMI `raw` commands.

> Sends vendor OEM `raw` commands to iDRAC over IPMI Over LAN (`lanplus`) to take over / restore fan speed control.

## Features

- **Percentage speed control**: input `1-100`, automatically converted to a hex byte
- **Bilingual output**: auto-detects language from `$LANG`, switchable at runtime with `lang zh|en`
- **Safety net**: `Ctrl+C` / normal exit always restores iDRAC automatic cooling, preventing overheating
- **Two modes**: interactive prompt, or single-command invocation (great for scripts, cron, boot)
- **Connection self-check**: tests IPMI connectivity on startup and aborts on failure

## Install

Requires `ipmitool`:

```bash
# Arch
sudo pacman -S ipmitool
# Debian / Ubuntu
sudo apt install ipmitool
```

Clone and make it executable:

```bash
git clone https://github.com/K-Blaaaack/r730-fanctl.git
cd r730-fanctl
chmod +x fanctl.sh
```

## Configuration

Edit the connection parameters at the top of `fanctl.sh`:

```bash
IP="192.168.31.92"   # iDRAC IP address
USER="root"          # default: root
PASS="calvin"        # Dell factory default password — change it!
```

> **Security note**: `calvin` is Dell's factory default password. If unchanged, any machine on your LAN can control the fans (or even remotely power the server on/off) via IPMI. Change it first.

## Usage

### Interactive mode

```bash
./fanctl.sh
```

At the `fanctl>` prompt:

| Input | Action |
|---|---|
| `1-100` | Set fan speed percentage |
| `auto` | Restore auto control, then re-enter manual mode |
| `status` | Show current connection settings |
| `lang zh|en` | Switch language |
| `exit` / `quit` / `q` | Exit (auto mode restored) |
| `Ctrl+C` | Restore auto mode and exit |

### Single-command mode

```bash
./fanctl.sh 35        # set speed to 35% in one shot
./fanctl.sh auto      # restore automatic control
./fanctl.sh status    # show status
./fanctl.sh help      # show help
```

Ideal for boot-time silencing, e.g.:

```bash
# systemd unit / rc.local
/path/to/fanctl.sh 25
```

## How it works

iDRAC exposes OEM `raw` commands over IPMI Over LAN. The three core commands:

| Purpose | raw command |
|---|---|
| Manual mode | `raw 0x30 0x30 0x01 0x00` |
| Auto mode | `raw 0x30 0x30 0x01 0x01` |
| Set speed | `raw 0x30 0x30 0x02 0xff 0xXX` |

`0xXX` is the speed percentage in hex (`0x00`–`0x64` maps to 0–100%).

Key design points:

- `pct2hex()`: decimal percentage → two-digit hex (`35` → `0x23`)
- `set_speed()`: validates range 1–100, preventing 0% or over-100% settings
- `trap toggle_manual_trap SIGINT SIGTERM`: restores auto mode before exiting on interruption, so fans are never left unmanaged

## Caveats

- **Use at your own risk**: manual mode disables thermal protection. Setting the speed too low may cause overheating. Keep a sensible floor and monitor temperatures.
- The `raw` commands are vendor OEM instructions; behavior may differ across generations/models. This script is verified on R730 (iDRAC8).
- The script switches to manual mode on startup and guarantees auto mode is restored on exit / interrupt.

## License

MIT
