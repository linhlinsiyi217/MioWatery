# 项目开发规范

## 动画与交互规范

所有位移、拖拽、缩放类交互统一使用弹簧动画（spring animation），默认不回弹。拖动时必须 1:1 跟着手指，松手时用弹簧接住手指离开的速度；颜色、透明度等不挪动位置的视觉属性照常淡入淡出。

本规范适用于本项目所有新增或修改的交互动画，任何位移、拖拽、缩放类交互都应遵守，不得回退为基于固定时长定时器或 CSS transition 的分段动画。

全站所有子应用中的可点击按钮与图标（包括带 data-a、data-go、role=button 或 cursor: pointer 的中小尺寸控件，不仅限于 `<button>`）均需纳入全局弹簧按压与释放动画范围。

按钮按压采用**双轴独立弹簧的果冻拉伸**（scaleX / scaleY 体积守恒，而非单调等比缩放）：按下时压扁拉宽（sx≈1.05, sy≈0.87），松手或快速轻点时先纵向拉长、横向收窄过冲（sx≈0.95, sy≈1.06），再用略带 Q 弹的弹簧（k=260, c=17，阻尼比 ζ≈0.53）温柔收敛回 (1,1)，保证肉眼可见的拉伸回弹。按下阶段用临界阻尼（k=320, c=36）快速到位不抖；滑屏取消只平滑归位、不触发果冻。此效果必须覆盖子应用深层页面（钱包 / 生活 / 日记 / MCP / 聊天弹窗等）的按钮与长条按钮：深层可点控件通过优先选择器与 cursor:pointer 兜底（尺寸 ≤440×96）纳入；行内元素（display:inline）在驱动 transform 前须先转为 inline-block，否则 transform 不生效。子应用内的 Tab 切换栏（.lf-tabs / .seg2）同样接入 1:1 跟手的滑动果冻胶囊。

## 「同步上游」标准工作流

当用户说「同步上游」时，自动按以下流程执行，无需再次确认：

1. **拉取上游更新**：确认已配置 upstream（`https://github.com/water649/MioWatery.git`），未配置则先 `git remote add upstream ...`；执行 `git fetch upstream`（网络抖动时加 `-c http.version=HTTP/1.1` 重试）；运行 `git log HEAD..upstream/main --oneline` 列出本次新增提交。若无落后提交，告知用户无需合并即可（但仍完成第 3、4 步的规则落地与校验推送）。
2. **冲突自动处理规则**：
   - 业务功能与代码：上游新增的所有功能、bug 修复、`index.html` 主体业务逻辑、以及 `server/` 目录，一律以 `upstream/main` 最新版为准。
   - 完整保留定制模块：① `index.html` 的弹簧物理动画块（`#mio-jelly-polish` 与 `#mio-jelly-range-sync`，含 Dock 跟手滑动胶囊、全站可点击小控件弹簧、防误触与键盘防抖）；② 移动端触屏全屏接管（`c-immersive-fs` 开关、`requestFullscreen` 与防抖视口同步）；③ 设置页及桌面组件的中文汉化（上游本次新增的英文界面/选项顺手一并汉化成中文）；④ `manifest.json`（fullscreen 全屏配置）、`sw.js`、真 PNG 图标，以及 `AGENTS.md` / `CLAUDE.md` / `.cursor/rules/animation.mdc`。
   - 不要恢复已弃用模块：不得重新引入已删除的工坊沙盒（`mio_workshop_apps`）。
3. **校验与推送**：运行 `node --check` 检查全部内联 script 与 `sw.js`，并用无头浏览器实测，确认 0 JS 报错且全屏、弹簧动画正常后，提交并 `git push origin main` 触发 Vercel 自动部署；最后给用户一份本次上游更新内容的中文摘要。
4. **推送通道兜底**：本地 `github.com` git/HTTPS 通道若 TLS 抖动或无写凭证，加 `-c http.version=HTTP/1.1` 并用已授权的 PAT（`http.extraheader=Authorization: Basic ...`）；仍失败则改用 GitHub Git Data API（blob → tree → commit → PATCH `refs/heads/main`）等价提交。令牌用完即删、输出脱敏。
