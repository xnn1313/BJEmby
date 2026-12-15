# BJEmby 部署与 UI 交接

> 给接手调整 UI 的 AI / 开发者。站点：https://bj.bajiua.com/
> 本仓库只含 UI 原型、现行前端快照与部署说明，不含任何密码、token、密钥。

## 1. 生产部署

| 项 | 值 |
|---|---|
| 应用 | MediaDock 1.1.1（官方镜像 `ghcr.io/daidaiya7/mediadock:1.1.1`，上游仓库 daidaiya7/media-dock-release） |
| 生产机 | bero `109.71.253.251`，目录 `/srv/mediadock/`（`compose.yaml` + `.env` + `data/` + `secrets/`） |
| 数据目录 | `data/` 与 `secrets/` 均为 0700、属主 uid 10001；**备份必须两个目录一起走**，只备 data 解不开凭据 |
| 容器端口 | 59189；防火墙（DOCKER-USER，systemd `mediadock-firewall.service` 持久化）只放行伦敦 `185.248.86.211`，IPv6 DROP |
| 反代 | 伦敦 185.248.86.211 Caddy（Caddydash Docker，host 网络），站点文件 `/opt/caddydash/config.d/bj.bajiua.com`，回源 `http://109.71.253.251:59189`；备份文件不要放进 `config.d/`，会被当站点导致 ambiguous |
| DNS | Cloudflare：`bj` A → `185.248.86.211`，灰云（proxied=false），TTL 300 |
| 回滚备机 | OVH `5.196.78.142` 上有同目录副本，**停机保留作回滚，两边勿同跑**（双写订单库）；切流/回滚记录在 bero `/srv/mediadock/MIGRATION-NOTES.md` |
| 管理员 | 用户名 `admin`，密码由站长持有（不在本仓库）；后台**没有改管理员密码功能**，改密只能删哈希记录+清会话重置，重置窗口有抢注风险，站长已决定暂不重置 |

环境变量（只列名，值在服务器 `.env`）：

- `MEDIADOCK_PUBLIC_BASE_URL=https://bj.bajiua.com`
- `MEDIADOCK_REQUIRE_HTTPS=1`
- `MEDIADOCK_TRUSTED_PROXIES=185.248.86.211`

app 校验 Host，非 `bj.bajiua.com` 的请求报 `invalid_host` 属正常。

SSH 姿势（密钥由站长持有，不在本仓库）：

```bash
ssh -i /home/hatch/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new root@109.71.253.251
ssh -i /home/hatch/.ssh/id_ed25519 -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new root@185.248.86.211
```

## 2. UI 覆盖方式（改 UI 只动这里）

- `/srv/mediadock/static-custom/` 通过 compose 挂载覆盖容器 `/app/portal/static:ro`，改文件即时生效、无需重启容器。
- 只改对客 7 页：首页 `/`、观影套餐 `/plans`、影视库 `/library`、订阅找片 `/discover`、使用教程 `/guide`、服务状态 `/status`、领取卡密 `/claim`。后台 `/admin` 不动；用户中心是 NextEmby 外链，不在壳内。
- 本仓库 `ui/static-custom/` 是 2026-12-15 拉取的现行快照（index.html 引用的全部 css/js），可直接改；改完 scp 回 bero 同目录，并更新 `index.html` 里 `theme.css`/`app.js` 的 `?v=` 版本号破缓存。
- 现行版本：`20261215-protob-red2`。
- 回滚：服务器上每个关键文件都有 `.bak-<日期>-<版本>` 备份，如
  `cd /srv/mediadock/static-custom && for f in theme.css app.js index.html; do cp -a $f.bak-20261215-protob-red2 $f; done`，强刷即恢复上一版。改之前先按此格式备份。

### 现行设计（原型 B「流媒体暗黑」，红+金）

- 原型：`ui/prototypes/ui-schemes-v2.html` 的 B 版（四版原型，顶部可切换方案与页面；A 品牌深蓝 / B 流媒体暗黑 / C 浅色清爽 / D 玻璃拟态），说明见 `ui/prototypes/README-v2.md`。旧三方案在 `ui/prototypes/ui-schemes.html`。
- 色板：近黑底 `#0a0a0c`、卡 `#17171d/#1f1f27`、线 `#26262f`、字 `#f5f5f7`、次要 `#a1a1aa`；主强调红 `#e50914`（按钮/选中/焦点），次强调金 `#f5c518`（推荐角标/统计/价格点缀）。
- 字体：中文无衬线栈 `"PingFang SC","Microsoft YaHei","Noto Sans SC",...`（中文优先！），H1 40/800、正文 15/1.75。
- 结构：首页 hero 左文案右海报网格+本周热门 6 列+三步卡；套餐筛选胶囊+3 列卡+购买必看；顶栏药丸导航+用户中心胶囊。
- 点击反馈：hover 上浮、active 按压 scale .96、loading 转圈禁用、toast、筛选实心高亮、弹窗动画、骨架屏、焦点描边。
- 改版历史：C 黑金高级（宋体，用户不满字体/点击提示）→ 四版新原型选 B → 先做暗金版 → 按原型 B 结构重做 → 切回红+金原配色（用户确认红色更好看、更协调）。

### 已知坑（都踩过）

1. `#modal-root` / `#toast-root` 挂在对客页容器**之外**，作用域写 `.storefront .modal` 会漏掉弹窗，出现白底切换条/输入框。用 `body:has(对客页根类)` 或直接覆盖 `#modal-root`。
2. `--gold` 等变量在页面作用域内被原版样式表重定义，body 层改色压不过去；改色要查变量定义源头或强覆盖。
3. 原版 `styles.css` 套餐网格是 6 列方案（`.product{grid-column:span 2}`），改 3 列必须同时重置卡片 span，否则单列横卡。
4. 字体栈英文优先（-apple-system/Segoe UI 开头）在 Windows 回退不稳、正文小字号会显宋体感；中文栈放最前，正文 ≥15px。
5. toast 容器宽度塌陷会竖排逐字；固定底部居中 + `width:max-content` + max-width。
6. auto 主题白天浅色会漏白；对客页强制暗色，优先级压过原版 `[data-theme=light]`，主题切换按钮对客页隐藏。
7. 影视库/订阅/教程的 DOM 在 `media-catalog.js` / `subscriptions.js` / `guide.js` 里，改结构要动这几个文件；`app.js` 管首页/套餐/状态/领取与顶栏。
8. 上传 logo 优先于内置 BJ 字标；现用 sepia 滤镜近似调金，观感以实看为准。

### 验证标准

改完必须真实浏览器逐页点击复测（刷新、导航、筛选、弹窗、FAQ、重新检测、移动端 375px），页面 200 / 语法检查不算数。

## 3. 现状未配置（数据问题，非 UI）

- NextEmby / Emby / NextFind 集成未填（token/api_key 在后台自填，不进聊天/仓库），影视库/搜片/服务监测待接入。
- 套餐价格均为 ¥0，网页收款未配置。
- 首页 hero 热门海报为空（TMDB 未配），现为明确标注的占位墙；站长已决定先不管，不要假填海报/价格/监控数据。
- bero 生产尚无每日备份例程（脚本已备、待站长决定），OVH 回滚副本停在切流时刻不同步。
