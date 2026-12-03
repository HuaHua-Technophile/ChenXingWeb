# 辰星科技门户网站前端 · ChenXingWeb

本仓库保存韶关市辰星信息技术有限公司门户网站的前端源码。网站展示公司介绍、软件开发、智能化集成、技术支持、项目案例与联系信息。

[访问 GitHub Pages 站点](https://huahua-technophile.github.io/ChenXingWeb/)

## 本地开发

项目使用 Vue 3、TypeScript 和 Vite。准备 Node.js 和 pnpm，在仓库根目录执行：

```sh
pnpm install
pnpm dev
```

开发地址以 Vite 在终端中的输出为准。

```sh
pnpm type-check
pnpm build
pnpm preview
```

`pnpm build` 执行类型检查和生产构建，`pnpm preview` 用于本地查看构建结果。

## 源码导航

- [`src/views`](src/views/) 包含首页、公司介绍、服务、案例与联系页面。
- [`src/router`](src/router/) 定义页面路由。
- [`src/components`](src/components/) 保存共用组件。
