# 辰星科技网站前端 · ChenXingWeb

![辰星科技网站前端横幅，采用现有网站首页的画面](docs/showcase/banner.jpg)

这是韶关市辰星信息技术有限公司门户网站的前端源码。首页放了服务概览和案例预览。想了解某一类服务，可以用顶部导航进入软件开发、智能集成或技术支持页面，也可以打开工程案例。

[打开现有网站](https://huahua-technophile.github.io/ChenXingWeb/) · [查看项目介绍](https://huahua-technophile.github.io/ChenXingWeb/project-intro/) · [本地开发](#本地开发)

## 先从首页看一遍

[![辰星科技首页的实际桌面截图，含服务导航和首屏主视觉](docs/showcase/homepage.webp)](https://huahua-technophile.github.io/ChenXingWeb/)

上图是 GitHub Pages 已部署首页的桌面截图。打开站点后，点「了解更多」可跳到首页服务区，或者用导航切换栏目。小屏上，页头使用折叠菜单；亮色和暗色可用主题按钮切换，选择保存在当前浏览器中。

| 要看什么 | 从哪里进入 | 对应源码 |
| --- | --- | --- |
| 首页概览 | 首页向下看服务和案例预览 | [HomeView.vue](src/views/HomeView.vue) |
| 软件开发、智能集成、技术支持 | 顶部导航的三个服务栏目 | [软件开发](src/views/SoftwareDevView.vue)、[智能集成](src/views/IntelligentIntegrationView.vue)、[技术支持](src/views/TechSupportView.vue) |
| 工程案例 | 顶部导航或首页「查看所有案例」 | [CasesView.vue](src/views/CasesView.vue) |

## 手机上怎么找服务

<a href="https://huahua-technophile.github.io/ChenXingWeb/"><img src="docs/showcase/mobile.webp" width="270" alt="辰星科技已部署首页的手机截图，页面顶部有折叠菜单"></a>

这是已部署站点的手机截图。从折叠菜单进入服务页，或者点首页的「了解更多」到同页服务区。用同一个浏览器切换主题后再回首页，可以检查主题选择的保存和服务入口在窄屏上的表现。

## 页面怎么组织

- [App.vue](src/App.vue) 装配全站页头、当前路由页面和页脚。
- [路由表](src/router/index.ts) 定义首页、关于我们、三个服务页、案例和联系页。各页面按路由动态加载，部署时沿用 Vite 的路径前缀。
- 从首页点智能集成的服务卡片时，首页把对应分组的索引放进路由的 `tab` 参数，[集成页面](src/views/IntelligentIntegrationView.vue) 据此打开相应分组。
- [服务资料](src/assets/services.json) 与 [案例资料](src/assets/cases.json) 随源码构建。首页从案例资料中取三条作预览，案例页读取同一份文件。
- [Header.vue](src/components/Header.vue) 维护桌面与折叠导航，[ThemeToggle.vue](src/components/ThemeToggle.vue) 管理明暗主题。

## 本地开发

使用 Node.js 22 和 pnpm 10，与现有部署环境一致。在克隆后的仓库根目录运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

打开终端给出的地址，沿首页导航走一次。提交前可以构建并预览产物。

```sh
pnpm build
pnpm preview
```

`pnpm build` 执行类型检查与 Vite 构建。只查类型用 `pnpm type-check`，只生成前端产物用 `pnpm build-only`。

## 改一条案例后怎么验

1. 在 [案例数据](src/assets/cases.json)改一条条目的标题，在本地确认它仍出现在案例页。如果这一条属于首页采用的预览范围，同时检查首页卡片。
2. 从首页进入服务详情，核对「智能集成」的预选标签页。它经由路由的 tab 参数传给详情组件。
3. 运行构建并预览，查看新增图是否随打包产出。发布后从首页点击进入，再复制同一路由直接访问并记录 HTTP 状态。

## Pages 如何发布

[现有部署工作流](.github/workflows/deploy.yml) 构建时传入 `VITE_BASE=/ChenXingWeb/`。Vue Router 使用同一个前缀。构建后，工作流把 `dist/index.html` 复制到 `dist/404.html`，让浏览器在回退页中继续解析路由。当前直接请求栏目地址会返回 HTTP 404，浏览器仍可渲染栏目。浏览时可从[首页](https://huahua-technophile.github.io/ChenXingWeb/)进入。

如果在 Pages 上看到图片缺失，可以先看浏览器的网络面板。例如智能集成的「网络工程」分组有一条指向 `/src/assets/images/services/placeholder.jpg` 的占位图请求，在已部署地址返回 404。

[独立项目介绍](https://huahua-technophile.github.io/ChenXingWeb/project-intro/)位于 `public/project-intro/`，由 Vite 原样复制到构建产物。
