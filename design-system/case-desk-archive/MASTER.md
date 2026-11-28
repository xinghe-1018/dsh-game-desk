# 案卷台 · 纸墨档案（Case Desk Archive）

剧本杀主持台 dsh-game-desk 的前端设计系统。方向 A「纸墨档案精修」，用户 2026-11-27 拍板。
交互层用 Shoelace 2.20.1 Web 组件（本地 vendor，零构建、零运行时 CDN），叠在原生 JS 上，游戏逻辑不动。

## 气质
档案室 / 纸墨 / 印章。暖纸底 + 细颗粒，墨色正文，印泥红点缀（CASE 编号、印章类型签），松绿主操作。
克制、安静、有纸感；不引外部字体（系统黑体 + 系统等宽），不堆渐变。

## 色彩（tokens.css 为唯一真源）
| 令牌 | 亮 | 暗 | 用途 |
|---|---|---|---|
| --paper | #f3ede1 | #15130e | 页面底 |
| --card | #faf6ec | #1e1a13 | 卡片/弹层面板 |
| --ink | #1c1812 | #efe7d6 | 正文 |
| --ink-2 | #46403a | #cfc5b2 | 次级正文 |
| --muted | #7a7060 | #918876 | 弱化/眉题 |
| --stamp | #a63a2b | #c6553f | 印泥红：CASE 编号、强调 |
| --accent | #1f3d34 | #86ab98 | 松绿：主操作「开这一局」 |
| --ded/--emo/--hor | 绿/赭/红 | 同系 | 类型印章：推理/情感/恐怖 |

## 字体
系统栈（typography.css 覆盖 --serif/--sans/--mono）。标题用系统黑体（不用宋体），编号/眉题用系统等宽。

## 形态
- 按钮：主操作松绿胶囊（border-radius 999px）；次级 ghost 细边框小圆角。
- 类型签：印章方框（border-radius 3px + 类型色边框），非圆胶囊。
- CASE 编号：等宽、印泥红（选中态）。
- 弹层：Shoelace sl-dialog，面板 --card，细边框 + 纸感阴影。
- 提示：Shoelace sl-alert toast（底部居中），sl-tooltip（顶栏/书库工具）。

## 覆盖层
档案页 / 对局室 / 游戏厅 / 游戏内页由 `web/archive-ui.css` 收口：它在 `shoelace-theme.css` 之后加载，只叠加、不改原 CSS 文件。规则与旧样式同级或更高，靠加载顺序取胜；主操作统一为松绿胶囊，印泥红只留给 CASE 编号、类型签、警示与破坏性动作。

## Shoelace 集成
- vendor：web/vendor/shoelace/cdn/（本地 cdn 构建，经插件 /app/<path> 静态服务；dist 构建的 chunk 带裸 lit specifier，不要换）。
- 主题桥：web/shoelace-theme.css 把 Shoelace 令牌映射到本案卷台色板（亮/暗）。
- 交互替换：toast→sl-alert；5 个 .sheet→sl-dialog；#lib 与新建本表单→sl-select；顶栏与书库工具按钮→sl-tooltip。对局室菜单 `#tbl-menu` 仍是页面内自绘弹层（保留既有键盘与聚焦逻辑，未换 sl-dropdown）；12 处 `window.confirm` 保留原生。

## 证据
方向小样：E:/DSH-Offload/04-scratch/game-desk-redesign/{a,b,c}.png（用户选 A）。
分支：frontend-redesign。数据时间：2026-11-27。
