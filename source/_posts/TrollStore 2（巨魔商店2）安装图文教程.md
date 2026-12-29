---
title: TrollStore 2（巨魔商店2）安装图文教程
date: 2026-12-28 16:20:00
categories: [玩机教程]
tags: [iOS, TrollStore, 巨魔商店]
cover: /images/TrollStore2.jpeg
excerpt: 科普 TrollStore 2 用途、支持版本，以及使用 TrollInstallerX 的安装流程、持久化助手、常见踩坑。非越狱永久签名 IPA 教程。
---

:::warning
TrollStore 利用旧版 iOS CoreTrust 漏洞，**不是越狱**；有固定兼容范围，升级系统就会失效。仅可安装你拥有合法授权的 IPA，私自安装破解软件存在法律与安全风险，操作后果自行承担。
:::

## 一、TrollStore 2 到底有什么用
TrollStore 2，中文俗称巨魔商店 2，是基于 CoreTrust 签名漏洞的永久签名工具，**不是越狱**，不会获取完整 root，不修改系统分区结构。

核心能力：
1. **永久签名 IPA**：普通侧载（Sideloadly、AltStore）一般 7 天续签；巨魔签完的 IPA，重启手机也不会失效。
2. 安装不在 App Store 的应用、模拟器、工具类 IPA（前提是 IPA 本身合法）。
3. 自带 `ldid`，可以给应用附加权限、注入一些插件（取决于 IPA 本身）。
4. 自带 Persistence Helper（持久化助手）：用来在缓存刷新、重启后恢复巨魔签名应用的注册，防止图标灰掉打不开。

限制：
- 依赖已被苹果修补的漏洞，支持列表固定：
  - 官方范围：iOS 14.0 beta2 ~ 16.6.1、16.7 RC（Build 20H18）、iOS 17.0；**17.0.1 及以后正式版不再支持**
  - 不同芯片（A8~A17、M1/M2）对应安装方案不一样
- 不能突破所有系统沙盒限制，不等于越狱。
- 一旦升级系统，漏洞被修补，巨魔直接失效。

## 二、安装前检查清单
1. 设置 → 通用 → 关于本机，确认版本在支持列表。
2. 确认芯片/机型匹配；A11 及更早有 checkm8 硬件漏洞路径，A12+ 依赖对应漏洞安装器。
3. 备份手机重要资料。
4. 选择对应安装工具：
   - TrollInstallerX：很多 15/16 设备首选
   - TrollStar：适合部分 16.0–16.6.1
   - Misaka / TrollMisaka：KFD 漏洞路径，成功率不稳定
   - TrollRestore：用于特殊版本如 16.7 RC、iOS 17.0 等特殊场景
5. 工具来源：以项目 GitHub Releases 为准，不要随便用来路不明的在线安装网站。

## 三、通用安装流程（以 TrollInstallerX 为例）
> 流程通用参考，不同设备版本会有差异，以工具官方 README 为准。

### 步骤 1：获取并部署安装器 IPA
1. 打开官方 GitHub 发布页下载 `TrollInstallerX.ipa`。
2. 使用 Sideloadly、SideStore 等方式签名安装到 iPhone / iPad；部分版本也有 OTA 在线安装方式。
3. 如果提示开发者模式：设置 → 隐私与安全性 → 开发者模式，打开后重启设备确认。

![打开开发者模式](/img/trollstore/devmode.png)

### 步骤 2：运行 TrollInstallerX
打开桌面的 TrollInstallerX，点击 `Install TrollStore`。

![TrollInstallerX 主界面](/img/trollstore/installerx-main.png)

工具会执行漏洞利用，等待流程跑完；设备可能会 respring（桌面重载）。

### 步骤 3：选择持久化助手 Persistence Helper
弹出选择系统 App 的列表，**推荐选择「提示（Tips）」这类很少用的系统内置 App**。这个 App 以后用来刷新注册，防止巨魔安装的软件重启后打不开。

![选择 Persistence Helper](/img/trollstore/persistence.png)

### 步骤 4：打开 TrollStore，安装 ldid
桌面出现 TrollStore 图标，打开。首次启动会自动下载安装 `ldid`，这是签名必需组件，等待完成。

![ldid 安装中](/img/trollstore/ldid.png)

到这一步，TrollStore 2 本体安装完成。

### 步骤 5：测试安装 IPA
两种常用方式：
1. Safari 下载 IPA → 分享菜单 → 选择 TrollStore。
2. AirDrop 传到本机，接收后选择用 TrollStore 打开。

在弹窗点 Install，等待安装完成即可。

![IPA 通过巨魔安装](/img/trollstore/install-ipa.png)

## 四、后续维护
- 如果 App 灰色打不开：打开刚才选定的持久化 App（Tips），执行 `Refresh App Registrations`。
- 设置内可以卸载巨魔、更换持久化助手。
- 不要随意更新 iOS；更新后巨魔无法使用。

## 五、常见坑
1. 版本不在支持列表：直接无法成功，网上所谓“新版 iOS 巨魔”大多是骗局。
2. 漏洞利用失败：换对应安装器、检查系统 build 号，不要反复暴力重试。
3. 企业证书在线安装器随时失效，优先用电脑侧载 IPA 更稳。
4. 持久化助手选错常用 App，会影响原有功能。

## 六、官方链接参考
- TrollStore：https://github.com/opa334/TrollStore
- TrollInstallerX：https://github.com/alfiecg24/TrollInstallerX
- 各版本兼容表：iOS Guide 社区文档

## 七、免责声明
本文仅为技术科普教程，不鼓励安装盗版、破解类软件。修改 iOS 签名机制会带来稳定性、安全风险，操作后果自行承担。
