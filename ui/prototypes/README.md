# BJEmby 对客页面 UI 三方案（全页面）

原型：`ui-schemes.html`（单文件，顶部工具条切方案 A/B/C + 切页面；套餐筛选、分类 chips 可点；响应式，375px 不横向溢出）。

页面清单按 2026-12-14 实查现站 bj.bajiua.com 前端路由对齐（app.js 路由表），共 7 页：

| 页面 | 现站路由 | 原型区块 | 落地改的 static 文件 |
|---|---|---|---|
| 首页 | `/` | hero（本周热门海报）+ 快捷入口 + 海报墙 + 三步教程 | `storefront.css`、`styles.css`、`storefront.js` |
| 观影套餐 | `/plans` | 套餐筛选（全部/我有 115/我没有）+ 6 张套餐卡（试用/月/年 × 两模式）+ 购买必看 + 领取引导 | `storefront.css`、`styles.css`、`app.js`（套餐渲染） |
| 影视库 | `/library` | 搜索框 + 分类 chips（全部/电影/剧集/动漫/纪录片/最新入库）+ 海报墙（12 张，含详情/想看订阅入口）+ 没找到去订阅引导 | `media-catalog.css`、`media-catalog.js` |
| 订阅找片 | `/discover` | 搜索可订阅影片 + 搜索结果列表（想看/订阅）+ 我的订阅进度（审核中/追更/已入库）+ 申请备注说明 | `subscriptions.css`、`subscriptions.js` |
| 使用教程 | `/guide` | 选套餐→下单付款→领取兑换三段 + 推荐软件（Infuse/VidHub/Emby 客户端/网页）下载入口 + 片库订阅说明 + 看懂服务状态 + FAQ 折叠 | `guide.css`、`guide.js` |
| 服务状态 | `/status` | CDN 线路状态卡（延迟/状态条）+ 源站/线路机探针列表（正常/波动）+ 响应读法说明 | `media-stats.css`、`media-stats.js`、`app.js`（network 区块） |
| 领取卡密 | `/claim` | 订单查询表单 + 四步领取进度（登记→核对→生成→兑换）+ 卡密展示/复制 + 去用户中心兑换 + 注意事项 | `delivery.css`、`delivery.js` |

说明：
- **用户中心不在本壳内**：现站导航「用户中心」是后台配置的 `customer_center_url` 外链（NextEmby 用户中心），原型里保留外链入口样式，不做页面。
- 价格、海报、订阅状态、线路延迟、卡密均为标注的占位示例，正式版接后台套餐/Emby 片库/NextFind/线路监测真实数据。
- 后台 `/admin` 不动；落地方式为挂载覆盖容器 `/app/portal/static`，主要改 CSS 变量层 + 各页样式文件，JS 结构基本不动。
- 通用变量/导航/页脚在 `styles.css` + `theme.css`，三方案只换变量集。

## 方案 A「暗色影院」
- 定位：深蓝 `#101826` 底 + logo 蓝绿渐变 `#0097C8→#54D94E` 强调，hero/页头双色光晕、海报墙错落，影院氛围拉满。
- 适合：影视服主流审美，夜间观影人群；和 BJEmby logo、现有深色海报最搭，转化感强。
- 落地改动：中。改 `styles.css`/`storefront.css` 变量 + 各子页 CSS（media-catalog/subscriptions/guide/media-stats/delivery）变量对齐；HTML/JS 结构基本不动。

## 方案 B「浅色极简」
- 定位：白/浅灰底、克制留白、单主色 `#0097C8`、胶囊按钮、大圆角，Apple/MediaTidy 式干净。
- 适合：想显得正规、可信、轻量的客群；白天浏览、年长用户更友好；和闲鱼/小红书浅色界面衔接自然。
- 落地改动：中-大。同 A 改变量，但现有 delivery/subscriptions/media-stats 子页是 black-gold 深色，选 B 需把全部子页 CSS 一并改浅色才统一，工作量三方案最大。

## 方案 C「黑金高级」
- 定位：纯黑 `#0c0a08` + 金 `#c9a227`、宋体大标题、小圆角，呼应现有 `delivery.css`/`subscriptions.css`/`media-stats.css` 的 black-gold 风格，会员俱乐部感。
- 适合：主打年卡/高端定位、想和同类影视服拉开档次；客单价高时更显值。
- 落地改动：小-中。与现有子页 black-gold 同源，变量对齐后全站统一成本最低；但和 BJEmby 蓝绿 logo 不在一个色系，logo 需出黑金版或只用单色版。

## 推荐
推荐 **A 暗色影院**：品牌色/logo/文案（YOUR CINEMA, ANYTIME.）本来就是一套，影视类产品暗色转化最好，落地只动对客 CSS 变量层；C 作为备选（若想走高端年卡路线且愿意换 logo 色），B 不推荐首选（子页深色需全改、且与品牌色脱节）。

## 自检（2026-12-14）
HTML 解析无未闭合标签；JS `node --check` 通过；7 个 view 与页面 tab 一一对应；套餐筛选 own/pool 各 3 张；无 >375px 固定宽度（仅 max-width 容器与媒体查询），860px 以下单列、420px 以下海报墙 2 列，375px 无横向溢出。本机无无头浏览器，未做截图级渲染验证。
