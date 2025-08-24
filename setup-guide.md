# React Console 工程

<!-- 学习 https://github.com/condorheroblog/react-antd-admin   https://github.com/sunhaoxiang/pure-admin-react  -->
<!-- https://medium.com/@cristafovici.den/master-data-fetching-with-axios-and-react-query-in-2024-part-1-7b10c5909eb1 -->

## 环境准备

- 安装通过 `nvm`、`volta` 或者直接按照 node 最新 LTS 版本
- 安装 pnpm
- 安装 VSCode
  - ESLint
  - Tailwind CSS IntelliSense
  - ...

### 技术栈选择

- 基础框架：Vite + React + Typescript
- 路由方案：React Router
- 状态管理：Zustand
- 数据获取：Fetch/Axios + SWR/React Query
- CSS 方案：Tailwind + CSS Module
- UI 组件库：Ant Design

### 文件夹结构

- src
  - main.tsx 项目入口
  - global.css 全局样式文件
  - assets
  - pages

## 安装项目

<!-- 准备一个种子项目，后续不需要手动操作 -->

`pnpm create vite`

选择 React -> Typescript + swc

<!-- 配置 eslint、prettier、editorconfig -->

<!-- 配置 commitlint、husky -->

`pnpm add zustand`

`pnpm add tailwindcss @tailwindcss/vite`

到 vite.config.ts 添加 tailwindcss 插件
到 global.css 添加 tailwind

`pnpm add antd @ant-design/icons`

配置基础布局、颜色主题

`pnpm add react-router`

配置路由

`pnpm add axios`

封装请求拦截

