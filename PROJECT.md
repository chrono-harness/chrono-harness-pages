# Chrono Harness 官网

[公开站点](https://chrono-harness.github.io/chrono-harness-pages/)面向准备接入项目的开发者及排查拉取请求的维护者。English 和中文是同级下拉菜单选项。首次访问默认显示英文。首版让人能选择新建或迁入、核对已装版本、找到组件维护者并追查失败检查。安装在访客自己的终端进行。站点不处理凭据、不托管安装包，也不读取用户仓库。

## 设计决定

采用 tbook 的自定义首页、静态文件和字体挂载。独立的 HTML 让无脚本访问、语言链接和浏览器返回都能工作。代价是每次更改要对照两版检查内容。官网只用两页，引入客户端路由或另建一套部署流程会增加运行依赖。产品、入口和图书模板分别维护，模板升级保持项目路径不变。

```text
static/english/index.html ── 去除显式语言并调整路径 ──> _site/index.html
static/chinese/index.html ── 发布正文 ──────> _site/zh/index.html
static/english/index.html ── 发布正文 ──────> _site/en/index.html
static/ ─────────────────── 样式和主图 ────> 两种语言共用
pages/chrono/styles/fonts/ ── 挂载 ────────> fonts/ 含字体授权
static/not-found.html ── 组装后重命名 ──────> 错误地址可回到项目根
候选 PR -> 三项检查 -> main -> Pages -> 公网逐页验证
```

模板为书目预留 `zh/`、`en/` 和 `library/`。本站用 `books.hide` 隐藏示例。组装后通过 `jq` 确认 `manifest.json` 中没有书籍，再移除空书目摘要并在 `en/`、`zh/` 发布双语首页。`english/`、`chinese/` 只负责旧链接跳转。有书时停止构建，避免覆盖书目。错误页从任意深度使用公开的完整地址，其余站内链接均相对当前页。移动仓库时同步核对错误页链接。

[主仓说明](https://github.com/chrono-harness/chrono-harness-main/blob/bb54ca32b26281dd28431c05595c8bd51d1723fd/README.md)提供组件分工及诊断示例。[Copier 指南](https://github.com/chrono-harness/chrono-harness-copier/blob/dc033eb90a0ec49c14f00bbb6d36da3021a8b6e6/README.md#add-the-template)提供稳定版命令。更新时核对实际版本、两种语言、平台和选项。组件详情链接到各自维护的仓库。

## 实战案例

两版在 `#walkthrough` 用[语言地址迁移](https://github.com/chrono-harness/chrono-harness-pages/issues/10)说明如何核验一次交付。首屏和接入步骤都能进入案例。读者可以打开原始记录，也可以在自己的终端用 GitHub CLI 复查。页面不请求 GitHub API。两版使用相同的片段标识，脚本可在切换语言时携带当前位置。排障用原生 `details`，展开状态仅在当前文档有效。

更换案例时，先从 PR 确认源提交和合入提交。用源提交定位对应的检查运行和尝试次数，核对计划、输入和汇总。按合入提交查主干检查、部署任务和实际访问结果。两种语言同步替换链接、命令与示例输出。记录无法获取时，保留可核对的事实，注明未知项。排障要区分按计划跳过和缺少必需结果。

## 验收和恢复

先用 `./tbook test --list` 确认影响，再按仓库规则执行 `./tbook test` 或对应的 CI 矩阵。使用 `./tbook build site` 和 `./tbook serve` 验证子路径。检查两页互返、安装、组件、排障和键盘焦点。在 320、768、1024、1440 像素宽度验证排版。关闭脚本、阻断图片或样式后仍应能读命令和打开链接。复用模板的 `assets/site.js`，显式语言路径优先于 `?lang=` 和已保存的选择。无脚本时直接走同级静态链接。两种语言各测五次冷载，每页最多 6 个同源请求、500 KiB。该预算只衡量访问官网所需的资源。

PR 合入后用 `mise run harness-accept --pr <编号>` 对照部署提交，再核对公网两页、资源和错误页。构建失败时保留原运行，定位最早的失败输入。上线回归时用 PR 恢复上次通过验证的站点源和配置，重新走上述流程。首次上线没有可回退的官网版本，出现错误时从原始运行定位并通过修复 PR 重新部署。
