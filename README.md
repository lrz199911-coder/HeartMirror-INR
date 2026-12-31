<h1 align="center">心镜 INR · HeartMirror INR（华法林 Tracker）</h1>

<p align="center">
  <b>A 100% local-first native iOS Warfarin &amp; INR tracker crafted for prosthetic heart valve patients and long-term anticoagulation users.</b><br/>
  <sub>专为人工心脏瓣膜术后及长期服用华法林（Warfarin）人群打造的纯本地原生 iOS 抗凝管理助手 · Apple App 已备案，上架中。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/App%20Store-Filing%20Approved%20%7C%20%E5%B7%B2%E5%A4%87%E6%A1%88%E4%B8%8A%E6%9E%B6%E4%B8%AD-10B981?style=for-the-badge&logo=appstore&logoColor=white" alt="App Store Launching" />
  <img src="https://img.shields.io/badge/iOS-16.0%2B%20%7C%20iOS%2026%20Liquid%20Glass-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 16+ Liquid Glass" />
  <img src="https://img.shields.io/badge/SwiftUI-Zero%203rd--Party%20Deps-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Native SwiftUI" />
  <img src="https://img.shields.io/badge/Languages-ZH%20%7C%20EN%20%7C%20JA%20%7C%20FR%20%7C%20DE-06B6D4?style=for-the-badge" alt="5 Languages" />
  <img src="https://img.shields.io/badge/License-Proprietary%20(Showcase%20Only)-64748B?style=for-the-badge" alt="Closed Source Showcase" />
</p>

<p align="center">
  <a href="#-english">English</a> •
  <a href="#-中文说明">中文说明</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase-dark.jpg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase-light.jpg">
    <img alt="HeartMirror INR Showcase" src="./assets/showcase-light.jpg" width="100%">
  </picture>
</p>

---

## 🌍 English

### Motivation
Patients on long-term Warfarin therapy navigate high-stakes details every single day: alternating tablet doses down to **1/4-tablet increments**, double-checking whether last night's dose was taken, converting between regional tablet strengths (`2.5 mg` / `3 mg` / `5 mg`), and digging through scattered notes or chat logs for past INR labs before a clinic visit.

Generic pill-reminder apps rarely understand **1/4-tablet splitting** or **therapeutic INR target ranges**, and many force cloud accounts or clutter the screen with ads. **HeartMirror INR** was built with a single philosophy: **a restrained, medically conscientious, 100% offline native iOS tool** that turns complex anticoagulation tracking into calm, glanceable clarity.

> Currently in **Private Beta** with testers across **China, Europe, and North America**. **Apple App Store ICP filing is approved — currently launching on the App Store.** *(This repository is a product showcase only; source code is proprietary and not published.)*

### ✨ Core Capabilities

#### 1. Rigorous INR Status & True Trend Tracking
- **Target Range Clarity**: Configure personalized upper/lower INR bounds (e.g., `1.8–2.2`) based on valve type and physician guidance, with instant range status on the home view (*In Range / Below / Above*).
- **Strict Linear Trend Charts**: Renders exact straight-line point-to-point segments using `Swift Charts` — **deliberately avoiding spline smoothing** that could visually hallucinate false peaks or valleys — complete with Y-axis ticks, target-band shading, and touch-to-scrub inspection.
- **Multi-Horizon Comparison**: View the last 5 readings, 1M, 3M, 6M, or full history, plus automatic pre/post-adjustment INR comparison after your latest dosage change.

#### 2. Quarter-Tablet Warfarin Scheduling & Safeguarded Monthly Calendar
- **1/4-Tablet Precision**: Supports `0–4` tablets in `0.25`-tablet steps for alternating weekly regimens, displayed as either tactile tablet visuals or compact numeric badges.
- **Historical Dose Freeze Protection**: Updating a recurring weekly dose only takes effect from today onward — past weeks and historical calendar logs stay frozen and intact, never retroactively rewritten.
- **Anti-Accidental-Tap Calendar**: Top-mounted Lock / Unlock toggle prevents unintended edits while browsing; once unlocked, tap to backfill or long-press to edit daily dose & timestamp.

#### 3. Zero-Miss Reminders & Custom INR Check Cycles
- **Safe Check-In & Cross-Midnight Guard**: Supports Tap-to-Confirm or Long-Press-to-Confirm. If an evening user checks in between `00:00–04:00` with last night's dose still unlogged, HeartMirror proactively asks whether to attribute it to **Last Night** or **Today**.
- **Multi-Channel Escalation**: Local scheduled notifications + persistent unlogged follow-up reminders, optional sync to Apple **Reminders** (bridging iCloud & Apple Watch), and one-tap jump to the system Clock app.
- **Flexible Lab Intervals**: Presets for `3 / 5 / 7 / 14 / 30` days plus custom `1–60` day cycles; logging a new INR automatically rolls the next test date forward with day-before and morning-of reminders.

#### 4. Offline History Import & 30-Second Doctor Visit Summary
- **Offline Notes & Lab Screenshot OCR**: Built-in natural-language parser and on-device Apple `Vision` OCR import colloquial notes (e.g., `2颗1/4`, `1颗半`) or lab report screenshots completely offline.
- **30-Second Clinician Summary**: One-tap clinical brief compiling recent INR trajectory, 14-day average Warfarin dose, missed-dose count, and pre/post-adjustment comparisons — shareable as plain text or a crisp summary image.
- **Vitamin K & Drug Interaction Reference**: Built-in offline lookup for high/medium/low Vitamin K foods and common Warfarin-interacting medications.

#### 5. Local-First Privacy, 5 Languages & Native Craft
- **100% On-Device**: Zero cloud servers, zero accounts, zero analytics or tracking SDKs; full `.json` backup and device-transfer restore.
- **Global Formulations & 5 Languages**: Supports major international Warfarin brands/strengths and switches seamlessly across **简体中文 / English / 日本語 / Français / Deutsch**.
- **Native Apple Ecosystem Polish**: Home Screen widgets (`WidgetKit`), accessible large-text mode for older adults, Dark & Light themes, and full adaptation from **iOS 16.0+** through **iOS 26 Liquid Glass**.

### 🛠️ Tech Stack
- **100% Native Apple Frameworks**: `SwiftUI` · `Swift Charts` · `WidgetKit` · `UserNotifications` · `Vision` (On-device OCR)
- **Third-Party Dependencies**: **Zero**
- **Minimum OS**: iOS 16.0+

### ⚕️ Medical Disclaimer
HeartMirror INR is strictly a personal anticoagulation logging and medication reminder tool. It does **not** provide medical diagnosis, treatment, or dosing prescriptions. Always follow your cardiothoracic surgeon or anticoagulation specialist for any Warfarin dosage adjustment, interruption, or bridging protocol.

---

## 🇨🇳 中文说明

### 创作初衷
长期服用华法林的患者每天都在面对几件极细碎却不容出错的事：药片常常需要精确到 **1/4 片** 交替服用、忘记昨晚到底吃没吃、换算不同品牌规格（2.5 mg / 3 mg / 5 mg）容易算错、复查时翻找散落在微信和备忘录里的历史 INR 数值……

市面上的通用吃药提醒 App 往往不懂「1/4 片切药」和「INR 目标区间」，要么广告繁杂，要么强迫注册账号上传健康隐私。**心镜 INR** 的出发点很简单：**做一个足够克制、足够严谨、100% 离线存本地的原生 iOS 工具**，把复杂的抗凝记录变成抬眼可知的日常。

> 目前已在**中国、欧洲与北美三洲**真实用户中开展内测，支持五语切换与全球主流华法林剂型；**已完成 Apple App 备案，正在上架 App Store**。（本仓库仅作闭源产品展示，不公开源码。）

### 核心功能
1. **INR 状态与真实趋势追踪**：个人目标区间可视化（如 `1.8–2.2`）；严格直线连点折线图（绝不用易虚构波峰/波谷的平滑插值），支持近 5 次 / 1 月 / 3 月 / 半年 / 全量趋势与最近调量前后对比。
2. **精细化华法林排药与防误触月历**：0–4 片、最小 `1/4` 片步进交替计划；**历史剂量冻结保护**（修改周计划仅从今日起生效，绝不篡改历史）；顶部锁定/解锁开关防误触。
3. **防漏服提醒与跨零点归属确认**：支持轻点/长按确认；晚间用户在凌晨 `0:00–04:00` 打卡且昨晚未服时，自动询问「补记昨晚」还是「记为今日」；支持同步 iPhone「提醒事项」（联动 Apple Watch）及 1–60 天自定义 INR 复查周期。
4. **离线导入与医生 30 秒复诊速览**：内置本地文本解析 + `Vision` 离线 OCR 导入备忘录与化验单截图；一键生成医生 30 秒复诊摘要长图/文本，附带维生素 K 与相互作用药物速查。
5. **Local-First 隐私与五语原生体验**：100% 本地存储、无账号无追踪 SDK、支持 `.json` 一键备份恢复；支持 **简体中文 / English / 日本語 / Français / Deutsch** 五语切换、WidgetKit 小组件、长辈大字模式，兼容 iOS 16.0+ 并适配 **iOS 26 Liquid Glass**。

### 技术栈
- **框架**：100% 原生 `SwiftUI` + `Swift Charts` + `WidgetKit` + `UserNotifications` + `Vision`（离线 OCR）
- **依赖**：零第三方库，纯原生轻量构建
- **系统要求**：iOS 16.0 及以上

### 医疗免责声明
心镜 INR 仅用于个人抗凝记录与服药提醒，不构成任何医疗诊断、治疗或处方建议。任何华法林剂量调整、停药或桥接方案，请务必遵照心外科或抗凝专科医师指导。

---

*Crafted by **Pengduo Li (Ethan Lee)** · PhD Candidate in Optical Engineering & Integrated Circuits @ HIT Shenzhen · Apple Developer · **μ² Studio** (`Solid in Science. Fluid in Design.`).*
