# ImmortalWrt x86_64 EFI · 4 GiB ext4

使用 [ImmortalWrt 官方 ImageBuilder](https://downloads.immortalwrt.org/releases/)，构建目标只有 x86_64 UEFI 的 ext4 裸磁盘 IMG。使用上游默认软件包，根分区和 ext4 文件系统均为 4096 MiB。

首次启动会将系统的 APK 软件源设为 [中科大 ImmortalWrt 镜像](https://mirrors.ustc.edu.cn/help/immortalwrt.html)。构建使用 ImmortalWrt 官方源。

构建从私有仓库的 Actions Secret 读取 root 密码哈希，并直接写入镜像的 `/etc/shadow`。保留配置升级时，设备上的密码可能随旧配置恢复。

## 下载

- [GitHub Releases](https://github.com/shwhy1998/immortalwrt-x86-3g/releases) 提供 `ext4-combined-efi.img.gz` 和 `SHA256SUMS`。解压得到 `ext4-combined-efi.img`。
- [GitHub Actions](https://github.com/shwhy1998/immortalwrt-x86-3g/actions) 在成功的构建记录里提供包含原始 `.img` 的下载产物。

固件按 UEFI 模式启动。部署前备份现有路由配置，并在新虚拟机测试。

## 自动构建

GitHub Actions 每天北京时间 02:17 检查上游稳定版，从 25.12.2 开始跟随，最多保留最新三个版本。已经发布的版本会跳过。手动运行默认选择最新版本，也可指定保留范围内的版本。发布前检查 GPT 根分区和 ext4 文件系统的实际大小。

定时构建成功且保留范围内的版本均已发布后，清理范围之外由本工作流生成的 Releases、标签、构建产物和下载缓存。Actions 原始 IMG 产物保留 14 天，入选版本的压缩镜像可继续从 Releases 下载。

构建缓存按 ImmortalWrt 版本和目标架构区分，保存官方 ImageBuilder 压缩包与下载的构建依赖。下载包每次都按上游 SHA-256 核对。需要重编已发布的版本时，在手动运行界面勾选 `rebuild`，新镜像会出现在该次 Actions 构建产物中。
