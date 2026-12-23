# Vela VPN

Vela VPN —— 本地优先的节点工作台，提供 Android 与 Windows 桌面版。

当前版本：**Android 0.8.3** · **Windows 0.8.3** · 全部功能免费开放，无账号、无广告、无订阅。

## 下载

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Android 8.0+ | [Vela-VPN-0.8.3-android.apk](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.3/Vela-VPN-0.8.3-android.apk) | 正式签名 APK，约 50.5 MB，支持分应用 VPN 与 11 个内置节点源 |
| Windows 10/11 x64 | [Vela-VPN-0.8.3-win-x64.zip](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.3/Vela-VPN-0.8.3-win-x64.zip) | 免安装便携版，约 60.2 MB，支持分应用 VPN 与 11 个内置节点源 |
| 校验 | [SHA256SUMS.txt](https://github.com/2181251632-lang/Vela-VPN/releases/download/v0.8.3/SHA256SUMS.txt) | 0.8.3 Android APK 与 Windows 便携版的 SHA-256 校验值 |

也可以在 [Releases](https://github.com/2181251632-lang/Vela-VPN/releases) 页面下载全部文件。

### Windows 便携版使用方法

1. 解压整个压缩包，**不要只单独移动 `Vela.exe`**，必须保留同目录的 `bin` 文件夹。
2. 双击 `Vela.exe` 运行；首次启动如出现 SmartScreen 提示，选择“更多信息 → 仍要运行”。
3. 系统代理与本地混合代理无需管理员权限；**TUN 模式与分应用 VPN** 请右键“以管理员身份运行”。
4. 分应用 VPN 位于 **偏好设置 → TUN 全局接管 → 分应用 VPN**：可选「全部应用」或「仅所选应用」，勾选后只有选中的应用经节点转发，其他应用保持直连；保存为仅所选应用会自动开启 TUN 接管，连接中修改需先断开 Vela。

### Android 安装

- 系统要求：Android 8.0（API 26）及以上。
- 0.8.3 正式签名 APK 可直接覆盖升级 0.8.2 正式版；该 APK 使用独立发布签名，与旧开发包签名不同，若已安装旧开发包，首次安装需先卸载。

## 主要功能

- 分应用 VPN（Android / Windows）：可只让选中的应用经 Vela 转发，其他应用继续正常联网
- 内置公开节点源：Android 与 Windows 均内置 11 个公开 GitHub 订阅源，支持一键扫描、按源停用或继续添加自定义订阅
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

## 版本 0.8.3

- Android 与 Windows 同步扩充内置公开 GitHub 节点源：由 6 个增加到 11 个
- 新增：`haiwanai/free-nodes`（sub.txt）、`snakem982/proxypool`（source/v2ray-2.txt）、`peasoft/NoMoreWalls`（list.txt）、`awesome-vpn/awesome-vpn`（all）、`freefq/free`（v2）
- 保持 jsDelivr 优先、raw.githubusercontent 回退；继续支持普通链接、Base64 与 Clash YAML 解析，内置源可随时停用，也可继续添加自定义订阅
- 验证：Windows 单元测试 68 passed / 0 failed，原生界面 QA 139 项 0 失败，商店版 QA 131 项 0 失败，Web 预览回归通过；Android 预览冒烟通过，正式签名 APK 构建与 v2/v3 签名校验通过
- 0.8.2 的分应用 VPN、TUN、线路守护、全量扫描与 AI 复核等功能保持不变

## 版本 0.8.2

- 新增分应用 VPN（Android / Windows）：可选「全部应用」或「仅所选应用」
- 仅所选应用模式下，只有勾选的应用经 Vela VPN 转发，其他应用保持正常联网；支持按应用名或进程名搜索、多选、手动添加 `.exe`
- Windows：分应用基于 sing-box TUN 进程规则（`process_name`），保存为仅所选应用会自动开启 TUN 接管；DNS 防泄漏与广告拦截只作用于所选应用，关闭 TUN 可恢复全部应用直连
- Windows：优化分应用面板与应用选择交互，设置页 / 首页 / 侧栏同步显示分应用范围
- Android：VPN 开启中修改范围会自动断开并按新范围重连；空列表无法保存
- Android：修复冷启动开启分应用 VPN 时系统通知仍显示整机接管的问题
- 已在 vivo PA2170（Android 14）真机验证分应用分流；Windows 端已通过真实 Wintun TUN 端到端实测（白名单应用经代理、非白名单应用直连、显式混合代理可用）、139 项原生界面回归与 `sing-box check` 配置校验

## 版本 0.8.1

- Android 与 Windows 桌面版功能对齐
- 新增「支持 Vela」页与关于卡片、统一 12 套主题视觉
- 全部功能免费开放，无付费墙、无试用期、无节点上限
- Windows 直接版保留可选的自愿捐款入口；Microsoft Store 版不包含站外捐款链接

## 校验值（SHA-256）

```text
b75d11cc1760fd1fec0e7d5315894a6b7990bbb74092d7e549a19f07d1495136  Vela-VPN-0.8.3-android.apk
1ef46d1f94b425ff1a834200931e87dfdd51ee31d9388ddf863b9eceace2477b  Vela-VPN-0.8.3-win-x64.zip
```

## 隐私

应用不要求账号，不包含分析、广告或崩溃上报 SDK；节点、订阅与设置仅保存在本机。Windows 版隐私说明见包内 `PRIVACY.md`，Android 版见 [PRIVACY.md](https://github.com/2181251632-lang/Vela-VPN/blob/main/PRIVACY.md)。

## 第三方组件

Windows 便携版内置 Xray-core（MPL-2.0）、sing-box（GPL-3.0-or-later）与 Wintun；Android 版内置 sing-box。相应许可文本与源码声明随安装包分发，详见 `THIRD_PARTY_NOTICES.md` 与 `licenses/`。

## 反馈

欢迎通过 [Issues](https://github.com/2181251632-lang/Vela-VPN/issues) 反馈问题。
