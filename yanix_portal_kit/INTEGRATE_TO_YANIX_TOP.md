# Yanix 实训书院（`yanix.top`）—《Web 前端开发（HTML5 + CSS3）》一键正式上架对接包

本目录已严格对照 `https://yanix.top` 现有书架结构（参考 `python-cases-v2`、`linux-server-v2`、`network-security-protocol`）备齐全部正式上架所需文件与配置，**彻底告别「即将上架」**。

## 1. 静态成品直挂方案（推荐 · 零代码冲突、30 秒完成）

1. 将本仓库（`https://github.com/XxX234-hub/yanix-web-html5-css3`）根目录除 `yanix_portal_kit/` 与 `.git/` 外的全部静态构建产物，完整复制到 `yanix.top` 主站源码的 `public/books/web-html5-css3/` 目录中（本书已使用 `base: './'` 相对路径，天然支持挂载在任意子目录！）。
2. 将本目录下的视觉资产复制到主站 `public/media/` 对应位置：
   - `yanix_portal_kit/media/portals/imax_web_html5_bg.webp` → `public/media/portals/imax_web_html5_bg.webp`（专属 IMAX 传送门开屏背景）
   - `yanix_portal_kit/media/books/3d/web_html5_css3.webp` 与 `media/books/web_html5_css3.webp` → 已与线上书封对齐备份。
3. 按 `yanix_portal_kit/portal_patch.json` 更新主站书架与传送门配置：
   - 在书目数组中将 `id: "web-html5-css3"` 由 `status: "upcoming"` 改为 **`status: "live"`**，补充 `liveBookId: "web5"`、`chapterCount: 11`、`readyChapters: 11`、`totalUnits: 57` 与新版副标题、小字标签；
   - 在传送门配置映射 `K` 中新增 `K["web-html5-css3"]`（含 `imax_web_html5_bg.webp`、`eyebrow`、`storySubtitle`、`ctaLabel`、`ctaHint`、`accentHex`），并在 `ke(t)` 中补充 `t === "web5" ? K["web-html5-css3"]`；
   - 在书院书名简称、强调色与顶栏副标题映射中补充 `"web-html5-css3"` / `"web5"`；
   - 当主站选中 `liveBookId === "web5"` 时，全屏挂载 `<iframe src="./books/web-html5-css3/index.html" className="w-full h-[calc(100vh-56px)] border-0" allow="fullscreen" />`（本书也支持监听或发送 `window.parent.postMessage({ type: 'yanix-return-library' }, '*')` 无缝切回书院书架）。
4. 执行 `npm run build` 并按原腾讯云 EdgeOne Pages 流程发布，即可直接访问 `https://yanix.top` 点击封面正式进入本书！

## 2. 独立子域名可选方案（如 `web.yanix.top`）

- 也可直接在腾讯云 EdgeOne Pages 新建项目绑定 GitHub 仓库 `XxX234-hub/yanix-web-html5-css3`（构建命令留空、输出目录 `.`），绑定自定义域名 `web.yanix.top`；主站 `web5` 入口 `iframe` 或直跳 `https://web.yanix.top/`，后续主力台式机每次 `git push` 自动 30 秒全球热更新！
