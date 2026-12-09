# 项目开发规范

## 动画与交互规范

所有位移、拖拽、缩放类交互统一使用弹簧动画（spring animation），默认不回弹。拖动时必须 1:1 跟着手指，松手时用弹簧接住手指离开的速度；颜色、透明度等不挪动位置的视觉属性照常淡入淡出。

**全局按钮与切换栏动效铁律（硬性规范）**：在本项目开发或修改任何新旧应用与子界面时，所有按钮、图标、弹窗按键以及任何横排多选/切换栏，必须直接复用聊天应用 Dock 栏（`#v-app .tabs`）同款的弹簧物理引擎，严禁自行另写其他僵硬的 CSS 过渡或独立动画参数。全站唯一弹簧参数为 **k = 210, c = 18**（ζ≈0.62 欠阻尼，松手自然过冲回弹），形变为**体积守恒果冻拉伸 scaleY = 1 / Math.sqrt(scaleX)**；拖动 1:1 跟手、松手接住手指速度。颜色、透明度等不挪位置的属性照常淡入淡出。

本规范适用于本项目所有新增或修改的交互动画，任何位移、拖拽、缩放类交互都应遵守，不得回退为基于固定时长定时器或 CSS `transition` 的分段动画，也不得出现第二套弹簧参数。

**横排多选/切换栏**：全站所有横排切换栏与分段控件统一接入聊天 Dock 同款滑动果冻胶囊（`#v-app .tabs`、`.tabs2`、`.ms-nav`、`.cr-cap`、`.seg`、`.seg2`、`.wl-seg`、`.of-seg`、`.of-sub`、`.of-m3`、`.dc-tabs`、`.dy-seg`、`.iff-tabs`、`.lf-tabs`、`.lf-seg`、`.lf-flt`、`.lf-cars`、`.lf-tb`、`.mg-seg`、`.mg-skin`、`.ph-tabs`、`.profile-tabs`、`.sf-seg`、`.sh-tabs`、`.tb-bar`、`.tw-nav`、`.tw-tabs`、`.wb-scope-switch`、`.wx-tabs`、`.xk-era`、`.yt-tabs`、`.yt-nav`、`.yt-chp`、`.yt-rl`、`.mu-nav`）。此外必须有自动兜底发现：扫描横向 flex/grid、高度 ≤76px、单行不换行、直接含 ≥2 个 `<button>` 且恰好 1 个带 `.on` 的容器并纳入同一引擎，以兼容未来新应用。激活 `.has-jelly-pill` 后，原 `button.on` 的高亮背景/边框统一交由 `.mio-jelly-pill` 承接，避免双重背景；宽度自适应或可横向滚动的栏（`.lf-tabs` / `.profile-tabs`）须按 `offsetLeft / offsetWidth` 精确对齐胶囊。

**普通按钮**：全站所有可点击按钮、图标、弹窗按键与深层子应用小控件（含 `button`、`[role="button"]`、`a[href]`、`summary`、`[onclick]`、`.btn`、`.pill`、`.app`、`.home-app`、`.bk`、`.ib2`、`.dl`、`.ctc-plus`、`.ms-se`、`[data-go]`、`[data-a]`、`[data-mc]`、`[data-back]`、`[data-chat]`、`[data-prof]`、`[data-tab]`、`[data-view]`、`[data-id]`、`label.chk`，以及尺寸 ≤440×96 的 `cursor:pointer` 控件）统一复用同一根 sx 弹簧：按下柔和蓄力（sx≈1.06，sy 由体积守恒自动压扁），松手 target 回到 1 借欠阻尼自然过冲（横向收窄、纵向拉长）再温柔回弹；保留 45ms 延迟 + 5px 移动取消的滑屏防误触，滑屏不抖。`display:inline` 的行内元素在驱动 transform 前须转为 `inline-block`。

## 「同步上游」标准工作流

当用户说「同步上游」时，自动按以下流程执行，无需再次确认：

1. **拉取上游更新**：确认已配置 upstream（`https://github.com/water649/MioWatery.git`），未配置则先 `git remote add upstream ...`；执行 `git fetch upstream`（网络抖动时加 `-c http.version=HTTP/1.1` 重试）；运行 `git log HEAD..upstream/main --oneline` 列出本次新增提交。若无落后提交，告知用户无需合并即可（但仍完成第 3、4 步的规则落地与校验推送）。
2. **冲突自动处理规则**：
   - 业务功能与代码：上游新增的所有功能、bug 修复、`index.html` 主体业务逻辑、以及 `server/` 目录，一律以 `upstream/main` 最新版为准。
   - 完整保留定制模块：① `index.html` 的弹簧物理动画块（`#mio-jelly-polish` 与 `#mio-jelly-range-sync`，含 Dock 跟手滑动胶囊、全站可点击小控件弹簧、防误触与键盘防抖）；② 移动端触屏全屏接管（`c-immersive-fs` 开关、`requestFullscreen` 与防抖视口同步）；③ 设置页及桌面组件的中文汉化（上游本次新增的英文界面/选项顺手一并汉化成中文）；④ `manifest.json`（fullscreen 全屏配置）、`sw.js`、真 PNG 图标，以及 `AGENTS.md` / `CLAUDE.md` / `.cursor/rules/animation.mdc`。
   - 不要恢复已弃用模块：不得重新引入已删除的工坊沙盒（`mio_workshop_apps`）。
3. **校验与推送**：运行 `node --check` 检查全部内联 script 与 `sw.js`，并用无头浏览器实测，确认 0 JS 报错且全屏、弹簧动画正常后，提交并 `git push origin main` 触发 Vercel 自动部署；最后给用户一份本次上游更新内容的中文摘要。
4. **推送通道兜底**：本地 `github.com` git/HTTPS 通道若 TLS 抖动或无写凭证，加 `-c http.version=HTTP/1.1` 并用已授权的 PAT（`http.extraheader=Authorization: Basic ...`）；仍失败则改用 GitHub Git Data API（blob → tree → commit → PATCH `refs/heads/main`）等价提交。令牌用完即删、输出脱敏。
