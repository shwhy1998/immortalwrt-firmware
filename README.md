# ImmortalWrt Firmware

基于 [ImmortalWrt 官方 ImageBuilder](https://downloads.immortalwrt.org/releases/) 构建的 x86_64 固件，适用于 UEFI 启动的软路由和虚拟机。镜像采用 ext4，根分区为 4 GiB（4096 MiB）。首次启动后，系统 APK 软件源使用[中科大 ImmortalWrt 镜像](https://mirrors.ustc.edu.cn/help/immortalwrt.html)。

## 下载和使用

在 [Releases](https://github.com/shwhy1998/immortalwrt-firmware/releases) 下载 `ext4-combined-efi.img.gz`，并通过同页的 `SHA256SUMS` 校验。

- **全新安装**可解压得到 `.img`，再写入目标磁盘。
- **系统升级**可在 LuCI 的「备份与更新」直接上传 `.img.gz`，按需选择保留配置。

## 版本更新

GitHub Actions 每天北京时间 02:17 检查并构建最新的 ImmortalWrt 稳定版。Releases 保留最近三个已发布的上游版本，构建缓存只保留最新已发布版本。
