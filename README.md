<a name="辰星科技网站前端--chenxingweb"></a>

# 辰星科技门户前端

[![辰星科技门户网站项目横幅，右侧为实际发布的首页](docs/showcase/banner.jpg)](https://huahua-technophile.github.io/ChenXingWeb/project-intro/)

**韶关市辰星信息技术有限公司的门户网站前端。** 首页先介绍服务，再预览工程案例。服务有三个独立页面，分别是软件开发、智能集成与技术支持。

[🌐 打开网站](https://huahua-technophile.github.io/ChenXingWeb/) · [📱 手机布局](#手机上怎么找服务)

[🛠️ 本地开发](#本地开发) · [项目介绍](https://huahua-technophile.github.io/ChenXingWeb/project-intro/) · [案例核对](#改一条案例后怎么验)

## 先从首页看一遍

[![辰星科技网站首页实拍，可见顶部导航和首屏的「了解更多」入口](docs/showcase/homepage.webp)](https://huahua-technophile.github.io/ChenXingWeb/)

打开站点后，点「了解更多」进入首页服务区。也可以从顶部直接选择服务，再经首页预览或顶部导航进入案例。

- **看首页。** 往下滚动后会看到服务入口，之后是案例预览。[HomeView.vue](src/views/HomeView.vue)
- **找一项服务。** 从顶部打开[软件开发](src/views/SoftwareDevView.vue)、[智能集成](src/views/IntelligentIntegrationView.vue)或[技术支持](src/views/TechSupportView.vue)所对应的页面。
- **看全部案例。** 点首页的「查看所有案例」或顶部「工程案例」。[CasesView.vue](src/views/CasesView.vue)

## 手机上怎么找服务

<a href="docs/showcase/mobile.webp"><img src="docs/showcase/mobile.webp" width="280" alt="辰星科技网站手机首页实拍，右上角显示折叠菜单与主题切换入口"></a>

点图查看原尺寸。实际操作时先打开折叠菜单进入服务页，再回首页试一次「了解更多」。切换亮暗主题后，刷新页面，检查同一个浏览器是否记住选择。

## 页面怎么组织

- [App.vue](src/App.vue) 放置共用页头、当前路由页面和页脚。[路由表](src/router/index.ts) 按需加载首页、关于我们、三个服务页、案例与联系页，沿用 Vite 的部署前缀。
- 点首页的智能集成卡片时，首页把分组索引放入路由的 `tab` 参数。[智能集成页面](src/views/IntelligentIntegrationView.vue) 读取它来打开对应分组。
- [服务资料](src/assets/services.json) 和 [案例资料](src/assets/cases.json) 随前端一起构建。首页从案例文件取三条作预览，案例页读取同一份文件。
- [Header.vue](src/components/Header.vue) 维护桌面导航和折叠菜单，[ThemeToggle.vue](src/components/ThemeToggle.vue) 管理亮暗主题。

## 本地开发

使用 Node.js 22 与 pnpm 10。在克隆后的仓库根目录运行以下命令。

~~~sh
pnpm install --frozen-lockfile
pnpm dev
~~~

打开终端给出的地址，按上面的入口浏览服务区与案例。准备提交时，可以构建并预览产物。

~~~sh
pnpm build
pnpm preview
~~~

`pnpm build` 同时执行类型检查和 Vite 构建。只检查类型时运行 `pnpm type-check`，只生成静态产物时运行 `pnpm build-only`。

## 改一条案例后怎么验

🧪 **用一条具体的改动跑一遍。** 先在 [案例数据](src/assets/cases.json) 修改一个标题，再打开案例页核对。如果这条案例属于首页的三条预览，也要查看首页卡片。随后检查这三个位置。

1. **服务详情。** 从首页打开智能集成的服务卡片，确认 `tab` 参数指向预期分组。
2. **构建资源。** 构建后加载新增案例的配图，确认预览产物能找到文件。
3. **直接访问。** 发布后从首页点进案例，再用新标签直接打开地址，把两种方式的 HTTP 状态一起记下来。

## Pages 如何发布

[现有部署工作流](.github/workflows/deploy.yml) 构建时传入 `VITE_BASE=/ChenXingWeb/`，Vue Router 使用同一个前缀。工作流把产物中的 `index.html` 复制成 `404.html`，浏览器可通过回退页渲染栏目。直接请求栏目网址仍会返回 HTTP 404。日常浏览从[首页](https://huahua-technophile.github.io/ChenXingWeb/)进入更直观。

如果线上缺图，先用浏览器网络面板找路径。例如智能集成的「网络工程」分组引用的 `/src/assets/images/services/placeholder.jpg` 在已部署地址返回 404。

[独立项目介绍](https://huahua-technophile.github.io/ChenXingWeb/project-intro/)位于 `public/project-intro/`，Vite 会原样复制到构建产物。
