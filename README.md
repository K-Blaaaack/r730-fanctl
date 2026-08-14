**[English](README-EN.md) | 中文**

# fanctl — Dell PowerEdge R730 IPMI 风扇控制脚本

基于 `ipmitool` / IPMI `raw` 命令的 R730 手动风扇控制脚本。

> 适用于 Dell PowerEdge R730 系列（iDRAC8）。通过 IPMI Over LAN（`lanplus`）直接给 iDRAC 下发 OEM raw 指令，接管/恢复风扇转速。

## 功能

- 百分比调速：输入 `1-100`，自动转换为十六进制字节
- 中英双语：根据 `$LANG` 自动检测，运行时可 `lang zh|en` 切换
- 安全兜底：`Ctrl+C` / 退出时自动恢复 iDRAC 自动散热模式，防止过热
- 两种模式：交互式命令行 / 单命令一键调用（适合脚本、cron、开机自启）
- 连接自检：启动先测试 IPMI 连通性，失败即退出

## 安装

依赖 `ipmitool`：

```bash
# Arch
sudo pacman -S ipmitool
# Debian / Ubuntu
sudo apt install ipmitool
```

下载脚本并赋予执行权限：

```bash
git clone https://github.com/K-Blaaaack/r730-fanctl.git
cd r730-fanctl
chmod +x fanctl.sh
```

## 配置

编辑 `fanctl.sh` 顶部的连接参数：

```bash
IP="192.168.31.92"   # iDRAC 的 IP
USER="root"          # 默认 root
PASS="calvin"        # Dell 出厂默认密码，请务必修改
```

> **安全提醒**：`calvin` 是 Dell 出厂默认密码。未修改时，局域网内任何机器都能通过 IPMI 控制你的风扇甚至远程开关机，请务必先改密。

## 使用

### 交互模式

```bash
./fanctl.sh
```

进入 `fanctl>` 提示符：

| 输入 | 功能 |
|---|---|
| `1-100` | 设置风扇转速百分比 |
| `auto` | 恢复自动控制后重新进入手动 |
| `status` | 显示当前连接配置 |
| `lang zh|en` | 切换语言 |
| `exit` / `quit` / `q` | 退出（自动恢复自动模式） |
| `Ctrl+C` | 恢复自动模式并退出 |

### 单命令模式

```bash
./fanctl.sh 35        # 一键调到 35%
./fanctl.sh auto      # 恢复自动控制
./fanctl.sh status    # 查看状态
./fanctl.sh help      # 查看帮助
```

适合开机降噪等场景，例如：

```bash
# 开机自启 / systemd 或 rc.local 中调用
/path/to/fanctl.sh 25
```

## 原理

iDRAC 通过 IPMI Over LAN 暴露 OEM `raw` 命令，核心三条：

| 用途 | raw 命令 |
|---|---|
| 切换手动模式 | `raw 0x30 0x30 0x01 0x00` |
| 恢复自动模式 | `raw 0x30 0x30 0x01 0x01` |
| 设置转速 | `raw 0x30 0x30 0x02 0xff 0xXX` |

其中 `0xXX` 为十六进制的转速百分比（`0x00`-`0x64` 对应 0-100%）。

脚本关键设计：

- `pct2hex()`：十进制百分比 → 两位十六进制（`35` → `0x23`）
- `set_speed()`：校验范围 1-100，防止设为 0 或超 100%
- `trap toggle_manual_trap SIGINT SIGTERM`：中断时先恢复自动模式再退出，避免手动模式下无人接管导致过热

## 注意事项

- **风险自担**：手动模式取消了温控保护，转速设太低可能引发过热。建议设合理下限并关注温度。
- `raw` 命令属厂商私有 OEM 指令，不同代际/型号可能不兼容，本脚本针对 R730（iDRAC8）验证。
- 脚本启动时会自动切到手动模式，退出/中断时保证恢复自动。

## License

MIT
