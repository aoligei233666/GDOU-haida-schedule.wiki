# 海大课表（GDOU Schedule）Wiki

**海大课表** 是一款面向 **广东海洋大学（GDOU）** 在校生的开源跨平台课表与教务助手，基于 **React Native 0.88 + Expo SDK 58 + TypeScript** 构建，原生支持 **Android** 与 **iOS**。

> **核心原则：凭据用完即删 · 纯客户端零服务器 · 双端纯内存 Cookie 隔离**
> 本应用无任何第三方中转或统计服务器，所有教务请求均由设备直连广东海洋大学官方域名（`*.gdou.edu.cn`）；同步完成后自动注销并彻底清除内存凭据与 Cookie，本地绝不保存账号、密码及会话态。

---

## 快速导航

| 文档 | 内容摘要 |
| --- | --- |
| **[安装与更新指南](Install-and-Update)** | Android APK 安装、iOS 侧载（Feather / 轻松签 / SideStore / AltStore / Sideloadly / TrollStore）及软件内免重签热更新 |
| **[核心功能使用指南](Feature-Guide)** | 校内外双通道无痕同步、多课切换与非本周、情侣课表、双端系统闹钟、系统日历与 `.ics`、成绩绩点仪表盘 |
| **[零留存隐私与安全架构](Zero-Retention-Privacy)** | CSPRNG AES 加密、双端内存 Cookie 池、真实四项注销回执与本地零凭据审计 |
| **[常见问题与故障排查](FAQ-and-Troubleshooting)** | 校外登录 403/MFA 排查、iOS 系统闹钟权限、Android 精确闹钟与日历兼容、作息校准 |
| **[开发与双端构建指南](Development-and-Build)** | Expo CNG 原生配置插件、离线验证套件、本地 Android 签名打包与 GitHub Actions `macos-26` CI |

---

## 最新版本亮点（v1.4.3 / Build 9）

- **双端原生系统闹钟**：
  - **Android**：早起/课前/考前闹钟直接写入手机自带「系统时钟」，同时间点自动合并星期。
  - **iOS**：原生接入 **iOS 26 `AlarmKit`** 系统级闹钟引擎（锁屏全屏响铃，穿透静音与专注模式，支持应用内逐条开关/删除）；低于 iOS 26 自动降级为每周循环系统铃声提醒。
- **双通道校外登录**：支持「极速直连（含两阶段 MFA）」与「官网无痕网页」，自动路由校园网直连（`jw.gdou.edu.cn`）与校外微门户（`wfw.gdou.edu.cn`），双端原生按路径隔离 Cookie。
- **情侣课表**：支持双人同屏、`♡ 共同没课` 空闲标记、同堂/同楼统计，提供口令互传、JSON 文件及面对面无痕代拉取三种零服务器同步方式。
- **多课点击查看 & 非本周同屏**：同槽位重叠课程可弹窗左右切换查看；非本周排课绝不计撞课，「含他周」底部细条零挤压展示课程名；支持任意空槽位手动加课。
- **软件内 GitHub 直连更新**：支持软件内直下热更包（iOS 免电脑免重签，带 SHA-256 校验与 2 次防白屏自动回滚）及安装包直下。

---

## 快速下载与订阅

- **GitHub Releases 下载页**：[https://github.com/aoligei233666/GDOU-haida-schedule/releases](https://github.com/aoligei233666/GDOU-haida-schedule/releases)
- **iOS 手机端软件源（Feather / 轻松签 / SideStore / AltStore）**：
  ```text
  https://raw.githubusercontent.com/aoligei233666/GDOU-haida-schedule/main/altstore-source.json
  ```

---

## 开源协议与免责说明

- 开源协议：[GNU General Public License v3.0 (GPL-3.0)](https://github.com/aoligei233666/GDOU-haida-schedule/blob/main/LICENSE)
- 本项目为非官方开源学习工具，与广东海洋大学官方无隶属关系。
- powered by **种果仁（aoligei233666）**
