<p align="center">
  <a href="#先从首页看一遍">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChenXingWeb@main/docs/showcase/readme-overview-v3.jpg" alt="辰星科技门户桌面与手机的首页实拍。桌面显示顶栏导航，手机显示折叠菜单和主题切换入口。" width="960">
  </a>
</p>

<h1 align="center"><a name="辰星科技网站前端--chenxingweb"></a><a name="辰星科技门户前端"></a><a name="-辰星科技门户"></a>🌐 辰星科技门户</h1>

<div align="center">
  <a href="#guide-4"><img alt="Vue" src="https://img.shields.io/badge/Vue-6252ac?style=flat-square"></a>
  <a href="#guide-2"><img alt="移动导航" src="https://img.shields.io/badge/%E7%A7%BB%E5%8A%A8%E5%AF%BC%E8%88%AA-087c90?style=flat-square"></a>
  <a href="#guide-6"><img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-7250bd?style=flat-square"></a>
</div>

<div align="center">

韶关市辰星信息技术有限公司的门户前端。**首页连接服务和案例，详情页展开各自内容。** 桌面能直达软件开发、智能集成和技术支持，手机通过折叠菜单找到同一批入口。

</div>

<div align="center">

[**打开门户**](https://huahua-technophile.github.io/ChenXingWeb/) · [手机布局](#手机上怎么找服务)<br>[项目说明](https://huahua-technophile.github.io/ChenXingWeb/project-intro/) · [本地开发](#本地开发) · [核对案例](#改一条案例后怎么验)

</div>

<div align="center">

<sub>两张实拍来自同一个已发布首页，分别展示桌面和手机入口。</sub>

</div>

<a name="先从首页看一遍"></a>

## 🖥️ 先从首页看一遍

**跟随这条路径**　桌面首页 → 了解更多 → 服务卡片 → 相应详情，再返回首页进入案例列表。

<div align="center">

[![辰星科技网站首页实拍，可见顶部导航和首屏的「了解更多」入口](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChenXingWeb@main/docs/showcase/homepage.webp)](https://huahua-technophile.github.io/ChenXingWeb/)

</div>

打开站点后，点「了解更多」进入首页服务区。也可以从顶部直接选择服务，再经首页预览或顶部导航进入案例。

- **看首页。** 往下滚动后会看到服务入口，之后是案例预览。[HomeView.vue](src/views/HomeView.vue)
- **找一项服务。** 从顶部打开[软件开发](src/views/SoftwareDevView.vue)、[智能集成](src/views/IntelligentIntegrationView.vue)或[技术支持](src/views/TechSupportView.vue)所对应的页面。
- **看全部案例。** 点首页的「查看所有案例」或顶部「工程案例」。[CasesView.vue](src/views/CasesView.vue)

<a name="手机上怎么找服务"></a>

<a name="guide-2"></a>

## 📱 手机上怎么找服务

<div align="center">

<a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChenXingWeb@main/docs/showcase/mobile.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/ChenXingWeb@main/docs/showcase/mobile.webp" width="280" alt="辰星科技网站手机首页实拍，右上角显示折叠菜单与主题切换入口"></a>

</div>

点图查看原尺寸。实际操作时先打开折叠菜单进入服务页，再回首页试一次「了解更多」。切换亮暗主题后，刷新页面，检查同一个浏览器是否记住选择。

<a name="页面怎么组织"></a>

## 🧩 页面怎么组织

- [App.vue](src/App.vue) 放置共用页头、当前路由页面和页脚。[路由表](src/router/index.ts) 按需加载首页、关于我们、三个服务页、案例与联系页，沿用 Vite 的部署前缀。
- 点首页的智能集成卡片时，首页把分组索引放入路由的 `tab` 参数。[智能集成页面](src/views/IntelligentIntegrationView.vue) 读取它来打开对应分组。
- [服务资料](src/assets/services.json) 和 [案例资料](src/assets/cases.json) 随前端一起构建。首页从案例文件取三条作预览，案例页读取同一份文件。
- [Header.vue](src/components/Header.vue) 维护桌面导航和折叠菜单，[ThemeToggle.vue](src/components/ThemeToggle.vue) 管理亮暗主题。

<a name="本地开发"></a>

<a name="guide-4"></a>

## 🛠️ 本地开发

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

<a name="改一条案例后怎么验"></a>

## ✅ 案例改完怎么验

🧪 **用一条具体的改动跑一遍。** 先在 [案例数据](src/assets/cases.json) 修改一个标题，再打开案例页核对。如果这条案例属于首页的三条预览，也要查看首页卡片。随后检查这三个位置。

1. **服务详情。** 从首页打开智能集成的服务卡片，确认 `tab` 参数指向预期分组。
2. **构建资源。** 构建后加载新增案例的配图，确认预览产物能找到文件。
3. **直接访问。** 发布后从首页点进案例，再用新标签直接打开地址，把两种方式的 HTTP 状态一起记下来。

<a name="pages-如何发布"></a>

<a name="guide-6"></a>

## 🚀 Pages 如何发布

[现有部署工作流](.github/workflows/deploy.yml) 构建时传入 `VITE_BASE=/ChenXingWeb/`，Vue Router 使用同一个前缀。工作流把产物中的 `index.html` 复制成 `404.html`，浏览器可通过回退页渲染栏目。直接请求栏目网址仍会返回 HTTP 404。日常浏览从[首页](https://huahua-technophile.github.io/ChenXingWeb/)进入更直观。

如果线上缺图，先用浏览器网络面板找路径。例如智能集成的「网络工程」分组引用的 `/src/assets/images/services/placeholder.jpg` 在已部署地址返回 404。

[独立项目介绍](https://huahua-technophile.github.io/ChenXingWeb/project-intro/)位于 `public/project-intro/`，Vite 会原样复制到构建产物。
