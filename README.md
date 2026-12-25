# ImmortalWrt Firmware

基于 [ImmortalWrt 官方 ImageBuilder](https://downloads.immortalwrt.org/releases/) 构建的 x86_64 固件，适用于 UEFI 启动的软路由和虚拟机。镜像采用 ext4，根分区为 2.5 GiB（2560 MiB）。

## 下载和使用

在 [Releases](https://github.com/shwhy1998/immortalwrt-firmware/releases) 下载 `ext4-combined-efi.img.gz`，并通过同页的 `SHA256SUMS` 校验。

- **全新安装**可解压得到 `.img`，再写入目标磁盘。
- **系统升级**可在 LuCI 的「备份与更新」直接上传 `.img.gz`，按需选择保留配置。
- **内置时区数据库**：镜像已预装 `zoneinfo-core` 与 `zoneinfo-asia`，配合系统时区设置自动生成 `/tmp/localtime`，确保各类 Go 程序与系统服务日志及定时任务使用本地时区而非 UTC。

## 版本更新

GitHub Actions 每天北京时间 02:17 检查并构建最新的 ImmortalWrt 稳定版。Releases 保留最近三个已发布的上游版本，构建缓存只保留最新已发布版本。

## 上游鸣谢

- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)（GNU GPL-2.0-only）— 上游固件发行版与官方 ImageBuilder
- [OpenWrt](https://github.com/openwrt/openwrt)（GNU GPL-2.0-only）— 上游基础路由器系统
- [Linux Kernel](https://www.kernel.org/)（GNU GPL-2.0-only）— 操作系统内核
- 以及镜像内所含各开源软件包的维护者与社区贡献者

## 开源许可证与 GPL-2.0 源码指引

本仓库构建脚本与发布的固件镜像遵循 [GNU General Public License v2.0 (GPL-2.0-only)](./LICENSE)。

Releases 提供的 `x86_64` UEFI 镜像基于 ImmortalWrt 官方稳定版 ImageBuilder 原版软件包构建（仅附加预装 `zoneinfo-core` 与 `zoneinfo-asia`），未修改上游源码；完整对应源码与构建配方可从 [ImmortalWrt 官方源码仓库](https://github.com/immortalwrt/immortalwrt) 及 [ImmortalWrt 官方下载源](https://downloads.immortalwrt.org/releases/) 获取。

## 非官方声明与免责声明

本项目为个人独立维护的自动化构建仓库，与 ImmortalWrt / OpenWrt 官方团队无任何隶属、合作或背书关系。

刷写路由器或虚拟机固件存在配置丢失、引导异常或断网风险，请在操作前做好完整备份并核对 `SHA256SUMS`。本项目与所发布镜像按“原样（AS IS）”提供，仅限遵守当地法律法规的合法学习与自用。
