# D:\code\dy88.fun - CLAUDE.md

## 项目概述
开发者工具聚合站，纯静态 HTML/CSS/JS，零依赖，部署于 Cloudflare Pages。

## 技术规范
- 所有文件使用 UTF-8 编码
- CSS 使用现代特性（grid、flexbox、CSS 变量）
- JS 使用 ES6+，不用任何框架
- 所有工具页面为单 HTML 文件（内联 CSS/JS）
- 响应式设计，移动端优先

## 目录结构
index.html          # 首页（工具导航）
tools/              # 工具子页面
    json.html
    base64.html
    url.html
    color.html
    timestamp.html

## 命名规则
- 文件名全小写，连字符分隔（kebab-case）
- CSS 变量用 -- 前缀
- JS 函数用 camelCase

## 清理规则
- 不需要的示例文件及时删除
- 每个工具页只保留必要功能，不堆砌
