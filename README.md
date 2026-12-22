# ImmortalWrt Firmware

基于 [ImmortalWrt 官方 ImageBuilder](https://downloads.immortalwrt.org/releases/) 构建的 x86_64 固件，适用于 UEFI 启动的软路由和虚拟机。镜像采用 ext4，根分区为 4 GiB（4096 MiB）。

## 下载和使用

在 [Releases](https://github.com/shwhy1998/immortalwrt-firmware/releases) 下载 `ext4-combined-efi.img.gz`，并通过同页的 `SHA256SUMS` 校验。

- **全新安装**可解压得到 `.img`，再写入目标磁盘。
- **系统升级**可在 LuCI 的「备份与更新」直接上传 `.img.gz`，按需选择保留配置。
- **内置签名软件源**：镜像已预置 `/etc/apk/keys/shwhy1998-feed.pem` 与 `/etc/apk/repositories.d/customfeeds.list`（指向 `https://shwhy1998.github.io/openwrt-feed/x86_64/packages.adb`），刷机后可直接通过 `apk update && apk add luci-app-dnslab luci-app-proxylab` 安装或更新插件。
- **内置时区数据库**：镜像已预装 `zoneinfo-core` 与 `zoneinfo-asia`，配合系统时区设置自动生成 `/tmp/localtime`，确保 `sing-box`、`AdGuardHome` 等 Go 程序日志与定时任务使用本地时区而非 UTC。

## 版本更新

GitHub Actions 每天北京时间 02:17 检查并构建最新的 ImmortalWrt 稳定版。Releases 保留最近三个已发布的上游版本，构建缓存只保留最新已发布版本。
