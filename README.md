<p align="center">
  <h1 align="center">🎵 周杰伦演唱会 — 官方购票网站</h1>
  <p align="center">基于 Bootstrap 5 的响应式演唱会宣传与购票单页应用</p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Bootstrap-5.0-7952B3?logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/license-MIT-green" />
</p>

---

## 🎤 项目简介

**周杰伦 2026 世界巡回演唱会（温州站）** 官方购票网站，纯前端 Bootstrap 5 单页应用。包含演唱会信息展示、艺人阵容、演出倒计时、票价选择与购票功能，适配桌面端与移动端。

---

## ✨ 功能特点

| 模块 | 说明 |
|------|------|
| 🏠 **Hero 首页** | 全屏背景大图 + 演唱会标题 + 实时倒计时 |
| 🎸 **艺人阵容** | 卡片式展示特邀嘉宾，hover 悬浮动效 |
| 📅 **演出时间** | 倒计时面板（天/时/分/秒），实时刷新 |
| ⭐ **演出介绍** | 明星图文介绍，横向排版 |
| 📋 **演出须知** | 注意事项折叠面板（Accordion） |
| 🎫 **在线购票** | 日期选择 + 票价档位（380/680/980/1280/1680/2000）+ 数量 + 总价计算 |
| 🧭 **导航栏** | 固定顶部，ScrollSpy 滚动高亮，移动端折叠菜单 |
| 🔝 **回到顶部** | 滚动一定距离后显示，平滑返回 |

---

## 🚀 快速开始

直接在浏览器打开 `new_file.html` 即可：

```bash
# 方式一：双击打开
双击 new_file.html

# 方式二：用任意 HTTP 服务器
npx serve .
# 或
python -m http.server 8080
```

无需安装任何依赖，纯静态页面。

---

## 📁 项目结构

```
周杰伦演唱会官方购票网站/
├── new_file.html          # 主页面（单文件应用）
├── css/
│   ├── bootstrap.min.css  # Bootstrap 5 核心样式
│   └── bootstrap-icons.css # Bootstrap 图标库
├── js/
│   └── bootstrap.bundle.min.js # Bootstrap 5 JS（含 Popper）
└── img/                   # 图片资源
    ├── 首页.jpg           # Hero 背景大图
    └── ...                # 艺人/演出图片
```

---

## 🎨 设计亮点

- **主题色**：红色系（`#dc3545`），呼应演唱会热烈氛围
- **视差滚动**：Hero 区域 `background-attachment: fixed`
- **毛玻璃效果**：倒计时面板 `backdrop-filter: blur(10px)`
- **平滑滚动**：`scroll-behavior: smooth` + 导航锚点
- **响应式**：Bootstrap 5 Grid 断点适配（`col-12 col-lg-8`）
- **交互动效**：导航下划线动画、卡片 hover 上浮、按钮状态切换

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| Bootstrap 5.0 | UI 框架（Grid / Navbar / Accordion / ScrollSpy） |
| Bootstrap Icons | 矢量图标 |
| CSS3 | 自定义动画、渐变、毛玻璃、响应式 |
| Vanilla JavaScript | 倒计时、购票逻辑、回到顶部 |

---

## 📄 购票逻辑

- 用户选择**日期** → 选择**票价档位** → 选择**数量**
- 系统实时计算总价：`总价 = 单价 × 数量`
- 点击「立即购买」弹出确认信息

---

## 📄 许可证

MIT License
