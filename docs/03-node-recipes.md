# 03 · 节点配方

## 选型
```
有公网 IPv4 且能开端口？
 ├─ 是 → A. REALITY 直连（最快）  + 可选 C. CF 隧道优选变体
 └─ 否（NAT / 只有一个面板端口 / IPv6-only / 无 systemd 容器）
      ├─ 只给一个端口且是裸 TCP → A. REALITY 占用该端口
      └─ 其他 → B. VLESS+WS 本地监听 + cloudflared 命名隧道
```

## A. VLESS + REALITY 直连
- 模板：`templates/install_reality_systemd.sh`（systemd 版），`templates/panel_container_launcher.py`（面板容器版，端口取 `SERVER_PORT`）。
- 参数：flow `xtls-rprx-vision`，dest/SNI `www.microsoft.com:443`，fingerprint `chrome`，shortId 8–16 位 hex。
- `xray x25519` 生成密钥对；私钥只在服务器，公钥进订阅。
- Oracle Ubuntu 镜像的 iptables 默认只放行 22，要插一条放行 443（模板里有），并在 VCN 安全列表放行。
- 1 GB 内存的小机器加 1 GB swap。

## B. VLESS + WS + Cloudflare Tunnel
- Xray 只监听 `127.0.0.1:10000`，WS 路径随机。
- Cloudflare Zero Trust 建命名隧道 → Public hostname `nodeX.<你的域名>` → `http://localhost:10000`；DNS CNAME 开橙云。
- cloudflared：`tunnel --no-autoupdate run --token <TOKEN>`；IPv6-only 机器加 `--edge-ip-version 6`；容器里 QUIC 不稳时用 `--protocol http2`。
- 客户端：server 填隧道域名（或优选域名），443，tls，SNI/Host = 隧道域名。

## C. CF 优选变体
- 同一台机器多开一个 WS inbound（如 10001）+ 第二条隧道（`templates/add_cf_tunnel_ws.sh`）。
- 订阅里 server 写优选域名（如 `www.visa.com.sg`），SNI/Host 写隧道域名，名字加「-优选」。
- 电信用户往往直连 REALITY 跑不满时，优选 CF 反而更稳。
- 选优选 IP/域名先看落点机房：`curl --noproxy '*' --resolve <订阅域名>:443:<候选IP> https://<订阅域名>/cdn-cgi/trace` 看 `colo=`，必须和隧道连接器同机房（如机器在东京就要 NRT）。社区优选域名 ping 低不代表落点对：落到别的机房要再绕一段，延迟能翻几倍。详见 docs/13。

## IPv6-only 机器
- 见 `templates/xray_ws_ipv6only.json`：freedom `domainStrategy: UseIPv6` + 公共 DNS64，IPv4-only 站点会经 NAT64 出（出口在 NAT64 提供方所在国）。
- WARP WireGuard 出口在这类 LXC 里实测 TLS 卡 ~11 s，放弃。
- Agent 沙箱若没有 IPv6，就通过另一台有 IPv6 的机器（例如一个免费容器）做跳板 SSH。

## 给云主机加公网 IPv6（以 Oracle OCI 为例）
用途：运营商到机房 IPv4 晚高峰拥堵时，IPv6 路由往往不同、更稳，可作直连备用。全程免费，不动 IPv4。
1. VCN → IP administration → Add CIDR Block/Prefix → 只打开「Oracle allocated IPv6 /56 prefix」。
2. 子网 → IP administration → Add Oracle-allocated IPv6 Prefix → 填两位十六进制子网号（`00` 可能被拒，填 `01`；用英文输入法）→ 得到一个 /64。新版控制台子网的 Edit 里没有 IPv6 开关。
3. 子网用的路由表 → Add Route Rules：Protocol Version IPv6，Target Internet Gateway，Destination `::/0`。原 IPv4 规则不动。
4. 安全列表：入站 `::/0` 放 TCP 443、UDP 443、ICMPv6（下拉里叫 IPv6-ICMP，别选成 IPv4 的 ICMP）；出站 `::/0` 全协议。
5. 实例 → Networking → 主 VNIC → IP administration → Assign IPv6 address：选刚才的 /64，自动分配，CIDR prefix length 填 128。
6. 机器上：先备份 netplan，新建一个单独文件（如 `60-ipv6.yaml`）只写该网卡 `dhcp6: true`，`netplan apply`；别改 cloud-init 生成的原文件。确认 xray/hysteria 监听的是 `*:443`（双栈），ip6tables 放行。
7. 验收：Agent 沙箱常没有 IPv6，只能测出站；入站让用户在家关代理跑 `ping -6` 和 `Test-NetConnection <IPv6> -Port 443`。加进订阅另作一条「-IPv6」节点，原节点不动，先问用户。

## 跨区前置（Oracle NLB + DRG/RPC）
- 前置区域：建 VCN（网段别和落地区域重叠）、公共子网、IGW；安全列表放行 TCP/UDP 443。
- 两边各建 DRG 并挂 VCN，再各建 RPC 建立对等；落地区域 VCN 的默认路由表加「前置网段 → DRG」，前置区域同理加回程。
- 前置区域建免费 NLB：公网、TCP+UDP 监听 443、后端类型 IP 填落地机内网 IP:443、关「保留源 IP」、健康检查 TCP 443。超时字段要填非 0 值。
- 订阅里复制落地机的 REALITY / Hy2 参数，只把 server 换成 NLB 公网 IP，名字标「经XX前置」。
- 用户那边先 `Test-NetConnection <IP> -Port 443` 测通再加订阅；不通就删 NLB 重建换 IP。

## 进程托管
- 有 systemd：每个进程一个 unit，`Restart=always`，`enable --now`。
- 无 systemd：`templates/run_watch.sh`（缺哪个拉哪个，每 30 s 巡检）+ `.bashrc` 钩子。这类机器重启后要有人打开 web console 触发一次。

## 上线验收（沙箱）
`templates/nodetest.sh`：ip-api 出口归属（proxy/hosting 字段）、generate_204 冷/热中位数、10 MB 下载速度；再抽查 chatgpt.com / gemini.google.com / x.com / github.com 状态码。

## D. SOCKS5 落地（链式）
- 别人送的/薅来的 SOCKS5（静态 IP、商宽、“家宽”）在国内直连通常会被墙，必须**链式**：Clash/mihomo 里给 socks5 节点加 `dialer-proxy: <前置节点名>`，前置用一条国内连得上的加密节点（自己的 REALITY 机或 CF 优选 WS）。
- base64（v2rayN/小火箭）格式表达不了链式，所以 SOCKS5 落地**只进 Clash 版**。
- 前置选哪条以用户本地实测为准（沙箱在海外，延迟没有参考价值）。
- 拿到 IP 先查两家以上的库（如 ip-api 的 proxy/hosting、proxycheck 的类型/风险分）。各家结论常打架，汇报时如实说“不保证是纯家宽”。论坛公开发的 IP 多人共用，不建议用来注册重要账号。

## 不适合做节点的平台形态
- 只给 HTTP 入口、且平台反代**缓冲整段响应**的（实测下行被憋 10 秒以上才吐出）：VLESS+WS/XHTTP 都走不通，加 `X-Accel-Buffering: no` 也没用。先用一个流式接口测一下再投入。
- 闲置就休眠、只认外部访问唤醒的容器：内部跑程序保活无效（会被一起冻住）；外部定时 ping 能唤醒但往往按运行小时计额度。
