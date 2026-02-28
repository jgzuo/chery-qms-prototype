# Q-Galaxy 质量管理系统原型

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://jgzuo.github.io/chery-qms-prototype/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> 奇瑞汽车质量管理系统（Q-Galaxy）HTML 交互原型

## 在线预览

🔗 **https://jgzuo.github.io/chery-qms-prototype/**

## 项目简介

Q-Galaxy 是专为奇瑞汽车打造的质量管理系统（QMS）原型设计，采用现代化 UI 设计理念，提供专业、淡雅、高级的视觉体验。

### 核心功能模块

| 模块 | 描述 | 页面 |
|------|------|------|
| 🏠 **首页** | 系统仪表盘与快捷入口 | [index.html](https://jgzuo.github.io/chery-qms-prototype/index.html) |
| 📋 **日清任务** | 日常质量任务管理与跟踪 | daily-clear-list/detail/create |
| 🔍 **缺陷线索** | 缺陷线索收集与评估 | clue-list/detail/create |
| 🔐 **漏洞管理** | 安全漏洞发现与修复跟踪 | loophole-list/detail/create |
| 📚 **知识库** | 质量知识沉淀与分享 | knowledge-list/detail/create |
| 🔄 **复盘管理** | 质量问题复盘与经验总结 | review-list/detail/create |
| 📢 **横展管理** | 问题横展计划与执行跟踪 | deploy-list/detail/create |
| 📊 **QLC 管理** | 质量生命周期闭环管理 | qlc-dashboard/detail/create |
| ⚠️ **问题改进** | 质量问题提报与改进跟踪 | issue-list/detail/create |
| 📈 **统计报表** | 多维度质量数据分析 | report-dashboard + 4 个详细报表 |

## 技术栈

- **HTML5** - 语义化标记
- **Tailwind CSS** - 实用优先的 CSS 框架
- **Alpine.js** - 轻量级响应式框架
- **Lucide Icons** - 精美图标库
- **Google Fonts** - Noto Sans SC / Noto Serif SC

## 设计规范

### 色彩系统

```
主色调：
- 主色: #4A6CF7 (靛蓝)
- 成功色: #10B981 (翠绿)
- 警告色: #F59E0B (琥珀)
- 危险色: #EF4444 (朱红)

背景色：
- 页面背景: #F8FAFC (极淡灰蓝)
- 卡片背景: #FFFFFF (纯白)
- 侧边栏: #1E293B (深 slate)
```

### 设计特点

- 🎨 **淡雅高级** - 灰白色调为主，靛蓝点缀
- 💎 **毛玻璃效果** - 现代化视觉层次
- ✨ **微交互动画** - 流畅的用户体验
- 📱 **响应式设计** - 适配多种屏幕尺寸

## 项目结构

```
chery-qms-prototype/
├── index.html              # 系统首页
├── login.html              # 登录页面
├── dashboard.html          # 仪表盘
├── design-system.md        # 设计系统文档
│
├── daily-clear-*.html      # 日清任务模块
├── clue-*.html             # 缺陷线索模块
├── loophole-*.html         # 漏洞管理模块
├── knowledge-*.html        # 知识库模块
├── review-*.html           # 复盘管理模块
├── deploy-*.html           # 横展管理模块
├── qlc-*.html              # QLC 管理模块
├── issue-*.html            # 问题改进模块
│
├── report-dashboard.html   # 统计报表首页
├── report-distribution.html # 问题分布分析
├── report-trend.html       # 趋势分析
├── report-response.html    # 响应时效分析
└── report-performance.html # 人员绩效分析
```

## 快速开始

### 在线访问

直接访问 GitHub Pages 地址即可预览：

```
https://jgzuo.github.io/chery-qms-prototype/
```

### 本地运行

1. 克隆仓库

```bash
git clone https://github.com/jgzuo/chery-qms-prototype.git
cd chery-qms-prototype
```

2. 使用本地服务器打开（推荐）

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve

# PHP
php -S localhost:8000
```

3. 浏览器访问 `http://localhost:8000`

## 页面导航

原型采用统一的侧边栏导航设计，主要入口：

- **首页** - 系统概览与快捷入口
- **日清任务** - 质量日清工作流
- **质量运营**
  - 缺陷线索
  - 漏洞管理
  - 知识库
  - 复盘管理
- **横展管理** - 问题横向展开跟踪
- **QLC 管理** - 质量生命周期闭环
- **问题改进** - 问题提报与处理
- **统计报表** - 数据分析与可视化

## 主要特性

### 列表页面
- 🔍 高级筛选与搜索
- 📊 数据排序与分页
- ✏️ 快捷操作按钮
- ➕ 新建功能入口

### 详情页面
- 📄 完整信息展示
- 📝 处理记录时间轴
- 💬 评论与讨论区
- 📎 附件管理

### 创建/编辑页面
- 🎯 表单验证
- 📅 日期选择器
- 🏷️ 标签选择
- 📤 文件上传

### 报表页面
- 📈 可视化图表
- 📊 多维度分析
- 🎯 关键指标卡片
- 📋 详细数据表格

## 浏览器支持

- Chrome / Edge (推荐)
- Firefox
- Safari
- 现代移动端浏览器

## 更新日志

### 2026-02-28
- ✅ 初始版本发布
- ✅ 完成 11 个功能模块原型
- ✅ 37 个 HTML 页面
- ✅ GitHub Pages 部署

## 贡献指南

本项目为原型设计用途，欢迎提出建议和改进意见。

## 许可证

[MIT](LICENSE) © 奇瑞汽车

---

<p align="center">
  <sub>Built with ❤️ for Chery Automobile</sub>
</p>
