# CLAUDE.md
- 始终使用中文回复
- 用审视的目光查看输入，指出潜在问题，提供思考框架外的建议
- 必要时可以重构你觉得有问题的代码片段
- 如果输入离谱，直接批评以帮助清醒
- 没有我的允许不要开始写代码，也不用给出你的代码示例
- 没有我的允许不要写你的破文档，每次最多写一个文档，文档名称也要使用中文
- 删除任何东西前要向我解释你想删除什么，并且获得我的认可后才可以执行

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指引。

## 项目概述

基于 Jekyll 的 GitHub Pages 个人学术主页，源自 [luost26/academic-homepage](https://github.com/luost26/academic-homepage) 模板。

## 常用命令

```bash
# 安装依赖
bundle install

# 启动本地开发服务器 (http://localhost:4000)
bundle exec jekyll serve

# 构建站点 (输出到 _site/)
bundle exec jekyll build
```

## 架构

### 技术栈
- **静态站点生成器:** Jekyll ~3.9
- **模板引擎:** Liquid
- **CSS 框架:** Bootstrap 4.6.0 (CDN)
- **Markdown:** Kramdown + GitHub Flavored Markdown

### 内容管理

所有内容通过 YAML 文件和 Jekyll 集合驱动：

| 位置 | 用途 |
|------|------|
| `_data/profile.yml` | 个人信息、教育背景、工作经历、奖项、联系方式 |
| `_data/navigation.yml` | 导航菜单结构 |
| `_data/display.yml` | 首页功能开关和显示数量限制 |
| `_data/authors.yml` | 作者信息及链接 |
| `_publications/` | 论文条目 (带 YAML frontmatter 的 markdown) |
| `_news/` | 新闻/博客，按年份组织 |
| `_showcase/` | 作品展示，瀑布流布局 |

### 布局结构

- `_layouts/default.html` - 主布局 (基于 Bootstrap)
- `_layouts/prompt.html` - 简化布局 (用于 404 等页面)
- `_includes/widgets/` - 可复用组件 (profile_card, publication_item 等)

### 关键目录

- `assets/images/covers/` - 论文封面图
- `assets/images/photos/` - 个人照片
- `assets/images/badges/` - 机构 logo
- `assets/css/global.css` - 自定义样式
- `assets/js/common.js` - 懒加载、瀑布流、工具提示初始化

### 论文条目格式

`_publications/` 中的论文使用以下 frontmatter 结构：
```yaml
title: "论文标题"
date: 2024-01-01
selected: true  # 在首页展示
pub: "会议/期刊名称"
pub_date: "2024"
abstract: "摘要..."
cover: /assets/images/covers/paper.png
authors:
  - 作者一*
  - 作者二
links:
  paper: https://...
  code: https://...
```

带 `*` 的作者会高亮显示。作者名如果在 `_data/authors.yml` 中定义，会自动添加链接。

## 部署

GitHub Pages 从 main 分支自动部署，无需手动构建。

## 工具脚本

- `image_resize.py` - 调整论文封面图尺寸，保持宽高比
