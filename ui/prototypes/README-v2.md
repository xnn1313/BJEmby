# BJEmby 对客 UI v2 四方案原型

原型：`ui-schemes-v2.html`（单文件，顶部切方案 A/B/C/D + 切 7 页；按钮/筛选/弹窗/toast/骨架屏/FAQ/复制均可点演示；375px 响应式不溢出）。未改线上。

## 上一版问题与本版修正

- 字体：上一版黑金用宋体标题、字号偏小一档。本版全部改中文无衬线字体栈
  `-apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif`，
  统一阶梯 H1 40/800 · H2 26/700 · H3 18/700 · 正文 15px/行高1.75 · 次要 13.5px。
- 点击提示/反馈：统一规范并在原型可演示——hover 上浮/提亮、active 按压缩小（scale .96）、
  loading 转圈+禁用防重复点、toast 底部滑入、筛选选中态实心高亮、弹窗缩放入场、
  搜索骨架屏、键盘 focus-visible 描边、空输入先提示再聚焦。

## GitHub 参考（只借鉴设计，未抄代码）

| 项目 | 链接 | 借鉴点 |
|---|---|---|
| Jellyseerr（现 Seerr） | https://github.com/Fallenbagel/jellyseerr | 影视发现/订阅门户：海报墙、搜索、请求状态、移动端优先 |
| ElegantFin | https://github.com/lscambo13/ElegantFin | Jellyfin 现代化主题：圆角卡片、动画、深浅双版、减少杂乱 |
| JellyFlix / NetFin | https://github.com/ya0903/NetFin | 流媒体暗黑：近黑底、强对比、hero 横幅、卡片 hover 放大 |
| Emby Home Swiper UI | https://github.com/sohag1192/Emby-Home-Swiper-UI | Cyber-Glass 毛玻璃 hero、元信息胶囊 |
| MediaKeeper | https://github.com/KeeperD93/mediakeeper | Emby 旁路门户：用户 Portal 与后台分离、Discover 页 |
| shadcn-admin | https://github.com/satnaing/shadcn-admin | 字体/间距阶梯、按钮与表单状态、无障碍焦点 |
| JavdbEmbySkin | https://github.com/9E307/JavdbEmbySkin | 中文流媒体影库：三质感主题、药丸导航、海报墙动效 |

## 四版定位

- **A 品牌深蓝（推荐）**：深蓝 #101826 + logo 蓝绿渐变 #0097C8→#54D94E，圆角16。
  与现有 logo/文案一套，影视氛围与可读性平衡最好。落地改动：theme.css 变量层 + 字体栈 + 反馈规范，JS 基本不动。
- **B 流媒体暗黑**：近黑 + 红强调，Netflix/Disney+ 式大海报强对比。转化感最强，
  但与蓝绿 logo 脱节、红色易显廉价。落地同 A，换变量即可。
- **C 浅色清爽**：白底蓝绿、大留白，Apple/MediaTidy 式。白天可读性与信任感最好，
  但影视氛围弱、海报对比低。落地需连子页浅色规则一起核对（防漏色）。
- **D 玻璃拟态**：紫蓝渐变 + 毛玻璃卡片，年轻潮流。低端安卓 backdrop-filter 性能与
  文字对比度需实测。落地改动最大（背景层+卡片透明度）。

## 每版覆盖页面（7 页全覆盖）

首页（hero+热门海报墙+三步）/ 观影套餐（筛选+套餐卡+购买弹窗）/ 影视库（搜索骨架屏+分类+海报墙）/
订阅找片（搜索+订阅按钮 loading+我的订阅）/ 使用教程（章节 chips+软件卡+FAQ 折叠）/
服务状态（重新检测 loading+toast+状态卡）/ 领取卡密（四步进度+查询校验+卡密复制）。
用户中心为外链，仅保留入口。价格/海报/延迟为占位示例，已标注。

## 落地建议

选定后按 A 路径落地最稳：只改 bero static-custom 的 theme.css（变量+字体+反馈层）与
少量 app.js 反馈逻辑（loading/toast 已有基础），备份+版本号破缓存，逐页浏览器点击复测
（刷新/切页/筛选/弹窗/移动端）后再交付。不要再用宋体作标题，不要只验 200。
