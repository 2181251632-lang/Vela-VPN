# Vela VPN 隐私政策

生效日期：2026-12-23  
适用范围：Vela VPN（Android `com.vela.mobile` 与 Windows 桌面版，当前版本 0.8.1）

Vela VPN 是一款本地运行的节点管理与代理工具，没有账号体系，也没有开发者运营的云端服务。我们尽量不接触、不保存任何关于你的个人信息。

## 1. 我们收集的信息

**不收集。** Vela VPN 不接入统计、广告、推送或崩溃上报 SDK，不收集设备标识符、通讯录、位置、短信、相册等信息，也不会上传你的节点、订阅或使用记录。

## 2. 仅保存在本机的数据

以下数据只保存在你的设备上：

- 你导入或扫描得到的节点、订阅地址与来源开关
- 测速、扫描、线路守护与连接记录
- AI 复核的接口地址、模型名与 API Key（如你主动填写）
- 外观主题与其他偏好设置

Android 版数据保存在应用私有存储（WebView `localStorage`），并已关闭系统自动备份（`android:allowBackup="false"`）；Windows 版保存在 `%LOCALAPPDATA%`，密钥字段使用 Windows DPAPI 加密。卸载应用或在系统设置中清除应用数据会删除上述数据。

## 3. 网络访问说明

Vela VPN 不运营中转服务器，以下网络请求均由你的设备直接发往对应的第三方：

- **节点与订阅**：抓取内置的公开 GitHub 节点源、你添加的订阅链接，并对节点进行连通性测试。使用代理或 VPN 时，你的网络流量会经你选择的节点转发。
- **AI 复核（可选）**：只有你在设置中填写接口并开启后，才会向该 OpenAI 兼容接口发送节点匿名遥测（协议、耗时、来源仓库）；关闭或未填写时不会发起请求。
- **自愿捐款（可选）**：点击「自愿捐款 ¥1」只会调用系统接口打开支付宝 App（未安装时回退系统浏览器打开支付宝收款页）。Vela VPN 不读取、不保存、不校验你的支付信息或到账结果。
- **规则集下载（Windows）**：TUN 分流所需规则集从 jsDelivr 下载并仅缓存到本机；不发送个人数据。
- **外部链接**：其他网页链接交系统浏览器打开。

## 4. 权限说明

Android 版：

| 权限 | 用途 |
| --- | --- |
| `INTERNET` | 抓取订阅、测速、代理与 VPN 转发 |
| `ACCESS_NETWORK_STATE` | 判断网络状态 |
| `VIBRATE` | 操作触感反馈 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` | VPN 开启时保持代理核心在后台运行 |
| `POST_NOTIFICATIONS` | Android 13+ 显示 VPN 常驻通知与「断开 VPN」按钮；拒绝不影响 VPN 本身 |

Android VPN 权限通过系统 `VpnService` 授权弹窗获取，可随时在系统设置或应用内关闭。

Windows 版：

- `internetClient`：节点/订阅访问、测速、代理与规则集下载。
- `runFullTrust`：以 Win32 桌面应用（Rust + WebView2）运行，读取用户明确选择的本地 v2rayN 数据库、写入自身配置与日志、管理系统代理、启动内置 Xray-core / sing-box 子进程。
- `allowElevation`：仅在用户主动开启 TUN 模式时请求管理员权限，用于创建 Wintun 虚拟网卡及设置路由/DNS；拒绝 UAC 不影响本地混合代理与系统代理模式。

## 5. 第三方服务

你使用的节点服务商、订阅源、GitHub、AI 服务商与支付宝各有独立的隐私政策，请自行查阅。请勿在节点名称、订阅地址或 AI 配置中填写你不希望暴露给他人的敏感信息。

Windows 版内置 `Xray-core`（MPL-2.0）、`sing-box`（GPL-3.0-or-later）与 `Wintun`；Android 版内置 `sing-box`（GPL-3.0-or-later）。详见 `THIRD_PARTY_NOTICES.md` 与随安装包分发的 `licenses/`。

## 6. 未成年人

Vela VPN 不面向 14 周岁以下未成年人，也不会主动收集未成年人的个人信息。

## 7. 政策更新与联系方式

本政策随版本更新并保存在本仓库与安装包分发目录中；重大变更会在更新说明中注明。

- 联系邮箱：`2181251632@qq.com`
- 项目主页：https://github.com/2181251632-lang/Vela-VPN
