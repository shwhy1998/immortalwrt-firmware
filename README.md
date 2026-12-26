# OpenWrt x86_64 UEFI 固件

[下载最新固件](https://github.com/shwhy1998/openwrt-firmware/releases/latest) · [构建记录](https://github.com/shwhy1998/openwrt-firmware/actions/workflows/firmware.yml) · [构建脚本](.github/workflows/firmware.yml)

面向 x86_64 软路由和 VMware 虚拟机的非官方 OpenWrt 稳定版镜像。使用官方 ImageBuilder，提供简体中文 LuCI、VMware 工具、动态域名和证书管理。

| 启动方式 | 磁盘镜像 | 根分区与文件系统 | 软件源 |
| --- | --- | --- | --- |
| UEFI | `ext4-combined-efi.img.gz` | 2560 MiB · ext4 | 构建用官方源，系统用中科大源 |

> **首次启动未预置 root 密码。** 请先断开外网，在隔离的管理网络中通过 LuCI 或本地控制台的 `passwd` 设置密码。确认网卡分配、防火墙和管理权限后再接入实际网络。

## 安装

1. 在 [Releases](https://github.com/shwhy1998/openwrt-firmware/releases) 选择 `openwrt-<版本号>`，下载同一版本的 `.img.gz` 和 `SHA256SUMS`。
2. 在下载目录运行 `sha256sum -c SHA256SUMS`。Windows PowerShell 可用 `Get-FileHash .\*.img.gz -Algorithm SHA256` 与校验文件对照。
3. 备份目标磁盘，解压取得 `.img` 后写入目标磁盘并以 UEFI 启动。虚拟机可将原始镜像转换成虚拟磁盘格式后挂载。写盘会覆盖磁盘上的数据。
4. 全新安装默认从 LAN 访问 [LuCI](https://192.168.1.1/)。从 ImmortalWrt 迁移建议全新安装，按需迁移配置。

## 本地化

- 全新安装后，LuCI 默认使用简体中文，包含基础界面、防火墙、软件包管理器及下表所列 LuCI 应用的翻译。
- 构建时直接写入 `/etc/config/luci` 的语言选项和 `/bin/config_generate` 的系统默认值。OpenWrt 按原生流程生成上海时区（Asia/Shanghai，UTC+8）和校时服务器（`ntp.aliyun.com`、`ntp.tencent.com`、`cn.pool.ntp.org`），无需额外的首启本地化脚本。保留旧配置升级时，已有设置可能继续生效。
- ImageBuilder 和构建用软件包均取自 OpenWrt 官方源。成品的 `/etc/apk/repositories.d/distfeeds.list` 使用[中科大 OpenWrt 镜像](https://mirrors.ustc.edu.cn/help/openwrt.html)，保留上游版本、架构、内核 ABI 路径和签名校验。

## 预装软件

| 用途 | 软件包 |
|---|---|
| HTTPS 与证书 | `apk-openssl`、`luci-ssl-openssl`（含 `libustream-openssl`）、`ca-bundle`、`ca-certificates` |
| DNS 与 DHCP | `dnsmasq-full` 替代 `dnsmasq` |
| VMware 与网络 | `open-vm-tools`、`kmod-vmxnet3`、`kmod-tun`、`kmod-nft-tproxy`、`kmod-nft-socket` |
| 动态域名与证书 | `luci-app-ddns`、`ddns-scripts-dnspod-v3`、`luci-app-acme`、`acme-acmesh-dnsapi` |
| 网络服务 | `luci-app-upnp`、`luci-app-banip` |
| 远程管理 | `openssh-server` 替代 Dropbear，另含 `openssh-sftp-server`、`luci-app-ttyd`、`luci-app-uhttpd` |
| 诊断 | `curl`、`jq`、`tcpdump`、`conntrack`、`bind-host` |

预装服务不含个人 SSH 公钥、拨号账号、域名凭证或证书。请按需配置各项服务。

## 构建和更新

- 每天北京时间 02:17 检查 OpenWrt 稳定版，从 25.12.7 起跟踪。已有完整发布时跳过构建。推送工作流到 `main` 也会触发检查。
- 手动运行时，勾选 `rebuild` 仅构建验证，勾选 `stage_replacement` 为已发布版本生成替换草稿。两者同时勾选时仅验证。非 `main` 分支仅验证。
- 官方 ImageBuilder 压缩包按版本缓存，使用前核对 SHA256。APK 按版本与预装清单缓存，同版本可复用已有包，每次重新获取软件源索引。
- 构建后检查软件包清单、主备 GPT、EFI、ext4 容量、中文翻译、软件源与 root 密码字段。压缩后验证 gzip 完整性，并提供 SHA256 校验文件。
- 定时清理保留最近三个 OpenWrt 正式版本，旧版 ImmortalWrt 发布不参与清理。

## 源码与许可

本仓库构建脚本采用 [GPL-2.0-only](LICENSE)。镜像内各组件按各自许可证分发。对应版本可查阅 [OpenWrt 源码](https://github.com/openwrt/openwrt)、[LuCI](https://github.com/openwrt/luci)、[Packages](https://github.com/openwrt/packages)、[官方发布目录](https://downloads.openwrt.org/releases/) 和 [上游源码归档](https://sources.openwrt.org/)。早期构建使用 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)。

本项目由个人维护，与 OpenWrt、ImmortalWrt 官方团队无隶属关系。刷写前请备份配置和磁盘，并准备可用的恢复方式。
