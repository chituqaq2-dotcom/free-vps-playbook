# free-vps-playbook

> 白嫖小鸡 → 搭节点 → 进探针 → 进订阅 → 自动保活 / 续期。
> 一份给 AI Agent（以及人）的完整工作手册：接手的 Agent 读完就能按同样的方式、同样的规矩继续干活，不用用户从头交代。

**本仓库不含任何主机、域名、账号、密钥。** 所有 `<SECRET>`、`<UUID>`、`example.com` 都是占位符。
具体机器清单与私密信息由用户另行私下提供（`HANDOFF_PRIVATE.md`，不进仓库）。

## 目录

| 文档 | 内容 |
|---|---|
| [01-working-style](docs/01-working-style.md) | 沟通方式、口头指令含义、自主程度 |
| [02-rules](docs/02-rules.md) | 用户定下的硬规则（只白嫖、不打印密钥、命名规范…） |
| [03-node-recipes](docs/03-node-recipes.md) | REALITY 直连 / WS+CF 隧道 / 优选（按 colo 选）/ IPv6-only / 云主机加 IPv6 配方与验收 |
| [04-subscription](docs/04-subscription.md) | 订阅 Worker、分组、改动流程 |
| [05-nezha](docs/05-nezha.md) | 哪吒探针部署、gRPC 绕行、安全加固、API |
| [06-automation](docs/06-automation.md) | GitHub Actions、CF cron、定时任务、防回收 |
| [07-providers](docs/07-providers.md) | 各免费机平台的额度、坑、适用场景 |
| [08-handoff-checklist](docs/08-handoff-checklist.md) | 新 Agent 接手第一天要做的事 |
| [09-lessons-2026-11-27](docs/09-lessons-2026-11-27.md) | 新羊毛四项核实、平台核查结果、广告代币续期、网页终端装哪吒、沙箱小坑 |
| [10-lessons-2026-11-25-26](docs/10-lessons-2026-11-25-26.md) | 接手、宿主宕机处理顺序、链式落地、平台反代缓冲、赠金服务与个人信息 |
| [11-lessons-2026-11-28-12-01](docs/11-lessons-2026-11-28-12-01.md) | 订阅按 UA 分流、小火箭 SOCKS5 落地、第三方节点、行数校验、URnetwork 单名额、平台故障 |
| [12-lessons-2026-12-02-12-09](docs/12-lessons-2026-12-02-12-09.md) | 经前置链式副本、cfst `-allip`、平台删机清理清单、Altare 手机验证、ASCS LXC 故障、URnetwork 改 HTTPS、公共代理不进自动组、家宽/机房标签、Worker 部署坑 |
| [13-lessons-2026-12-10-12-12](docs/13-lessons-2026-12-10-12-12.md) | Hysteria2 补直连、mlkem、Node.js 容器、前置按 colo 选与回滚、野生反代 IP 限流坑、二级路由 IPv6 桥模式、Hy2-IPv6 抗丢包与 Clash `ipv6: true` 排坑 |
| [14-lessons-2026-12-13-12-16](docs/14-lessons-2026-12-13-12-16.md) | PAYG 后好抢 A1 与 4 核计费、Hy2 优于 REALITY、免费 CDN 前置不稳、WireGuard 入口解析、控制台挂了的巡检、代币站迁域名、平台停机重启与自动重登、连败后换环境再注册、PAYG 下别开超额规格 |
| [15-lessons-2026-12-17-12-23](docs/15-lessons-2026-12-17-12-23.md) | REALITY 的 mlkem 参数（客户端兼容先于线路）、甲骨文跨区 NLB+DRG 前置与换 IP、前置延迟看路由、订阅清理与删组、命名写全、核实免费平台、试用到期取消 |

| 模板 | 用途 |
|---|---|
| `templates/install_reality_systemd.sh` | 公网 VPS：Xray REALITY + 哪吒 agent（经 cloudflared access）systemd 一键装 |
| `templates/panel_container_launcher.py` | 面板容器（Pterodactyl 类，单端口、无 systemd）启动器 |
| `templates/add_cf_tunnel_ws.sh` | 给已有机器加 WS inbound + 第二条 CF 隧道（优选变体） |
| `templates/run_watch.sh` | 无 systemd 容器的进程看门狗 |
| `templates/xray_ws_ipv6only.json` | IPv6-only 机器的 Xray 配置（UseIPv6 + DNS64） |
| `templates/worker_subscription.js` | 订阅 Worker：base64 / Clash YAML + url-test 组 |
| `templates/nodetest.sh` | 沙箱节点验收：出口归属、204 延迟、10 MB 速度 |
| `templates/github-actions/` | Oracle A1 抢机 workflow、CF cron 调度器 |

## 一页速览

**工作方式**：中文、简短、先结论；能查不问，能修直接修；花钱/注册/删机/改地址先问；"可以"=执行，"等等"=停。

**硬规矩**：只用免费档、永不绑卡（例外须用户逐项批准）；用个人信息/注册新号先问；推荐新平台前先核实条款、真 0 元、出站计费、能否领取；不在聊天里出现任何密钥；排队中的免费机每 30 分钟自己查、最多 10 次；改订阅先备份；REALITY 的 Clash 输出带 `support-x25519mlkem768: true`；建定时任务前先查重。

**标准流程**：

```
拿到机器 → 判断网络条件选配方 → 装 xray / cloudflared / nezha-agent
        → 沙箱验收（出口、204、速度、常用站）
        → 探针改名 → 备份订阅 → 加入 LINKS / Clash / PROXY / ⚡自动选择
        → 验证订阅输出 → 告诉用户刷新 → 写笔记（地址、服务、到期规则、坑）
        → 有到期/续期就排定时任务
```

**文档同步**：机器有任何变动，做完顺手更新私密交接仓库和本仓库（本仓库只收脱敏的通用经验），不用问。

**命名**：`<国旗> 【家宽】/【机房】<VPS商>-<地区中文> | <限额/不限/N天续期> | <电信延迟> | <速度>`；标签按出口 ASN 判断，前置节点不加（见 docs/12）。

## 用模板前

1. 把所有 `<SECRET>` / `<UUID>` / `<SUB_KEY>` / `example.com` 换成你自己的值（`xray uuid`、`xray x25519`、`openssl rand -hex 8`）。
2. 带密钥的成品脚本只放本地（`chmod 600`），不要提交。
3. 遵守各平台服务条款；本仓库仅作个人自用节点的运维记录。

## License

MIT
