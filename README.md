# EZFC｜FC27 SBC 快速求解、插件安装与收藏馆指南

## EZFC 官方网站与安装入口 / Official website and installation

EZFC（EZFC AI / EasyFC / Easy FC）的官方网站是 **[ezfc.cc](https://ezfc.cc/)**。

- **[官方安装指南](https://ezfc.cc/install/)** · **[Official installation guide](https://ezfc.cc/en/install/)** — 按设备选择正确的浏览器扩展或用户脚本 / Choose the browser extension or userscript setup for your device.
- [Chrome Web Store](https://chromewebstore.google.com/detail/ffeoagcfbajckmbamdpendnejgognipf) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/ezfc-fc27-ai-helper/) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ljcjeppdcdhgeolfgdldbfondaghjpol)
- [EZFC 主脚本 / Main userscript](https://greasyfork.org/scripts/602724) — Localization、Core、Interface Modules 是依赖库，无需单独安装。These are dependency libraries, not standalone installations.

功能和最新安装方式以官网为准。本仓库提供使用文档。The official website is the source for current features and installation instructions; this repository contains usage documentation.

**FC 27 SBC Solver, Online Templates & Gallery Guides**

[中文](#中文) · [English](#english) · [官网 / Website](https://ezfc.cc/)

## 中文

EZFC（EZ·FC / Easy FC）是用于 EA SPORTS FC 27 Ultimate Team Web App 的第三方浏览器工具。它提供 SBC 求解、在线模板导入、收藏馆评分与补全规划，以及转会市场价格和卡包管理功能。

这份指南介绍 FC27 SBC 插件的安装方式、快速求解和在线模板的使用流程，以及收藏馆评分、首拥记录与补全操作。

本仓库仅提供 EZFC 的介绍与使用文档，不包含插件、网站或服务端源码。功能、安装入口和最新说明以 [EZFC 官网](https://ezfc.cc/) 为准。

### 主要功能与教程

| 功能 | 可以做什么 | 官网教程 |
| --- | --- | --- |
| SBC 求解 | 读取挑战要求，结合已有球员及锁定、保护设置规划方案，执行前核对球员与成本。 | [SBC 求解教程](https://ezfc.cc/sbc-solver/) |
| SBC 在线模板 | 浏览在线方案，比较参考价格和已有球员，预览后导入当前 SBC。 | [在线模板导入教程](https://ezfc.cc/sbc-templates/) |
| 收藏馆 | 查看系列评分、标签加成和等级补全需求，管理首拥记录，比较选卡与换卡方案，查看购买和完成记录。 | [收藏馆评分与补全指南](https://ezfc.cc/fut-gallery/) |
| 转会市场工具 | 查看球员价格参考、目标价格和上架记录，结合 EA 交易税核对收益。 | [市场价格与转会工具](https://ezfc.cc/transfer-market/) |
| 卡包管理 | 选择卡包、安排开启顺序，查看结果并处理重复物品。 | [卡包管理教程](https://ezfc.cc/pack-opener/) |

查看 [完整功能介绍](https://ezfc.cc/features/)。

### 安装 EZFC

按设备选择对应教程，并在安装脚本的同一浏览器中打开 EA 官方 Web App。

| 设备 | 浏览器与脚本管理器 | 安装教程 |
| --- | --- | --- |
| 电脑 | Chrome 或 Edge + Tampermonkey | [电脑安装教程](https://ezfc.cc/install/) |
| Android | Firefox + Tampermonkey | [Android 安装教程](https://ezfc.cc/install/android/) |
| iPhone / iPad | Safari + Userscripts | [iPhone / iPad 安装教程](https://ezfc.cc/install/iphone/) |

1. 按教程安装并启用脚本管理器。
2. 使用官网教程中的 EZFC 安装入口，完成脚本安装与所需权限设置。
3. 登录 EA 官方 Ultimate Team Web App，刷新页面，等待 EZFC 初始化后按面板指引使用。

已安装用户可刷新 Web App 加载最新功能；如果面板没有出现，先检查脚本是否启用、站点权限及安装教程中的排查步骤。

### 普通功能与 Pro

单次 SBC 求解、在线模板导入和收藏馆评分可使用普通功能；首拥记录和选卡方案对比需要登录 EZFC 账号。Pro 提供整组规划、重复求解、模板生成、价格优化和收藏馆分组缓存等进阶功能。价格优化还需启用方案分享，具体权限与使用条件见 [官网账号与权益说明](https://ezfc.cc/account/)。

### 使用前了解

生成 SBC 方案本身不会提交球员；填入、提交和批量操作取决于具体功能与设置。请在执行前检查最终球员、锁定规则和确认提示。市场参考价格可能变化，缓存内容也不等于实时数据。

EZFC 是独立第三方工具，与 Electronic Arts 无关联，也未经其认可。使用前请阅读官网的 [服务条款](https://ezfc.cc/terms/) 与 [隐私说明](https://ezfc.cc/privacy/)，并了解其中的账号风险说明。

## English

EZFC (EZ·FC / Easy FC) is a third-party browser tool for the EA SPORTS FC 27 Ultimate Team Web App. It brings together SBC solving, online template imports, Gallery scores and completion planning, transfer market price tools, and pack management.

This guide covers installing the FC 27 Web App userscript and using its SBC solver, online templates, and Gallery tools.

This repository contains product information and user documentation only. It does not contain the source code for the plugin, website, or backend. Visit the [EZFC website in English](https://ezfc.cc/en/) for current features, installation links, and instructions.

### Features and guides

| Feature | What it helps you do | Website guide |
| --- | --- | --- |
| SBC Solver | Read challenge requirements and plan with owned players, locks, and protection settings. Review the players and costs before acting. | [SBC Solver guide](https://ezfc.cc/en/sbc-solver/) |
| Online SBC Templates | Browse solutions, compare reference prices and owned players, then preview and import a template into the current SBC. | [Online Template guide](https://ezfc.cc/en/sbc-templates/) |
| Gallery | Check collection scores, tag bonuses, and target grades; manage First Owner records; compare selections and swaps; review purchase and completion records. | [Gallery scores and completion guide](https://ezfc.cc/en/fut-gallery/) |
| Transfer Market Tools | Check player price observations, target prices, and listing records, including proceeds after EA tax. | [Transfer Market guide](https://ezfc.cc/en/transfer-market/) |
| Pack Management | Select packs, arrange the opening order, review results, and handle duplicate items. | [Pack Management guide](https://ezfc.cc/en/pack-opener/) |

See the [full feature overview](https://ezfc.cc/en/features/).

### Install EZFC

Choose the guide for your device. Open the official EA Web App in the same browser where you install the userscript.

| Device | Browser and script manager | Installation guide |
| --- | --- | --- |
| Desktop | Chrome or Edge with Tampermonkey | [Desktop installation](https://ezfc.cc/en/install/) |
| Android | Firefox with Tampermonkey | [Android installation](https://ezfc.cc/en/install/android/) |
| iPhone / iPad | Safari with Userscripts | [iPhone / iPad installation](https://ezfc.cc/en/install/iphone/) |

1. Follow the guide to install and enable your script manager.
2. Use the EZFC installation link in the website guide and complete the required setup and permissions.
3. Sign in to the official EA Ultimate Team Web App, refresh, wait for EZFC to initialize, and follow the panel instructions.

If EZFC is already installed, refresh the Web App to load the latest features. If the panel does not appear, check whether the script is enabled, review site permissions, and follow the troubleshooting steps in the installation guide.

### Free features and Pro

Single SBC solves, online template imports, and Gallery scores are available as free features. First Owner records and selection comparisons require an EZFC account. Pro adds whole-set planning, repeat solves, template generation, price optimization, and Gallery group caching. Price optimization also requires solution sharing to be enabled. See [account and feature access](https://ezfc.cc/en/account/) for current requirements.

### Before you start

Generating an SBC plan does not itself submit players. Filling, submission, and batch actions depend on the feature and settings. Review the final players, protection rules, and confirmation prompts before acting. Market reference prices may change, and cached information is not live data.

EZFC is an independent third-party tool, unaffiliated with and not endorsed by Electronic Arts. Read the website's [Terms](https://ezfc.cc/en/terms/) and [Privacy notice](https://ezfc.cc/en/privacy/), including the account risk information, before use.
