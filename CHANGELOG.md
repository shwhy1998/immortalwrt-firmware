# 更新记录

## OpenWrt 25.12.7 · 2026-12-26 OpenSSL 版

### 新增

- 保留 `ca-bundle`，增加 `ca-certificates`，同时校验合并证书文件与独立根证书。

### 修改

- APK 和 LuCI 的 libustream 改用 OpenSSL 后端。

## OpenWrt 25.12.7 · 2026-12-26 重构建

### 修改

- 构建时写入 LuCI 简体中文、上海时区和 NTP 默认值，移除自定义首启脚本 `zz-localize`。

## OpenWrt 25.12.7 · 2026-12-26

### 新增

- 简体中文 LuCI、上海时区、国内 NTP 和中科大 APK 软件源。
- 预装 VMware 工具、DDNS、ACME、UPnP、banIP、ttyd、uHTTPd、网络模块和诊断工具。
- 校验预装包和中文翻译，检查成品镜像和压缩包完整性。

### 修改

- 仓库更名为 `openwrt-firmware`，使用 OpenWrt 官方稳定版 ImageBuilder 和官方构建依赖。
- 提供 x86_64 UEFI ext4 镜像，根分区与文件系统均为 2560 MiB。
- 使用 dnsmasq-full 和 OpenSSH/SFTP，按版本和包清单分别缓存构建工具与 APK。

### 移除

- 取消 root 密码预置。首次启动请先在隔离网络中设置密码。
