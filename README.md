# 小程序开发实践 Wiki

> 这不是官方文档的搬运，而是一份面向**产品和研发同学**的实战指南。

## 写给谁看

| 角色 | 能从 Wiki 中获得什么 |
|------|-------------------|
| **产品经理** | 理解小程序的技术边界，知道什么需求容易做、什么需要发版，能更高效地与研发沟通 |
| **前端研发** | 快速掌握小程序特有开发模式，避开我们踩过的坑，了解云开发最佳实践 |
| **后端/全栈** | 理解云开发体系，掌握前后端联调流程 |
| **测试/运营** | 了解测试范围、数据更新机制，知道如何验证功能 |

## 核心原则

1. **只讲最关键的知识** —— 官方文档 2000 页，我们只保留实战中高频使用的 20%
2. **用真实案例说话** —— 所有经验均来自 [Infinity-Nikki-calculator](https://github.com/hettt211/Infinity-Nikki-calculator) 项目的实际开发
3. **零基础友好** —— 不需要你会 React/Vue，只需要了解基本的 HTML/CSS/JS 概念

## Wiki 共建指南

本文档使用 [Docsify](https://docsify.js.org/) 构建，所有内容均为 Markdown 文件，通过 Git 管理：

```bash
# 克隆仓库
git clone <repo-url>
cd miniapp-wiki

# 本地预览（推荐安装 docsify-cli）
npm i -g docsify-cli
docsify serve .

# 或直接打开 index.html（部分功能受限）
```

### 编辑规范

- 每篇文档聚焦一个主题，控制在 5 分钟阅读时长内
- 使用 `💡 实战经验` 标注项目真实经验
- 使用 `⚠️ 注意避坑` 标注常见陷阱
- 代码示例优先使用本项目真实代码

## 快速导航

- [🚀 快速开始](docs/01-quick-start/01-what-is-miniapp.md) —— 了解小程序基本概念，搭建开发环境
- [💻 前端基础](docs/02-frontend/01-wxml-wxss.md) —— WXML、WXSS、JS 逻辑层
- [☁️ 云开发入门](docs/03-cloud-dev/01-why-cloud.md) —— 云函数、数据库、无需服务器的后端方案
- [🔀 Git 协作](docs/04-git-workflow/01-basics.md) —— 分支管理、代码审查、冲突解决
- [🐛 调试技巧](docs/05-dev-test/02-debug-skills.md) —— 开发者工具、日志、断点调试
- [🤝 产研协作](docs/06-collaboration/01-frontend-backend.md) —— 前后端分工、数据更新、发布流程
