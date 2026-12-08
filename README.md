<div align="center">

<img src="assets/logo.svg" width="88" height="88" alt="Quick Link Menu Logo" />

# Quick Link Menu

**Windows 版 Antigravity 快捷文件与链接右键卡片插件**

[![Version](https://img.shields.io/badge/Version-v1.2.0-2563EB?style=flat-square)](https://github.com/xiyanzb/antigravity-quick-link-menu/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0EA5E9?style=flat-square)](#环境要求)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-16A34A?style=flat-square)](https://nodejs.org/)
[![Antigravity](https://img.shields.io/badge/Antigravity-Plugin%20%2B%20MCP%20App-6366F1?style=flat-square)](#快速安装)

[下载最新版 Release](https://github.com/xiyanzb/antigravity-quick-link-menu/releases/latest) · [功能一览](#核心功能) · [4 套布局](#4-套可切换布局与内置看图框) · [快速安装](#快速安装) · [问题反馈](#作者与反馈)

<br />

<img src="assets/preview.jpg" width="860" alt="Quick Link Menu 效果预览" />

</div>

---

## 简介

在 Antigravity 日常使用中，对话里经常会输出本地文件路径（图片、APK、视频、安装包、文档、压缩包等）或网页链接。

**Quick Link Menu** 为 Antigravity 提供内嵌于对话流与侧边栏的快捷操作卡片：
- **右键智能识别类型**：一键将真实图片或文件本体写入 Windows 剪贴板，切到微信、QQ、桌面或文件夹直接 `Ctrl+V` 发送/粘贴；也能一键在资源管理器中精准定位并高亮选中文件。
- **内置原生看图框 + 4 套可切换布局**：图片列表直接显示真实缩略图，单击即在卡片内打开高清看图器（支持缩放、平移、多图切换与一键复制），并支持在 **A / B / C / D 四套完整卡片布局**间实时切换并记住偏好。
- **双主题切换**：支持浅色 / 深色一键切换，与 4 套布局自由组合。
- **自动防遗漏机制**：内置规则与 `Stop Hook` 自动检测，回复包含文件或网址时自动附带快捷卡片。

---

## 4 套可切换布局与内置看图框

点击卡片右上角的 **「样式 A」** 按钮即可实时切换整套布局（自动保存偏好，下次新卡片沿用）：

| 布局 | 形态说明 | 适用场景 |
| :--- | :--- | :--- |
| **样式 A（默认）** | 统一列表 + 图片真实小缩略图 + 行尾「预览」按钮，点图弹出内置高清看图框 | 兼顾紧凑与直观，日常通用首选 |
| **样式 B** | 上图下表分区排版：上方横向大缩略图画廊，下方文件与链接列表（无图自动收起） | 一次生成多张图片并夹杂文件/链接时最清爽 |
| **样式 C** | 列表行内直接展开看图：点击图片在当前行下方平滑展开预览框与操作条 | 需要一边看图一边对照上下其他文件时 |
| **样式 D** | 左右分栏看图：左侧混排列表，右侧固定实时大图预览窗（无图自动退回单栏） | 宽屏连续翻看多张生成图 |

**内置原生看图框能力**：鼠标滚轮缩放（50%–400%）、双击切换缩放、放大后拖拽平移、`← / →` 切换多图、`Esc` 返回列表，以及一键「复制图片」「定位文件」「系统打开」。

---

## 核心功能

### 1. 智能右键菜单（也支持点击行尾 `⋯` 打开）

| 文件 / 链接类型 | 常见扩展名 | 右键弹出菜单 |
| :--- | :--- | :--- |
| **图片** | `.png` `.jpg` `.jpeg` `.webp` `.gif` `.bmp` | **内置看图** · **复制图片**（同时写入位图与文件，支持直接 `Ctrl+V` 贴图发送） · 复制路径 · 定位到文件当前位置 · 系统打开 |
| **APK** | `.apk` `.aab` `.xapk` | **复制 APK**（复制真实文件本体，可直接 `Ctrl+V` 发送） · 复制路径 · 定位到文件当前位置 · 打开文件 |
| **视频** | `.mp4` `.mov` `.mkv` `.avi` `.webm` | **复制视频** · 复制路径 · 定位到文件当前位置 · 打开文件 |
| **程序 / 安装包** | `.exe` `.msi` `.bat` `.ps1` | **复制程序 / 复制安装包** · 复制路径 · 定位到文件当前位置 · 打开文件 |
| **文档 / 压缩包** | `.pdf` `.docx` `.xlsx` `.md` `.zip` `.rar` `.7z` | **复制文档 / 复制压缩包** · 复制路径 · 定位到文件当前位置 · 打开文件 |
| **其他文件 / 文件夹** | 任意本地文件或目录 | **复制文件 / 复制文件夹** · 复制路径 · 定位到文件当前位置 · 打开 |
| **网页链接** | `http://` `https://` | **复制链接** · **用浏览器打开** |

### 2. 左键单击
- **图片**：按当前所选布局打开内置原生看图框 / 展开行内预览 / 切换右侧预览窗。
- **其他本地文件**：调用 Windows 默认关联程序打开（文件夹则在资源管理器中打开）。
- **网页链接**：使用系统默认浏览器打开。

### 3. 对话卡片 + 侧边栏历史面板
- **对话内嵌卡片**：每次回复涉及文件或网址时自动呈现，紧跟消息下方，不打断阅读。
- **侧边栏 / 左侧全局面板**：在侧边栏 `+` 菜单或左侧栏打开 **「快捷文件与链接」**，支持按关键词搜索及按「图片 / APK / 视频 / 文件 / 网址」分类筛选整场会话记录。

---

## 环境要求

- 操作系统：**Windows 10 / 11**
- 运行环境：**Node.js v18+**（[前往官网下载](https://nodejs.org/)）

---

## 快速安装

### 方式一：下载 Release 一键安装（推荐）

1. 前往 [**Releases 页面**](https://github.com/xiyanzb/antigravity-quick-link-menu/releases/latest) 下载 `quick-link-menu-v1.2.0.zip`；
2. 将压缩包完整解压到任意目录；
3. 双击运行 **`一键安装.bat`**（自动检测本机 Node.js 并将插件安装至 `%USERPROFILE%\.gemini\config\plugins\quick-link-menu\`，支持直接覆盖升级旧版）；
4. **无需重启 Antigravity**，新开对话或下一轮消息中自动生效。

### 方式二：手动安装

将解压后的 `quick-link-menu` 整个文件夹复制到以下目录即可：

```text
%USERPROFILE%\.gemini\config\plugins\quick-link-menu\
```

> 提示：在 Windows 文件资源管理器地址栏直接粘贴 `%USERPROFILE%\.gemini\config\plugins` 回车即可直达插件目录。

### 方式三：交给 Antigravity 自动安装（最省心）

如果不熟悉手动解压或路径配置，下载好 `quick-link-menu-v1.2.0.zip` 后，直接将压缩包拖入 Antigravity 对话框（或把文件路径发给它），附上一句话即可：

> 「请帮我解压并安装这个 Antigravity 插件压缩包。」

Antigravity 会自动完成解压、检测本机 Node.js 环境并部署到插件目录，全程无需手动操作，下一轮对话即可生效。

### 关闭与卸载

在 Antigravity 的 **Skills & Customizations（插件管理）** 页面中即可一键关闭或卸载；也可以直接删除 `%USERPROFILE%\.gemini\config\plugins\quick-link-menu` 文件夹。

---

## 常见问题

<details>
<summary><b>安装前已经打开的老对话里没有出现卡片怎么办？</b></summary>
<br />
新装插件会在新对话或下一轮刷新工具列表时加载生效；如果是安装前已打开的旧对话，在里面继续发送一条消息或新开一个对话即可正常触发。
</details>

<details>
<summary><b>运行一键安装时提示未检测到 Node.js 怎么办？</b></summary>
<br />
请先前往 <a href="https://nodejs.org/">Node.js 官网</a> 安装 LTS 版本，安装完成后重新双击运行 <code>一键安装.bat</code> 即可。
</details>

---

## 作者与反馈

<div align="left">

| 联系方式 | 详情 |
| :--- | :--- |
| **作者昵称** | **兮颜** |
| **GitHub 主页** | [https://github.com/xiyanzb](https://github.com/xiyanzb) |
| **QQ** | `1667951948` |
| **电子邮箱** | `1667951948@qq.com` |

</div>

> **反馈说明**：使用过程中如果遇到任何 **Bug**，或者有新的**功能建议与优化想法**，欢迎随时通过 **QQ（1667951948）** 联系我、发送邮件至 **1667951948@qq.com** 反馈，或者直接在本仓库提交 [Issue](https://github.com/xiyanzb/antigravity-quick-link-menu/issues)！
