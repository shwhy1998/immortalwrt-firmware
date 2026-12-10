# ImmortalWrt x86_64 EFI · 3 GiB ext4

使用 [ImmortalWrt 官方 ImageBuilder](https://downloads.immortalwrt.org/releases/)，构建目标只有 x86_64 UEFI 的 ext4 裸磁盘 IMG。使用上游默认软件包，根分区和 ext4 文件系统均为 3072 MiB。

首次启动会将系统的 APK 软件源设为 [中科大 ImmortalWrt 镜像](https://mirrors.ustc.edu.cn/help/immortalwrt.html)。构建使用 ImmortalWrt 官方源。

## 下载

- [GitHub Releases](https://github.com/shwhy1998/immortalwrt-x86-3g/releases) 提供 `ext4-combined-efi.img.gz` 和 `SHA256SUMS`。解压得到 `ext4-combined-efi.img`。
- [GitHub Actions](https://github.com/shwhy1998/immortalwrt-x86-3g/actions) 在成功的构建记录里提供包含原始 `.img` 的下载产物。

固件按 UEFI 模式启动。部署前备份现有路由配置，并在新虚拟机测试。

## 自动构建

GitHub Actions 每天北京时间 02:17 检查最新稳定版，跳过已发布的版本。支持手动指定稳定版。发布前检查 GPT 根分区和 ext4 文件系统的实际大小。
