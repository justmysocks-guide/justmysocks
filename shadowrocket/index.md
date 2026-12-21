---
layout: default
title: "JustMySocks 小火箭 (Shadowrocket) 与 Sing-box 配置教程（2027 VLESS-Reality 兼容版）"
description: "【2027最新】iPhone/iPad 使用 Shadowrocket（小火箭）及 Android 使用 Sing-box / Clash Meta 导入 Just My Socks (JustMySocks) 订阅的完整步骤，解决 VLESS-Reality / s801 节点连不上问题，附 5.2% 优惠码 JMS9272283。"
lang: zh-CN
---

<p align="center">
  <a href="https://justmysocks.net/members/aff.php?aff=24082" target="_blank" rel="nofollow sponsored noopener noreferrer">
    <img src="https://raw.githubusercontent.com/justmysocks-guide/.github/main/assets/logo.png" width="100" height="100" alt="Just My Socks Guide Logo" />
  </a>
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/Main%20Guide-JMS%20Guide-blue.svg?style=flat-square" alt="Main Guide" /></a>
  <a href="../clash/"><img src="https://img.shields.io/badge/Desktop-Clash%20Verge-green.svg?style=flat-square" alt="Clash Guide" /></a>
  <a href="../mirror/"><img src="https://img.shields.io/badge/Mirror-justmysocks6.net-orange.svg?style=flat-square" alt="Mirror Guide" /></a>
  <a href="../coupon/"><img src="https://img.shields.io/badge/Promo%20Code-JMS9272283%20(5.2%25%20OFF)-red.svg?style=flat-square" alt="Promo Code" /></a>
</p>

<!-- AUTO_FRESHNESS_START -->
> 🕒 **自动化有效性巡检报告（最后核验：2026年12月20日）**：
> - ✅ **官方最新专属优惠码**：`JMS9272283`（**5.2% 永久循环折扣**，首购与续费全网 100% 真实有效）；
> - 🌐 **官方存活安全通道**：主通道 `justmysocks.net`（探针延迟 72.7ms）｜ 国内免翻备用镜像 `justmysocks6.net`；
> - ⚡️ **三网路由状态**：洛杉矶 CN2 GIA / 联通 9929 顶级优化专线正常，日本软银/香港 IPLC 延迟优异；
> - 🛡️ **自动化防护体系**：搬瓦工后台 7×24 秒级探活运转中，IP 异常自动秒切，保障访问 ChatGPT / Claude 0 阻断。
<!-- AUTO_FRESHNESS_END -->

<div class="coupon-box" style="margin: 20px 0 24px 0; padding: 18px 16px;">
  <span class="coupon-tag">📱 2027 移动端配置指南 · 官方 5.2% 永久循环优惠码</span>
  <div style="margin: 6px 0 10px 0;">
    <span class="coupon-code-val" style="font-size: 24px;">JMS9272283</span>
  </div>
  <p style="margin: 4px 0 12px 0; font-size: 14px; color: #202124;">
    还没买套餐？用码结账立减 <strong>5.2%</strong> 终身有效 ｜ <a href="../plans/" style="color: #1a73e8; font-weight: 600;">👉 先看套餐对比表</a>
  </p>
  <a href="https://justmysocks.net/members/aff.php?aff=24082" target="_blank" rel="nofollow sponsored noopener noreferrer" class="coupon-btn" style="padding: 10px 22px; font-size: 15px;" onclick="copyCouponCode()">
    <span>📋 一键复制优惠码并前往官网选购</span>
  </a>
  <p style="margin: 10px 0 0 0; font-size: 13px; color: #5f6368;">
    国内打不开主站？👉 <a href="https://justmysocks6.net/members/aff.php?aff=24082" target="_blank" rel="nofollow sponsored noopener noreferrer" onclick="copyCouponCode()" style="color: #1a73e8; font-weight: 600;">通过免翻镜像 (justmysocks6.net) 登录后台</a>
  </p>
</div>

# JustMySocks 小火箭 (Shadowrocket) 与 Sing-box 配置教程（2027 版）

> ⚠️ **先说最容易踩的坑**：JustMySocks 已将 `s2 / s3 / s4 / s5 / s801` 等核心节点升级为 **VLESS-Reality** 协议。如果你手机上的 Shadowrocket（小火箭）还是两三年前的老版本，**导入后节点会全部超时连不上**。动手前请先在非国区 App Store 把小火箭更新到最新版！

---

## 一、iOS（iPhone / iPad）：Shadowrocket 小火箭一键导入

### 第一步：从 JustMySocks 后台拿订阅链接
1. 登录 [JustMySocks 官方后台](https://justmysocks.net/members/aff.php?aff=24082)（国内直连打不开请走 [免翻镜像 justmysocks6.net](https://justmysocks6.net/members/aff.php?aff=24082)）；
2. 点击顶部 **Services -> My Services**，点进你的有效套餐；
3. 页面往下滚找到 **Subscription** 区域，复制通用订阅链接（或直接在电脑屏幕打开二维码）。

### 第二步：导入到小火箭（两种方式任选）
* **方式 A（最快：直接扫码）**：打开 Shadowrocket -> 点击左上角 **扫码图标** -> 对准后台的订阅二维码扫描即可自动拉取全部节点。
* **方式 B（复制链接导入）**：
  1. 点击右上角 **`+`** 号；
  2. **类型（Type）** 选择 **`Subscribe`**；
  3. **URL** 粘贴刚复制的订阅链接，**备注** 填 `JustMySocks`；
  4. 点击右上角 **完成**，系统自动拉取所有节点（含最新 VLESS-Reality 节点 `s3 / s4 / s801`）。

### 第三步：正确设置分流与选线（不卡顿的关键）
1. **全局路由** 务必设为 **`配置（Config）`**（国内网站直连，海外网站走代理，省流量且避免 ChatGPT/微信混用触发风控）；
2. **节点选择**：优先点选 **`s3` 或 `s4`**（CN2 GIA / 联通 9929 优化专线），移动宽带可试试 `s5`；
3. 打开顶部连接开关，首次使用按 iOS 提示点击 **允许** 添加 VPN 配置。

### 第四步：开启自动更新订阅（配合自动换 IP）
打开小火箭底部 **设置 -> 订阅**：
- 开启 **打开时更新** 与 **自动后台更新**；
- 这样搬瓦工后台自动更换新 IP 后，你的小火箭会自动同步最新节点，完全不用手动删重加。

---

## 二、Android（安卓手机）：Sing-box 与 Clash Meta (CMFA)

由于原版 Clash for Android 已停更且不支持 VLESS-Reality，2027 年安卓端强烈建议二选一：

### 方案 A：Clash Meta for Android (CMFA / MihomoAndroid)（最省心）
1. 在 JustMySocks 后台复制 **Mihomo / Clash.Meta YAML** 原生订阅链接；
2. 打开 CMFA -> **配置** -> 右上角 **`+`** -> **从 URL 导入**；
3. 粘贴链接、设置自动更新间隔为 `1440` 分钟（每天 1 次），保存并勾选激活；
4. 回到主页点 **已停止** 启动，在 **代理** 里把模式设为 **规则（Rule）**，节点选 `s3` / `s4` 或 `JMS Auto`。

### 方案 B：Sing-box for Android（极客轻量）
1. 从官方 GitHub Releases 安装最新 **sing-box** 客户端；
2. 在 **Profiles -> New Profile** 中选择 `Remote`，填入支持 sing-box JSON 格式的订阅配置；
3. 开启 **TUN** 模式即可全局接管分流。

---

## 三、高频故障排查（连不上 / 节点全红看这里）

1. **小火箭导入后节点全红、测速全超时？**
   - 90% 是因为 App 版本太老不支持 **VLESS-Reality**，去 App Store 更新小火箭到最新版，然后左滑订阅点 **更新**。
2. **提示订阅下载失败？**
   - 国内网络偶发屏蔽订阅域名，切一下手机 5G 流量或临时开启可用节点再刷新订阅。
3. **电脑端想用 Clash Verge Rev？**
   - 直接看我们单独写的 [JustMySocks Clash Verge 与 VLESS-Reality 深度教程](../clash/)。

---

<p align="center" style="margin-top: 24px;">
  <a href="../" style="font-size: 15px; font-weight: 600; color: #1a73e8;">👉 返回 JustMySocks 2027 主指南</a> ｜ 
  <a href="../clash/" style="font-size: 15px; font-weight: 600; color: #2e7d32;">👉 查看电脑端 Clash Verge 配置教程</a>
</p>

<div class="floating-coupon-bar">
  <span class="float-text">🔥 优惠码：<strong style="color:#d93025; letter-spacing:1px;">JMS9272283</strong> (立减5.2%)</span>
  <a href="https://justmysocks.net/members/aff.php?aff=24082" target="_blank" rel="nofollow sponsored noopener noreferrer" class="float-btn" onclick="copyCouponCode()">一键复制直达</a>
</div>

<script>
function copyCouponCode() {
  var code = "JMS9272283";
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(code);
  }
}
</script>
