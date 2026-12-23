# Vela VPN

Vela VPN —— 本地优先的节点工作台，提供 Android 与 Windows 桌面版。

当前版本：**0.8.1** · 全部功能免费开放，无账号、无广告、无订阅。

## 下载

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Android 8.0+ | [Vela-VPN-0.8.1-android.apk](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.1/Vela-VPN-0.8.1-android.apk) | 正式签名 APK，约 50.5 MB |
| Windows 10/11 x64 | [Vela-VPN-0.8.1-win-x64.zip](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.1/Vela-VPN-0.8.1-win-x64.zip) | 免安装便携版，约 59.5 MB |
| 校验 | [SHA256SUMS.txt](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.1/SHA256SUMS.txt) | 两个安装包的 SHA-256 校验值 |

也可以在 [Releases](https://github.com/2181251632-lang/Vela-VPN/releases) 页面下载全部文件。

### Windows 便携版使用方法

1. 解压整个压缩包，**不要只单独移动 `Vela.exe`**，必须保留同目录的 `bin` 文件夹。
2. 双击 `Vela.exe` 运行；首次启动如出现 SmartScreen 提示，选择“更多信息 → 仍要运行”。
3. 系统代理与本地混合代理无需管理员权限；**TUN 模式**请右键“以管理员身份运行”。

### Android 安装

- 系统要求：Android 8.0（API 26）及以上。
- 该 APK 使用独立发布签名，与旧开发包签名不同；若已安装旧开发包，首次安装需先卸载。

## 主要功能

- 节点库：导入分享链接、只读读取本机 v2rayN 节点、扫描内置公开 GitHub 节点源
- 全量实测：TCP 门控 + HTTPS 204 实测，仅保留可用节点
- 本地混合代理（HTTP + SOCKS5）与 Windows 系统代理一键开关
- TUN 整机接管（sing-box + Wintun，需管理员权限）
- 线路守护：定时复测并在连续失败后自动切换可用节点
- 路由与 DNS：全局 / 绕过大陆，支持 TUN 下 DNS 防泄漏与广告域名拦截
- 订阅扫描与可选 AI 复核：支持订阅 URL、Base64、Clash YAML
- 稳定性评分：成功率、延迟、P90、抖动，自动隔离与退避复测
- 12 套可自动保存的主题
- 本地优先：节点、订阅、设置只保存在本机，密钥使用 Windows DPAPI 加密

## 版本 0.8.1

- Android 与 Windows 桌面版功能对齐
- 新增「支持 Vela」页与关于卡片、统一 12 套主题视觉
- 全部功能免费开放，无付费墙、无试用期、无节点上限
- Windows 直接版保留可选的自愿捐款入口；Microsoft Store 版不包含站外捐款链接

## 校验值（SHA-256）

```text
290a680b692feb0e54d57d6f8f8149bac9aca4481cda0849eef386048c2afa6c  Vela-VPN-0.8.1-android.apk
2bd2858afef55dad42091f8838ac60ded699c760905ec1252e0ee275fd369251  Vela-VPN-0.8.1-win-x64.zip
```

## 隐私

应用不要求账号，不包含分析、广告或崩溃上报 SDK；节点、订阅与设置仅保存在本机。Windows 版隐私说明见包内 `PRIVACY.md`，Android 版见 [PRIVACY.md](https://github.com/2181251632-lang/Vela-VPN/blob/main/PRIVACY.md)。

## 第三方组件

Windows 便携版内置 Xray-core（MPL-2.0）、sing-box（GPL-3.0-or-later）与 Wintun；Android 版内置 sing-box。相应许可文本与源码声明随安装包分发，详见 `THIRD_PARTY_NOTICES.md` 与 `licenses/`。

## 反馈

欢迎通过 [Issues](https://github.com/2181251632-lang/Vela-VPN/issues) 反馈问题。
