# ArmBridge 使用与下载指南

[English](README.md) | **简体中文**

**ArmBridge** 是基于 MIT 开源项目 [Slashplayed](https://github.com/paulstraw/slashplayed)（`Copyright (c) 2026 Straw Dynamics`）构建的跨平台 iOS / iPadOS 兼容层与移动端触控适配工具。

> **[下载最新版本（`v1.10.0-cn.44`）→](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**

---

## 版本下载说明

每个正式版均基于同一份 Seal v3.0 签名 iOS Kit 构建，全版本默认开启**内置无线 JIT（`SPJitHelper.appex`）**，同时支持在设置中一键切换外置 JIT（StikDebug / SideStore）：

| 适用平台 | 文件名 | 说明 |
| --- | --- | --- |
| **macOS（Apple Silicon & Intel）** | `armbridge-compat-macos-universal-<版本>.pkg` | 通用安装包（`arm64` + `x86_64`），支持 macOS 13+，无需 Xcode。个人免费账号自动使用 **Clash Mi** 本机回环；付费开发者账号自动签入内置 **ArmBridge VPN**（免装第三方回环，如被苹果拒绝则自动平滑回退 Clash Mi）。 |
| **Windows（64 位）** | `armbridge-compat-windows-x64-setup-<版本>.exe` | 支持 Windows 10/11 64 位（随对应版本同步发布），同样支持个人免费 / 付费账号自动分流签名、配对与 DDI 挂载。 |
| **iOS / iPadOS（默认自签包 · 个人免费 / Clash Mi）** | `armbridge-compat-ios-selfsign-<版本>.ipa` | **默认独立自签 `.ipa`**，适用于 SideStore、AltStore、Sideloadly 及个人免费 Apple ID（仅占 2 个 App ID，内置 **Clash Mi** 一键导入回环，支持 Wi-Fi 与纯 4G/5G 蜂窝数据启动）。 |
| **iOS / iPadOS（可选付费证书包 · 内置 VPN）** | `armbridge-compat-ios-paid-vpn-<版本>.ipa` | **可选独立自签 `.ipa`**，适用于含 `packet-tunnel-provider` 权限的付费开发者/个人证书（占 3 个 App ID），内置 **ArmBridge VPN**（免装第三方 App），亦可在设置内随时切回 Clash Mi。 |
| **校验文件** | `SHA256SUMS.txt` | 各安装包官方 SHA-256 校验值。 |

---

## 安装前准备（iPhone / iPad 必做）

1. **准备本机回环（个人免费默认 `Clash Mi`；付费账号可选内置 `ArmBridge VPN`）**
   - **个人免费账号（默认）**：从 App Store 免费安装 **`Clash Mi`**。在 ArmBridge 内进入 **设置 → 兼容引擎与连接**（或首次启动等待页），点 **「一键导入到 Clash Mi」**（保持「不覆写 / No Overwrite」点保存），在 Clash Mi 首页点连接即可。零密钥、仅回环 `10.7.0.1`、不代理任何游戏流量，支持 Wi-Fi 与纯 4G/5G 蜂窝数据启动。
   - **付费开发者账号（可选内置 VPN）**：使用付费开发者账号通过桌面端安装（或用带 Network Extension 权限的付费个人证书签名 `armbridge-compat-ios-paid-vpn-<版本>.ipa`）时，会自动启用内置 **ArmBridge VPN**（`SPTunnel.appex`），无需安装第三方 App；亦可在设置中自由切换内置 VPN 或 Clash Mi。
   - **注意**：如国区 App Store 搜不到 `Clash Mi`，请在手机打开 **App Store → 右上角头像 → 底部「退出登录」**（**切勿在系统设置里退出 iCloud**），临时登录美区 / 港区 / 日区 / 台区等非国区 Apple ID 免费下载，下完即可切回原商店账号。
2. **开启「开发者模式」**
   - 在手机打开 **设置 → 隐私与安全性 → 开发者模式**，打开开关并按提示重启手机，重启后确认开启。

---

## 安装教程

### 方式一：电脑端桌面安装工具（推荐，macOS / Windows）

全程无需安装 Xcode。

1. 前往 **[Releases 页面](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** 下载对应系统的 `.pkg`（macOS）或 `.exe`（Windows）并安装。
2. 使用数据线连接 iPhone / iPad 与电脑，解锁屏幕并在手机上点击「信任」。
3. 打开电脑上的 **ArmBridge**，输入你的 Apple ID（普通免费账号即可）并完成双重认证（2FA）。账号密码仅用于本机与 Apple 开发者服务签名，不会写入本地磁盘。
4. 等待程序自动完成：生成个人签名证书 → 签名并安装到手机 → 写入配对记录与开发者镜像（DDI）。
5. 安装完成后，在手机进入 **设置 → 通用 → VPN 与设备管理**，点击你的 Apple ID 并选择「信任」。

### 方式二：独立自签 `.ipa` 安装（SideStore / AltStore / Sideloadly / 个人证书）

前往 **[Releases 页面](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)** 按证书类型下载：
- **个人免费账号（默认）**：下载 `armbridge-compat-ios-selfsign-<版本>.ipa`（2 个 App ID，使用 Clash Mi 一键回环）。
- **付费个人证书（可选内置 VPN）**：下载 `armbridge-compat-ios-paid-vpn-<版本>.ipa`（3 个 App ID，需证书包含 `packet-tunnel-provider` 权限，内置 ArmBridge VPN 免装第三方 App，支持在设置内切换）。

- **内置无线 JIT（默认）**：签名时保留 `PlugIns/SPJitHelper.appex`（免费账号需占用 2 个 App ID，个人/付费证书无此限制）。首次完成配对后，游玩前开启 **Clash Mi** 本机回环配置即可直接启动。
- **外置 JIT 模式（单 App ID / StikDebug / SideStore）**：若签名工具剥离了 `PlugIns/`（单 App ID 免费签名），ArmBridge 会自动切换为外置 JIT 模式；你也可在 App 内「设置」随时手动切换，然后搭配 **`Clash Mi` + `StikDebug`** 启动。

---

## 首次启动与日常使用

1. **开启 `Clash Mi` 本机回环（支持 Wi-Fi 与纯 4G/5G 蜂窝）**：在 ArmBridge 内点击「一键导入到 Clash Mi」（保持不覆写保存）并开启连接即可。纯 4G/5G 蜂窝外出游玩时，按界面提示短暂开启「飞行模式」约 5 秒，看到 **「JIT 已就绪，请开启蜂窝数据」** 提示后立即关闭飞行模式，网络恢复即自动进入游戏。
2. **多线程资源预下载与首次启动**：
   - 在「获取源」已安装容器卡片上，可直接点击 **「预下载核心包」** 或 **「完整包」**（8 路并发 + 相邻块合并，实时显示 `GB` 与 `MB/s`，自动跳过已缓存数据，支持随时暂停无损续传），大幅缩短首次进图等待时间。
   - 首次冷启动期间，加载遮罩会实时显示已缓存数据量，并在连续稳定出帧后才自动撤除（下载期间自动保持屏幕常亮）。
3. **免费账号 7 天续签**：
   - 免费 Apple ID 签名有效期为 7 天。
   - 在 App 内保持 Apple 续签令牌有效即可自动续签，也可连接电脑覆盖安装或通过 SideStore 刷新。
   - **切勿为了续签或更新而卸载手机上的 ArmBridge**，卸载会清空已下载的数据与插件。
4. **每日免费时长与激活**：
   - 每日免费时长按北京时间 `00:00` 自动重置。
   - 可在 App 内 **设置 → 授权与激活** 查看当前剩余时长或输入激活码。
5. **触屏助手、法系地面指向施法与轻量插件**：
   - 内置 **`SPMobileUI`** 提供全版本移动端触控按键、**法系地面指向施法**（点击任意地面指向技能后自动切入拖/点地面精准瞄准模式，内置一键「脚下施放」与「× 取消」，期间左手摇杆可照常走位，且支持在助手设置中开启「技能键直拖瞄准」轮盘模式）、放大防遮挡背包，以及飞行地图与各类 NPC 交互面板自适应放大。
   - **桌面 OpenGL 转 Metal 与 ARPG 触控**：内置通用桌面 OpenGL-to-Metal 渲染兼容层与 ARPG 触控预设。
   - **轻量插件快速获取**：可在 App 内 **设置 → 插件** 的「手机端精选轻量插件」栏中，直接从原作者官方 GitHub 获取与更新 `Dialogue UI`（全版本）和 `Waypoint UI`（正式服 / 时光服）。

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
