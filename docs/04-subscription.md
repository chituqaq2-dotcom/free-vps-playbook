# 04 · 订阅

- 模板：`templates/worker_subscription.js`。一个 URL 按 UA 输出 base64 或 Clash YAML；路径即密钥。
- 用自定义域名绑定 Worker（`sub.<你的域名>`），别用 workers.dev（国内常被墙）。
- 订阅分组：
  - 「羊毛 VPS」合并订阅：所有白嫖机放一起。
  - 用户主力机订阅：独立。
  - 住宅代理订阅：独立（socks 行 / base64 / Clash）。
- Clash YAML：PROXY 选择组第一项「⚡自动选择」（url-test，gstatic 204，300 s，tolerance 80），新节点必须同时进两个组。
- 改动流程：拉当前脚本 → 本地备份（带日期和原因）→ 修改 → 部署 → `curl` 验证 base64 行数和 Clash 节点数 → 让用户刷新订阅。
- Workers API 部署：multipart 的脚本字段需要 `filename=worker.js`，且必须和 `metadata.main_module` 一致（否则报 10021）；重新部署时保留已有 secret 绑定（`keep_bindings`）。PUT 后等约 70 秒再验证。
- 临时安装脚本可以挂在 Worker 的一个随机路由或临时子域上，装完立即删。

## 补充约定
- **脚本生成的订阅**（例如住宅代理池，每 N 分钟由脚本重写）不要手工往里加节点，会被冲掉；要加东西就在订阅 Worker 输出时注入（例如用一个 Worker secret 存一整行前置节点 YAML，输出 Clash 时插入并给 socks5 加 `dialer-proxy`）。
- 注入整行 YAML 后必须 `yaml.safe_load` 校验最终输出；少一个 `}` 客户端就整份订阅解析失败。
- base64 行的顺序会影响部分客户端的默认选择：新节点（尤其没验证过的）建议追加在末尾，别插在第一行。
- 每次改动的本地备份按时间+原因命名，形成可回滚的链；改完同时核对 base64 行数、Clash proxies 数、PROXY 组和自动选择组成员数，并把预期数量同步给巡检任务。
- 节点名统一 `国旗 【家宽】/【机房】名称 | …`（前置不加标签）；家宽运营商直连不通的节点可加一份 `dialer-proxy` 经前置的副本（经用户批准）。
- 公共分享的代理只进 PROXY，不进 ⚡自动选择。
- 住宅代理池若只给 HTTPS 代理（例如 URnetwork 免费号 2026-12 起），Clash 用 `type: http` + `tls: true`，国内照样要经前置链式。详见 docs/12。
- **IPv6 节点规范**：只要订阅中包含 IPv6 直连节点，Clash YAML 顶部必须显式加 `ipv6: true`，节点 `server` 用双引号包裹（`server: "<ipv6>"`），base64 URI 中 IPv6 加方括号（`@[<ipv6>]:443`）；同时提醒用户在客户端基础设置里打开 IPv6 开关。
- **自动选择组建议 `lazy: true`**：避免用户未选中自动组时，客户端在后台周期性全量并发测速。
- **前置选型**：不要把大量节点挂到单个野生第三方反代 IP 上（客户端并发测速或日常浏览极易触发限流封 IP），优先使用同 `colo` 的 CF 官方段。
