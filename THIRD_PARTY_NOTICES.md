# Vela VPN 第三方组件与开源许可

Vela VPN 0.8.1 内置或使用了以下第三方作品：

## 1. sing-box

- 项目：sing-box（`https://github.com/SagerNet/sing-box`）
- 版权：Copyright (C) 2022 by nekohasekai <contact-sagernet@sekai.icu>
- 许可：GNU General Public License v3.0 or later（GPL-3.0-or-later）
- 使用方式：Windows 版以未修改的官方可执行文件形式打包为 `bin/sing_box/sing-box.exe`（1.14.9）；Android 版以未修改的官方 Android 原生库形式打包为 `lib/<abi>/libsingbox.so`（1.14.10），由 Vela VPN 以独立子进程启动，不修改其二进制。
- 附加条款：sing-box 许可证声明「no derivative work may use the name or imply association with this application without prior consent」。

Windows 便携版随包附带 `licenses/GPL-3.0.txt` 与 `licenses/sing-box-1.14.9-source.tar.gz`；Android 安装包附带对应许可文本与 1.14.10 源码归档。

## 2. Xray-core（Windows 桌面版）

- 项目：Xray-core（`https://github.com/XTLS/Xray-core`）
- 许可：Mozilla Public License 2.0（MPL-2.0）
- 使用方式：以未修改的官方 Windows x64 可执行文件 `bin/xray/xray.exe` 分发；许可文本见包内 `bin/xray/LICENSE`。

## 3. Wintun（Windows 桌面版）

- 项目：Wintun（`https://www.wintun.net/`）
- 使用方式：随 sing-box / Xray 分发的 `wintun.dll`，许可文本见 `bin/xray/LICENSE-Wintun`。

## 4. 规则集数据

- Android 版 `android/assets/rules/` 与 Windows TUN 使用的 GeoSite / GeoIP 规则数据由社区公开维护，版权归各上游项目所有，按其原始许可使用。

## 5. 其他

- 应用图标、界面样式与默认主题背景为 Vela VPN 项目自有素材。
- 字体使用系统自带字体。
- 支付宝仅通过系统 Intent 跳转，不内置支付宝 SDK；未使用任何统计、广告、推送或崩溃上报 SDK。
