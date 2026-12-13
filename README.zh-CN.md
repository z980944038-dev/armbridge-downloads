# ArmBridge 使用与下载指南

[English](README.md) | **简体中文**

**ArmBridge** 是基于 MIT 开源项目 [Slashplayed](https://github.com/paulstraw/slashplayed)（`Copyright (c) 2026 Straw Dynamics`）构建的跨平台 iOS / iPadOS 兼容层与移动端触控适配工具。

> **[下载最新版本（`v1.10.0-cn.37`）→](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**

---

## 版本下载说明

每个正式版均基于同一份 Seal v3.0 签名 iOS Kit 构建，全版本默认开启**内置无线 JIT（`SPJitHelper.appex`）**，同时支持在设置中一键切换外置 JIT（StikDebug / SideStore）：

| 适用平台 | 文件名 | 说明 |
| --- | --- | --- |
| **macOS（Apple Silicon & Intel）** | `armbridge-compat-macos-universal-<版本>.pkg` | 通用安装包（`arm64` + `x86_64`），支持 macOS 13+，内置手机安装资源，自动完成签名、配对与 DDI 镜像挂载，无需安装 Xcode。 |
| **Windows（64 位）** | `armbridge-compat-windows-x64-setup-<版本>.exe` | 支持 Windows 10/11 64 位，内置手机安装资源，自动完成签名、配对与 DDI 镜像挂载。 |
| **iOS / iPadOS（独立自签包）** | `armbridge-compat-ios-selfsign-<版本>.ipa` | 统一独立自签 `.ipa`，适用于 SideStore、AltStore、Sideloadly 或个人证书签名工具。 |
| **校验文件** | `SHA256SUMS.txt` | 各安装包官方 SHA-256 校验值。 |

---

## 安装前准备（iPhone / iPad 必做）

1. **安装 `LocalDevVPN`（App Store 免费）**
   - 无线 JIT 与本机配对必需工具。
   - **注意**：中国大陆区 App Store 无法搜到 `LocalDevVPN`。请在手机打开 **App Store → 右上角头像 → 底部「退出登录」**（**切勿在系统设置里退出 iCloud**），临时登录美区 / 港区 / 日区 / 台区等非国区 Apple ID 搜索并免费下载 **`LocalDevVPN`**，下完可切回原商店账号。
2. **开启「开发者模式」**
   - 在手机打开 **设置 → 隐私与安全性 → 开发者模式**，打开开关并按提示重启手机，重启后确认开启。

---

## 安装教程

### 方式一：电脑端一键安装（推荐，macOS / Windows）

全程无需安装 Xcode。

1. 前往 **[Releases 页面](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** 下载对应系统的 `.pkg`（macOS）或 `.exe`（Windows）并安装。
2. 使用数据线连接 iPhone / iPad 与电脑，解锁屏幕并在手机上点击「信任」。
3. 打开电脑上的 **ArmBridge**，输入你的 Apple ID（普通免费账号即可）并完成双重认证（2FA）。账号密码仅用于本机与 Apple 开发者服务签名，不会写入本地磁盘。
4. 等待程序自动完成：生成个人签名证书 → 签名并安装到手机 → 写入配对记录与开发者镜像（DDI）。
5. 安装完成后，在手机进入 **设置 → 通用 → VPN 与设备管理**，点击你的 Apple ID 并选择「信任」。

### 方式二：独立自签 `.ipa` 安装（SideStore / AltStore / Sideloadly / 个人证书）

从 **[Releases 页面](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** 下载 `armbridge-compat-ios-selfsign-<版本>.ipa`：

- **内置无线 JIT（默认）**：签名时保留 `PlugIns/SPJitHelper.appex`（免费账号需占用 2 个 App ID，个人/付费证书无此限制）。首次完成配对后，游玩前打开 `LocalDevVPN` 即可直接启动。
- **外置 JIT 模式（单 App ID / StikDebug / SideStore）**：若签名工具剥离了 `PlugIns/`（单 App ID 免费签名），ArmBridge 会自动切换为外置 JIT 模式；你也可在 App 内「设置」随时手动切换，然后搭配 **`LocalDevVPN` + `StikDebug`** 启动。

---

## 首次启动与日常使用

1. **开启 `LocalDevVPN`**：每次进游戏前先打开 `LocalDevVPN` 并点击连接（无线 JIT 必需）。
2. **首次加载客户端资源**：首次冷启动会拉取官方客户端元数据与索引文件，请保持在前台耐心等待（下载期间屏幕会自动保持常亮）。
3. **免费账号 7 天续签**：
   - 免费 Apple ID 签名有效期为 7 天。
   - 在 App 内保持 Apple 续签令牌有效即可自动续签，也可连接电脑覆盖安装或通过 SideStore 刷新。
   - **切勿为了续签或更新而卸载手机上的 ArmBridge**，卸载会清空已下载的数据与插件。
4. **每日免费时长与激活**：
   - 每日免费时长按北京时间 `00:00` 自动重置。
   - 可在 App 内 **设置 → 授权与激活** 查看当前剩余时长或输入激活码。
5. **触屏助手与轻量插件**：
   - 内置 **`SPMobileUI`** 提供移动端触控按键、放大防遮挡背包（按住标题栏拖动、双击复位、长按物品=右键），以及 **飞行地图居中放大（最高 `1.36x`）与商人/任务/对话/训练师/邮箱/银行/交易/拾取/角色/法术书/天赋/拍卖行/确认弹窗等界面联动触控放大**（可在游戏内助手菜单开关）。
   - **轻量插件一键安装**：可在 App 内 **设置 → 插件** 的「手机端精选轻量插件」栏中，直接从原作者官方 GitHub 一键安装与更新 `Dialogue UI`（全版本）和 `Waypoint UI`（正式服 / 时光服）。

---

## 如何更新版本

- **桌面端**：点击程序右上角「检查更新」（或直接访问 [Releases](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)），下载新版安装包直接覆盖安装即可。
- **独立 `.ipa`**：直接用新版 `.ipa` 覆盖重签安装，**不要先卸载旧版**。

---

## 常见问题排查

### 验证 Apple 账号时报错 `503 Service Temporarily Unavailable`（`gsa.apple.com`）
- 从 `v1.10.0-cn.37` 起，程序已内置 `503 / 502 / 504 / 429` 自动指数退避重试（含 2FA 后的令牌获取）。
- 若开启了代理/加速器仍持续报错，请在代理规则中将 **`gsa.apple.com`（或 `apple.com`）设为直连（DIRECT）**，或更换代理节点后点击「重试」。无需更换 Apple ID，也不要卸载手机上的应用。

### 提示「开发证书名额已满」
- 点击「重试」，在第 4 步弹窗中勾选 1 张不再使用的旧证书，点击「撤销旧证书并继续」即可。

### 满 7 天闪退或提示「未受信任的开发者」
- 请检查 **设置 → 通用 → VPN 与设备管理** 是否已点「信任」。
- 若已超过 7 天过期，请直接覆盖重签安装（切勿卸载）。

### 校验安装包完整性（`SHA256SUMS.txt`）

**macOS**：
```bash
shasum -a 256 armbridge-compat-macos-universal-*.pkg
```

**Windows（PowerShell）**：
```powershell
Get-FileHash .\armbridge-compat-windows-x64-setup-*.exe -Algorithm SHA256
```

---

## 开源许可与声明

- 基于开源项目 [Slashplayed](https://github.com/paulstraw/slashplayed)（`MIT License`, `Copyright (c) 2026 Straw Dynamics`）开发，完整第三方开源许可声明随安装包附带。
- 本项目不内置、不托管、不分发任何受版权保护的游戏客户端、游戏数据包或第三方闭源组件，仅限用户在其本人设备上运行自身合法持有的正版软件。
