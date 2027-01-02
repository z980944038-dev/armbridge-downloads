# ArmBridge 安装与使用图文指南

**简体中文** | [English](README.en.md)

> **[点击下载最新版本 `v1.10.0-cn.49` →](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**

**ArmBridge** 是面向 iPhone / iPad 的跨平台兼容运行环境与手机端免电脑 IPA 自签工具（基于 MIT 开源项目 [Slashplayed](https://github.com/paulstraw/slashplayed) 构建），支持 Wi-Fi 与 4G/5G 纯蜂窝启动、免 VPN 手机端在线更新、极简 OLED 虚拟手柄、内置 6 大游戏/模拟器 IPA 商店源与 7 天自动续签。

![ArmBridge 新手 4 步极速安装总览](docs/images/01-quick-flow.png)

---

## 目录（按顺序做，3 分钟上手）

1. [第一步：选对要下载的文件](#第一步选对要下载的文件)
2. [第二步：安装到手机（电脑一键装 / 自签工具装）](#第二步安装到手机)
3. [第三步：手机端必做 3 步设置（图文）](#第三步手机端必做-3-步设置仅首次需要)
4. [第四步：开始玩游戏（Wi-Fi 与 4G/5G 纯蜂窝图解）](#第四步开始玩游戏wi-fi--4g5g-纯蜂窝)
5. [第五步：手机免电脑自签 IPA 与游戏商店（v1.10.0-cn.46 新功能）](#第五步手机免电脑自签-ipa-与精选游戏商店)
6. [第六步：版本更新与 7 天续签（必看防丢数据）](#第六步版本更新与-7-天续签必看)
7. [常见问题 10 秒速查](#常见问题-10-秒速查)

---

## 第一步：选对要下载的文件

打开 **[Releases 最新版本页](https://github.com/z980944038-dev/armbridge-downloads/releases/latest)**，**只需选下面其中 1 个文件下载**：

| 你的设备 / 场景 | 下载这个文件 | 一句话说明 |
| :--- | :--- | :--- |
| **Windows 电脑（推荐新手）** | `armbridge-compat-windows-x64-setup-1.10.0-cn.49.exe` | Windows 10/11 64 位，双击安装，插手机一键搞定 |
| **Mac 电脑（推荐新手）** | `armbridge-compat-macos-universal-1.10.0-cn.49.pkg` | macOS 13+（M 系列 / Intel 通用），免 Xcode，插手机一键搞定 |
| **已有自签工具（免费 Apple ID）** | `armbridge-compat-ios-selfsign-1.10.0-cn.49.ipa` | 适用于 SideStore / AltStore / Sideloadly（占 2 个 App ID，配 Clash Mi） |
| **已有付费证书（免装 Clash Mi）** | `armbridge-compat-ios-paid-vpn-1.10.0-cn.49.ipa` | 需带 `packet-tunnel-provider` 权限的付费开发者/个人证书（内置 ArmBridge VPN） |

> **小提示**：普通玩家直接用免费 Apple ID + 电脑端（`.exe` 或 `.pkg`）最省心，电脑端会自动区分你的账号是免费还是付费，自动装好证书、配对和镜像。

---

## 第二步：安装到手机

### 方式 A：电脑端一键安装（推荐，零门槛）

1. **安装电脑端**：运行下载好的 `.exe`（Windows）或 `.pkg`（macOS）完成安装。
2. **连接手机**：用**能传数据的 USB 线**连接 iPhone / iPad，解锁手机屏幕；弹出「信任此电脑」时点 **信任** 并输入锁屏密码。
3. **登录 Apple ID**：打开电脑上的 **ArmBridge**，输入你的 Apple ID（普通免费账号即可）并完成 6 位双重验证码。
   - *隐私说明：账号仅用于本机直连 Apple 官方签发个人证书，不上传第三方服务器。*
4. **等待自动完成（约 1 分钟）**：程序会自动完成「生成签名证书 → 签名安装到手机 → 写入本机配对 → 挂载开发者镜像（DDI）」。

### 方式 B：用 SideStore / AltStore / Sideloadly 自签 `.ipa`

1. 个人免费账号下载 `armbridge-compat-ios-selfsign-*.ipa`；付费带 VPN 权限证书下载 `armbridge-compat-ios-paid-vpn-*.ipa`。
2. 签名时**建议保留应用扩展（`PlugIns/SPJitHelper.appex`）**，即可开启内置无线 JIT 与手机免电脑自签 IPA。
   - 若工具移除了扩展（单 App ID 签名），App 会自动切到外置 JIT 模式，可搭配 `Clash Mi + StikDebug` 使用。

---

## 第三步：手机端必做 3 步设置（仅首次需要）

![手机端必做 3 步设置图解](docs/images/02-phone-setup.png)

照着上图做完这 3 步，以后每次直接点开玩即可：

1. **信任证书**
   - 打开手机 **设置 → 通用 → VPN 与设备管理** → 点你的 Apple ID → 点 **信任**。
2. **开启「开发者模式」**
   - 打开手机 **设置 → 隐私与安全性 → 滑到底部「开发者模式」** → 打开开关 → 手机自动重启 → 解锁后弹窗点 **打开**。
   - *找不到入口？把手机用数据线连一次电脑即可出现。*
3. **一键导入并开启 `Clash Mi`（免费账号必做；付费内置 VPN 可跳过）**
   - 在 App Store 安装免费的 **`Clash Mi`**。
   - 打开手机上的 **ArmBridge**，点首页顶部的黄色提示条 **「一键开启」** → 点 **「一键导入到 Clash Mi」**。
   - 自动跳转到 Clash Mi 后，保持 **「不覆写（No Overwrite）」开启**，直接点右上角 **保存**。
   - 回到 Clash Mi 首页点开关连接（状态栏出现 `VPN` 图标即表示通道已通）。

> [!CAUTION]
> **国区 App Store 搜不到 `Clash Mi` 怎么办？**
> 请**仅在 App Store** 切换外区（美/港/日/台）账号下载：**打开 App Store → 点右上角头像 → 滑到底部退出登录 → 登录外区账号搜索下载**，下完马上切回原账号即可。**绝对不要在 iPhone「系统设置」里退出 iCloud！**

---

## 第四步：开始玩游戏（Wi-Fi & 4G/5G 纯蜂窝）

### 1. 安装游戏容器（首次）
1. 打开 ArmBridge，切到底部 **「获取源」**（默认直接打开 **战网** 页）。
2. 选择想玩的版本点 **安装容器**；安装好后建议点一次卡片上的 **「预下载核心包」**（8 线程并发下载，支持随时暂停续传），可大幅消除首次进新图时的卡顿等待。
3. 回到 **「虚拟库」**，点卡片上的 **启动** 即可进入游戏。
   - *首次冷启动加载资源约需 1～3 分钟，加载界面会实时显示已缓存进度，耐心等待即可，并非卡死。*

### 2. Wi-Fi 下怎么玩？
- 确保 **Clash Mi 开关已打开** → 回到 ArmBridge 点启动 → 直接进游戏，无需任何额外操作。

### 3. 出门在外：4G / 5G 纯蜂窝怎么玩？（5 秒操作）

![出门在外 4G/5G 纯蜂窝启动图解](docs/images/03-cellular-5s.png)

1. 确认 **Clash Mi 已开启连接**（状态栏有 `VPN` 图标）。
2. 在 ArmBridge 点启动游戏，按屏幕提示下拉控制中心，打开 **飞行模式约 5 秒**（不要关 Clash Mi）。
3. 屏幕上出现 **「JIT 已就绪，请开启蜂窝数据」** 提示时，立刻关闭飞行模式。
4. 等待 2 秒恢复 4G/5G 信号后自动进入游戏！本通道仅回环 `10.7.0.1`，**游戏流量完全直连，不走代理**。

---

## 第五步：手机免电脑自签 IPA 与精选游戏商店

从 **`v1.10.0-cn.46`** 起，ArmBridge 内置完整的手机端免电脑 IPA 自签、精选多应用商店与统一「虚拟库」管理：

![v1.10.0-cn.46 全新界面与手机免电脑自签 IPA 商店](docs/images/04-sideload-ipa.png)

1. **去内置商店一键装游戏 / 模拟器**
   - 底部点 **「获取源」→「IPA 商店」**，已预置 **6 个精选商店源**：
     - **国内直连可用**：`SideStore Community`（含 PPSSPP、RetroArch、StikNES 等 23 款应用）、`PojavLauncher`（Minecraft Java 版）
     - **海外模拟器源（开代理点右上角刷新加载）**：`Provenance EMU`（PS1/N64/GBA/SNES）、`Manic EMU`、`DolphiniOS`（NGC/Wii）、`UTM`（虚拟机）
   - 点任意应用右侧的 **「获取」** → 弹出确认窗直接点 **「立即签名并安装」**，自动装到手机桌面与 ArmBridge **「虚拟库」**。
2. **安装本地 `.ipa` 文件**
   - 点「虚拟库」右上角 **`+` → 导入并自签 iOS IPA**，或在 iPhone「文件」App 里直接分享 `.ipa` 到 ArmBridge。
3. **一键 JIT 启动 & 高级魔改工具箱**
   - 常见模拟器（Dolphin / PojavLauncher / PPSSPP / UTM / Provenance / RetroArch 等）签前自动勾选 **「一键 JIT 启动」**，安装后在「虚拟库」点一下即带 JIT 满帧启动。
   - 展开签前窗口底部的 **「自定义选项」**，可按需修改桌面名称、Bundle ID、更换图标、注入 `.dylib` 插件、开启文件共享或移除机型限制。
4. **支持离线自定义 `.p12` 证书**
   - 点「IPA 商店」左上角证书胶囊，可在 **Apple ID 自动签** 与 **离线自定义 `.p12` + `.mobileprovision`** 之间自由切换，密钥仅存于本机 iOS 钥匙串。

---

## 第六步：版本更新与 7 天续签（必看）

> [!WARNING]
> **红线警告：更新版本或 7 天续签时，绝对不要先卸载手机上的 ArmBridge！**
> 卸载会清空本地已下载的全部游戏数据和插件。请永远使用**覆盖安装**。

- **免费 Apple ID 7 天自动续签**：只要在 ArmBridge **设置 → 账号与 7 天续签** 中保持 Apple 登录有效、开启 Clash Mi，剩余有效期 ≤ 5 天时打开 App 会自动后台续签（且到期前 24 小时发送本地通知提醒）；也可在虚拟库顶部提示条或「已装管理」里点 **「一键续签」**。
- **手机端免电脑在线更新（v1.10.0-cn.49 起支持免 VPN + 4G/5G 流量）**：进入 **设置 → 关于 ArmBridge 模拟器 → 检查并在线更新（免电脑）** 即可直接经国内加速线路检查 ECDSA-P256 签名清单、下载并原地覆盖重签（纯 4G/5G 流量下仅最后 3 秒推送覆盖时开一次 5 秒飞行模式唤醒端口即可装完，100% 保留魔兽数据与插件）；也可随时用最新 `.exe` / `.pkg` / `.ipa` 覆盖安装。

---

## 常见问题 10 秒速查

<details>
<summary><b>1. 进获取源报错 <code>NSURLErrorDomain (-1009 / -1020)</code> 无网络？</b></summary>

1. 打开 iPhone **设置 → ArmBridge → 无线数据**，勾选 **「无线局域网与蜂窝数据」**。
2. 检查 Clash Mi 导入配置时是否打开了 **「不覆写（No Overwrite）」**，如未开启请重新点一次「一键导入到 Clash Mi」并保存。
</details>

<details>
<summary><b>2. 验证 Apple 账号报错 <code>503 Service Temporarily Unavailable</code>？</b></summary>

- 程序已内置 `503 / 502 / 504 / 429` 自动重试；
- 如果电脑或手机开着代理，请把 **`gsa.apple.com`（或 `apple.com`）设为直连（DIRECT）**，或换一个稳定节点后点「重试」，不要卸载手机上的应用。
</details>

<details>
<summary><b>3. 提示「开发证书名额已满（7460）」？</b></summary>

- 免费 Apple ID 同时只能保留有限张开发证书。
- 在弹窗列表中勾选 **1 张不再使用的旧证书**，点 **「撤销并继续」** 即可自动完成安装。
</details>

<details>
<summary><b>4. 超过 7 天打开闪退，或提示「未受信任的开发者」？</b></summary>

- 先检查 **设置 → 通用 → VPN 与设备管理** 中是否已点「信任」。
- 若已满 7 天失效，直接用电脑端或自签工具**覆盖安装**一次即可恢复（**切勿卸载**）。
</details>

<details>
<summary><b>5. 每日免费时长与激活码怎么看？</b></summary>

- 每日免费时长每天北京时间 `00:00` 自动重置；
- 点击首页顶栏 **「授权」** 按钮（或 **设置 → 账号与 7 天续签 → 管理授权**）即可查看剩余时长或输入激活码。
</details>

<details>
<summary><b>6. 如何校验安装包完整性（<code>SHA256SUMS.txt</code>）？</b></summary>

**Windows（PowerShell）**：
```powershell
Get-FileHash .\armbridge-compat-windows-x64-setup-*.exe -Algorithm SHA256
```

**macOS（终端）**：
```bash
shasum -a 256 armbridge-compat-macos-universal-*.pkg
```
</details>

---

## 开源许可与声明

- 基于 MIT 开源项目 [Slashplayed](https://github.com/paulstraw/slashplayed)（`Copyright (c) 2026 Straw Dynamics`）开发，完整第三方开源许可声明随安装包附带。
- 本仓库仅提供软件安装包与使用说明，不内置、不托管、不分发任何受版权保护的游戏客户端、数据包或第三方闭源资源；请仅在本人设备上运行自己合法持有的正版软件。
