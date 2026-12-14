<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# SecuBox-DEB

**Debian 安全设备** | [English](Home) | [Français](Home-FR)

SecuBox 是一个完整的安全设备解决方案，基于 Debian 13 trixie（amd64 与 ARM64），提供多种服务配置（minimal、mobile、lite、isp、full…），当前版本 **v3.0.0-beta.4**，专为 GlobalScale ARM64 开发板（MOCHAbin、ESPRESSObin、Raspberry Pi）和 x86_64 系统设计。现在包含 约 **190 个软件包**和 **2000+ 个 API 端点**。

---

## 快速开始

### VirtualBox — 一条命令，无需克隆 ⭐

在 VirtualBox 中试用 beta 4：脚本下载最新发布的镜像，校验 SHA256，创建并启动虚拟机。

```bash
# Linux, macOS Intel
curl -fsSLO https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.sh
bash secubox-vbox.sh test
```

```powershell
# Windows
Invoke-WebRequest https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.ps1 -OutFile secubox-vbox.ps1
powershell -ExecutionPolicy Bypass -File .\secubox-vbox.ps1 test
```

然后打开 `https://127.0.0.1:9443`，账号 `admin` / `secubox`（首次登录时修改）。用 `install` 代替 `test` 启动安装程序。详见 [[Essayer-dans-VirtualBox]]。

### Live USB（硬件）

在物理硬件上直接从 USB 启动：

```bash
# 下载
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-trixie.img.gz

# 写入 USB 驱动器（将 /dev/sdX 替换为您的设备）
zcat secubox-live-amd64-trixie.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
sync
```

完整指南请参阅 [[Live-USB-ZH]]。

---

### APT 安装（现有 Debian）

```bash
# 添加仓库并安装
curl -fsSL https://apt.secubox.in/install.sh | sudo bash
sudo apt install secubox-full   # 或 secubox-lite
```

详细说明请参阅 [[Installation-ZH]]。

---

## VM 创建脚本选项

`create-secubox-vm.sh` 脚本支持：

```bash
./create-secubox-vm.sh [选项] <image.vdi|image.img>

选项:
    --download        自动下载最新镜像
    --name 名称       VM 名称（默认：SecuBox-Live）
    --memory MB       内存大小（默认：4096）
    --cpus N          CPU 数量（默认：2）
    --ssh-port 端口   SSH 端口（默认：2222）
    --https-port 端口 HTTPS 端口（默认：9443）
    --headless        无界面模式启动
    --no-start        创建 VM 但不启动
```

**示例：**

```bash
# 下载并创建无界面 VM
./create-secubox-vm.sh --download --headless

# 自定义配置
./create-secubox-vm.sh secubox.vdi --name "SecuBox-Dev" --memory 8192 --cpus 4

# 不同端口（如果默认端口已被使用）
./create-secubox-vm.sh secubox.vdi --ssh-port 2223 --https-port 9444
```

---

## 功能特性

| 类别 | 模块 | 数量 |
|------|------|------|
| **网络** | WireGuard、HAProxy、DPI、QoS、网络模式、Interceptor | 12 |
| **SOC** | Fleet 监控、告警关联、威胁地图、控制台 TUI | 6 |
| **监控** | Metrics、Threats | 6 |
| **应用** | Ollama、Jellyfin、HomeAssistant、Matrix、Jitsi、PeerTube | 21 |
| **系统工具** | Glances、MQTT、TURN、Vault、Cloner、VM | 22 |
| **邮件和 DNS** | Postfix/Dovecot、Webmail、DNS Provider | 9 |

**总计：93 个软件包**

---

## 支持的硬件

| 开发板 | SoC | 配置 | 用途 |
|--------|-----|------|------|
| MOCHAbin | Armada 7040 | Full | 企业网关 |
| ESPRESSObin v7 2 GB（无 eMMC） | Armada 3720 | Lite | 家庭/中小企业路由器 |
| ESPRESSObin Ultra | Armada 3720 | Lite+ | 带 Wi-Fi 的家庭网关 |
| Raspberry Pi 4 / 400 | BCM2711 | Minimal, Mobile, Lite | 信息亭、网状节点 |
| Raspberry Pi 4/5 | BCM2711/2712 | Lite/Full | 创客项目 |
| VM x86_64 | 任意 | Full | 测试/开发 |

---

## 文档

- [[Live-USB-VirtualBox]] - **VirtualBox 快速入门** ⭐
- [[Live-USB-ZH]] - USB 启动盘指南
- [[Installation-ZH]] - 完整安装
- [[模块|MODULES-ZH]] - 所有 93 个模块
- [[API-Reference-ZH]] - REST API（2000+ 端点）
- [[Troubleshooting-ZH]] - 常见问题

---

## 默认凭据

| 服务 | 用户名 | 密码 |
|------|--------|------|
| Web 界面 | admin | secubox |
| SSH | root | secubox |

---

## 链接

- [GitHub 仓库](https://github.com/CyberMind-FR/secubox-deb)
- [发布版本](https://github.com/CyberMind-FR/secubox-deb/releases)
- [问题反馈](https://github.com/CyberMind-FR/secubox-deb/issues)
- [CyberMind](https://cybermind.fr)

---

## 许可证

**CMSD-1.0**（CyberMind 源码公开许可证）— 源码可读，权利保留。

| ✅ 允许 | ❌ 禁止 |
|--------|--------|
| 阅读和研究代码 | 生产环境使用 |
| 编译用于测试/审计 | 重新分发或创建衍生作品 |
| 发布安全研究成果 | 集成到其他产品 |
| 学术/新闻引用 | 作为 SaaS 提供 |

**ANSSI CSPN Ready**：授权认可实验室（CESTI、CC 等效）无需事先授权即可进行审计。

参见 [LICENCE-CMSD-1.0.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENCE-CMSD-1.0.md)（法语，权威版本）或 [LICENSE-CMSD-1.0.en.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENSE-CMSD-1.0.en.md)（英语）。

---

*© 2024-2026 [CyberMind](https://cybermind.fr) · Gérald Kerma · 法国萨瓦省*
