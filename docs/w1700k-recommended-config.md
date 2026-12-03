# W1700K 推荐配置与 VPN 方案

适用于 Gemtek W1700K（Airoha AN7581，4× Cortex-A53）和用 `w1700k.config`
构建的固件，Linux 6.18.60。实测时间为 2026-11-24 至 2026-12-02。

带图表的网页版见 [w1700k-recommended-config.html](w1700k-recommended-config.html)。

> 文中 IP、端口、SNI 都是示例值：LAN `192.168.1.0/24`，上级路由
> `192.168.0.1`，VPS `203.0.113.10`，WireGuard `10.10.0.0/24`。部署时
> 请换成自己的参数。

## 结论

| 项目 | 推荐 | 依据 |
| --- | --- | --- |
| IPsec 加密算法 | 首选 `chacha20poly1305`，备选 `aes256gcm16` | ChaCha20 吞吐约为 AES-GCM 的 1.7–2 倍 |
| AES-GCM 实现 | `ctr-aes-neon` + `ghash-neon`，带四块聚合补丁 | 比 EIP93 各版本都快，也更稳定 |
| EIP93 硬件加密 | 不启用 | GCM 场景下比 NEON 慢，内核自带驱动会 panic |
| 中断与 NAPI | 保持 `packet-steering.sh` 默认分配 | 手动绑核没有提升吞吐 |
| 内核崩溃处理 | `kernel.panic=3`，`kernel.panic_on_oops=0` | panic 后 3 秒自动重启 |
| NAT 加速 | `flow_offloading=1`，`flow_offloading_hw=1` | 走 PPE 硬件转发 |
| 代理 | HomeProxy 分流，经本机 xray 走 VLESS Reality | sing-box 1.14.3 的 Reality 客户端连不上 Xray 26.10 |

## 代理与回家通道

路由器通过自建 VPS 实现分流代理和远程回家。VPS 上运行 3x-ui 和 Xray
（VLESS + Reality + Vision），另开一条 WireGuard 隧道，由路由器主动连出。

### 出站分流

```mermaid
flowchart LR
  LAN["LAN 设备<br/>192.168.1.x"]
  subgraph R["W1700K 路由器"]
    HP["HomeProxy（sing-box）<br/>按大陆/海外分流"]
    D["直连 direct-out<br/>PPE 硬件转发"]
    X["xray<br/>socks 127.0.0.1:10808<br/>出站带 mark 100"]
  end
  LAN --> HP
  HP -- "大陆 IP/域名" --> D
  HP -- "其他" --> X
  D --> UP["上级路由 192.168.0.1"] --> CN["国内网站"]
  X -- "VLESS Reality Vision" --> VPS["VPS Xray<br/>203.0.113.10:443"] --> INTL["海外网站"]
```

### 远程回家

```mermaid
flowchart LR
  RC["远程设备"] -- "Reality" --> XR
  subgraph V["VPS 203.0.113.10"]
    XR["Xray :443<br/>freedom 放行 LAN 段与 WG 段"] --> WG0["wg0 10.10.0.1<br/>UDP 51820"]
  end
  subgraph R["W1700K"]
    HUB["vpshub 10.10.0.2<br/>keepalive 25 s"] --> BR["br-lan 192.168.1.1"]
  end
  WG0 <-->|"WireGuard（路由器发起）"| HUB
  BR --> HOME["家里设备 192.168.1.x"]
```

### DNS 链路

```mermaid
flowchart LR
  C["客户端"] --> AG["AdGuard Home :53<br/>广告过滤"] --> DM["dnsmasq :54<br/>本地主机名"] --> HD["HomeProxy DNS :5333"]
  HD -- "国内域名" --> A["223.5.5.5 直连"]
  HD -- "海外域名" --> G["8.8.8.8 经 xray 代理"]
```

HomeProxy 的 `infra.dns_redirect` 设为 0，DNS 由 AdGuard Home 接管。

### 为什么用 xray 而不用 sing-box 直连

sing-box 1.14.3 的 Reality 客户端连 Xray 26.10 服务端时，任何 uTLS 指纹
都会报 `reality verification failed`，Xray 客户端可以连上。所以由本机
xray 负责连 VPS，HomeProxy 只把它当作一个 socks 节点。

原因：Xray 从 26.9.8 左右开始，要求 ClientHello 带上后量子密钥交换
X25519MLKEM768；sing-box 的 Reality 客户端会把这一项删掉。服务端于是把
sing-box 当成普通访客，转给伪装站，sing-box 收到真证书后报错。所以问题
与指纹无关。

```mermaid
flowchart LR
  subgraph F["sing-box 客户端"]
    F1["删掉 X25519MLKEM768"] --> F2["Xray 认不出 Reality 客户端"] --> F3["转给伪装站"] --> F4["收到真证书<br/>reality verification failed"]
  end
  subgraph OK["xray 客户端"]
    O1["带上 X25519MLKEM768"] --> O2["Reality 认证通过"] --> O3["VLESS Vision 正常代理"]
  end
```

| 办法 | 结果 | 说明 |
| --- | --- | --- |
| 升级 sing-box | 暂时不行 | 据报告 1.14.4、1.15.0 alpha 仍删除这一项；上游跟踪 SagerNet/sing-box#4520 |
| 升级服务端 Xray | 不行 | 提出这个要求的正是新版服务端 |
| 服务端降到 Xray 26.7.28 | 能连，不推荐 | 影响所有客户端，并失去后量子密钥交换 |
| 本机 xray 做 socks 上游 | 当前方案 | xray 客户端原生支持；瓶颈都是 CPU 软件加密，直连也不会更快 |

sing-box 正式版支持 X25519MLKEM768 后，可以改回直连，以去掉 xray。届时
指纹要用 `chrome`：据报告，即使打了补丁，也只有 chrome 指纹会带上这项
密钥。

依据是一些用户报告（[KaringX/karing#1952](https://github.com/KaringX/karing/issues/1952)、
[alireza0/s-ui#1299](https://github.com/alireza0/s-ui/issues/1299)、
[Leadaxe/sing-box-lx#22](https://github.com/Leadaxe/sing-box-lx/issues/22)、
[throneproj/Throne#1780](https://github.com/throneproj/Throne/issues/1780)）
和 [Xray REALITY 文档](https://xtls.github.io/en/config/transports/reality.html)，
都不是 sing-box 官方说明。

### 关键点一：启动顺序

```mermaid
flowchart LR
  S19["S19 adguardhome / dnsmasq / firewall"] --> S20["S20 network"] --> S90["S90 xray（补丁 110）"] --> S99["S99 homeproxy<br/>经 xray 拉取规则集"]
```

如果 xray 也是 S99，按字母序 homeproxy 会先启动。它经 10808 下载规则集
失败，sing-box 进入崩溃循环，DNS（:5333）随之失效，国内网站也打不开。

### 关键点二：xray 出站必须带 mark

```mermaid
flowchart LR
  subgraph A["不设 mark"]
    A1["xray 拨号 VPS"] --> A2["nft output 链<br/>非大陆 IP → redirect"] --> A3["sing-box :5331<br/>环路 / connection refused"]
  end
  subgraph B["sockopt.mark = 100"]
    B1["xray 拨号 VPS<br/>SO_MARK 0x64"] --> B2["nft：meta mark 0x64 return"] --> B3["WAN → VPS :443"]
  end
```

`sockopt.mark` 必须等于 `homeproxy.infra.self_mark`（默认 100）。

## 固件中的 xray-core

| 改动 | 位置 | 说明 |
| --- | --- | --- |
| 选入 xray-core | `w1700k.config` | `CONFIG_PACKAGE_xray-core=y` |
| 关闭 naive 出站 | `w1700k.config` | 依赖 cronet，编译报 `invalid flag in #cgo LDFLAGS: -l:libcronet.a`；用不到 |
| 补 init / UCI / conffiles | `patches/feeds/helloworld/xray-core/110-add-init-script-and-uci-config.patch` | helloworld 版原本只装二进制；服务默认关闭，不影响 passwall/ssr-plus |
| `START=90` | 同上 | 早于 S99 homeproxy |
| conffiles 含 `/etc/xray/` | 同上 | sysupgrade 会保留 `config.json` |

`package/feeds/xray-core` 用的是 helloworld feed 的版本（见
`scripts/select-feed-providers.sh`）。它带 AN7581 EIP93 AES-GCM overlay，
但只在加载 EIP93 驱动时启用。本固件不含 EIP93，xray 自动使用 Go 软件实现。

## 代理实测

2026-12-02 在路由器上经 socks 测试，单位 Mbit/s：

```mermaid
xychart-beta
  title "经 VPS 代理的下载吞吐（Mbit/s）"
  x-axis ["单连接", "4 路 HTTP", "4 路 HTTPS"]
  y-axis "Mbit/s" 0 --> 300
  bar [30, 93, 271]
```

| 测试 | 吞吐 | 说明 |
| --- | --- | --- |
| 单连接 | 约 30 | 主要受线路延迟限制 |
| 4 路 HTTP | 93 | CPU 约 90%，xray 用 Go 软件实现做 AES-GCM |
| 4 路 HTTPS | 271 | Vision 透传内层 TLS，CPU 主要花在 curl 自身 |

日常流量以 HTTPS 为主，主要受线路限制。明文流量受这颗没有 AES 指令的
CPU 限制，约 90 Mbit/s 一档。

## 加密路径

AN7581 的 CPU 没有 ARMv8 AES 和 PMULL 扩展，AES 和 GHASH 只能用 NEON 实现。

| 模块 / 补丁 | 作用 |
| --- | --- |
| `kmod-crypto-aes-arm64-neon` | `ctr-aes-neon`，优先级 200 |
| `kmod-crypto-ghash-arm64` | 无 PMULL 时提供 `ghash-neon`，优先级 150 |
| `target/linux/generic/pending-6.18/910-crypto-arm64-ghash-aggregate-four-blocks.patch` | ghash-neon 每次处理四块，约 +8%；来自 [LGA1150/ponwrt PR #1](https://github.com/LGA1150/ponwrt/pull/1) |
| 内核 lib 层 ChaCha20 / Poly1305 NEON | WireGuard 与 IPsec `rfc7539esp` 共用 |
| `kmod-crypto-hw-eip93` | 不选入 |

### IPsec 实测

一条 ESP 隧道模式 SA，`iperf3 -P4 --bidir`，每次 35 秒，ChaCha20 另测
10 分钟。写成"路由器解密 + 路由器加密"，单位 Mbit/s。

```mermaid
xychart-beta
  title "IPsec 吞吐：解密 + 加密（Mbit/s）"
  x-axis ["ChaCha20", "NEON+910", "NEON", "r42 CPU3", "r42 CPU0", "r37", "WireGuard"]
  y-axis "Mbit/s" 0 --> 800
  bar [752, 401, 371, 325, 286, 324, 650]
```

| 算法与实现 | 吞吐 |
| --- | --- |
| `rfc7539esp(chacha20,poly1305)` | 308–340 + 417–430；10 分钟 317 + 435 |
| `rfc4106(gcm(aes))`，NEON，带补丁 910 | 185–203 + 204–209 |
| `rfc4106(gcm(aes))`，NEON，不带补丁 910 | 175–180 + 189–197 |
| ponwrt EIP93 r42，`gcm-aes-eip93`，中断在 CPU3 | 135–146 + 182–187 |
| ponwrt EIP93 r42，中断在 CPU0 | 141 + 145 |
| ponwrt EIP93 r37，`gcm_base(ctr(aes-eip93),ghash-neon)` | 233 + 91 |
| 参考：WireGuard，同一测试拓扑 | 355 + 295 |

单个 SA 的每个方向只能用一个 CPU 核处理，所以上表就是单条隧道的上限。
多条隧道或多个 SA 才能利用多核。

### 不启用 EIP93 的原因

| 版本 | 问题 | 结果 |
| --- | --- | --- |
| 内核自带驱动 | 环满时在 softirq 里调用 `usleep_range()` | ESP 负载下 panic |
| ponwrt r37 | GHASH 在完成回调里串行执行 | 加密方向约 90 Mbit/s |
| ponwrt r42 | ESP skb 未按缓存行对齐，每个请求整包复制；解密先 GHASH 后 CTR | 两个方向都慢于 NEON |
| r37 | 删除全部 SA 后引用计数仍为 1 | 无法 rmmod |

## 中断与 NAPI 分布

```mermaid
flowchart LR
  C0["CPU0<br/>全部硬中断<br/>以太网 QDMA / PCIe（Wi-Fi）"]
  C1["CPU1<br/>napi/phy0-*（轮转）<br/>napi/qdma_eth-0 可调度"]
  C2["CPU2<br/>napi/phy0-*（轮转）<br/>mt76-tx phy0"]
  C3["CPU3<br/>napi/phy0-*（轮转）<br/>napi/qdma_eth-0 可调度"]
```

分配来自
`package/network/config/airoha-an7581-mt7996-board/files/usr/libexec/platform/packet-steering.sh`。
2026-11-24 的对照测试：

| 配置 | IPsec AES-GCM 吞吐 |
| --- | --- |
| 默认 | 180 + 196，181 + 193 |
| 以太网 NAPI 固定到 CPU1–3 | 178 + 192，176 + 199 |

绑核后 CPU0 空闲到 99%，但单 SA 仍受单核上限约束，吞吐没有变化。只把
硬中断移出 CPU0，提升约 3%，同样不足以作为默认配置。

## VPN 配置建议

| 场景 | 建议 |
| --- | --- |
| IPsec（strongSwan / swanctl） | `esp_proposals = chacha20poly1305-x25519,aes256gcm16-x25519`；IKE 阶段的 ChaCha20 由 `strongswan-mod-openssl` 提供 |
| 手机原生 IKEv2 | 不一定支持 ChaCha20，会退回 AES-GCM，部署前逐个确认 |
| WireGuard | 固定 ChaCha20-Poly1305，单隧道约 300 Mbit/s，可分散到多核 |
| 代理（Xray） | VLESS + Reality + Vision；HTTPS 流量透传，明文流量受 CPU 限制 |

## 配置模板

`/etc/xray/config.json`（权限 600）：

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [{
    "tag": "socks-in", "listen": "127.0.0.1", "port": 10808,
    "protocol": "socks", "settings": { "auth": "noauth", "udp": true }
  }],
  "outbounds": [{
    "tag": "vps", "protocol": "vless",
    "settings": { "vnext": [{ "address": "203.0.113.10", "port": 443,
      "users": [{ "id": "<UUID>", "encryption": "none", "flow": "xtls-rprx-vision" }] }] },
    "streamSettings": {
      "network": "tcp",
      "sockopt": { "mark": 100 },
      "security": "reality",
      "realitySettings": { "serverName": "www.example.com", "fingerprint": "chrome",
        "publicKey": "<REALITY_PUBLIC_KEY>", "shortId": "<SHORT_ID>", "spiderX": "/" }
    }
  }]
}
```

`/etc/config/xray`：

```
config xray 'enabled'
	option enabled '1'

config xray 'config'
	option confdir '/etc/xray'
	list conffiles '/etc/xray/config.json'
	option datadir '/usr/share/v2ray'
	option format 'json'
```

| 位置 | 设置 |
| --- | --- |
| HomeProxy 节点 `vps_xray` | `type socks`，`address 127.0.0.1`，`port 10808`，`socks_version 5` |
| HomeProxy 主设置 | `main_node vps_xray`，`routing_mode bypass_mainland_china`，`proxy_mode redirect_tproxy`，`ipv6_support 1`，`infra.dns_redirect 0` |
| 网络接口 `vpshub` | `proto wireguard`，地址 `10.10.0.2/24`；对端 `203.0.113.10:51820`，`allowed_ips 10.10.0.0/24`，`persistent_keepalive 25` |
| 防火墙区 `vpshub` | input/output ACCEPT，forward REJECT；转发 `vpshub ⇄ lan` |
| VPS WireGuard | `wg-quick@wg0`，地址 `10.10.0.1/24`，监听 UDP 51820 |
| VPS Xray 模板 | 在屏蔽 `geoip:private` 之前放行 `192.168.1.0/24`、`10.10.0.0/24`（routing 规则 + freedom finalRules） |
| 3x-ui 用户 | 改用户走面板 API，不直接写数据库 |

## 刷机与测试注意事项

| 事项 | 做法 | 原因 |
| --- | --- | --- |
| 刷机前备份 | `sysupgrade -b /tmp/bk.tgz` 后拷到电脑 | sysupgrade 按**当前运行固件**的 keep.d 列表保留文件；中间版本漏了 conffiles，再往后刷时文件会丢 |
| 只刷编译成功的镜像 | `make` 返回 0 再刷 | 曾在编译失败后刷入了旧镜像 |
| 确认 WAN 是 1G | `cat /sys/class/net/wan/speed` | 网线接触不良时只协商到 100M，所有方案都被限在约 85 Mbit/s |
| 确认 SA 用的实现 | 查看 `/proc/crypto` 中 `rfc4106`/`rfc7539esp` 的 driver | 已有 GCM 实例在换模块后不会自动切换，重启后再建 SA |
| 双重 NAT | 让上级路由桥接，或设 DMZ 指向 W1700K | WAN 接在上级路由后面时 |
| 远程管理 | 不开放 WAN SSH；经 VPS 跳板 `ssh -J root@203.0.113.10 root@10.10.0.2`，LuCI 用 `-L` 端口转发 | 跳板依赖 WAN 和隧道在线，务必保留串口或 LAN 作兜底 |
| 突然全断 | 先查 `logread \| grep "wan: Link"` 和 uptime | 曾因 WAN 网线松动整机失联，路由器本身并未重启 |

## 稳定性设置

`target/linux/airoha/an7581/base-files/etc/sysctl.d/99-kernel-oops-debug.conf`：

- `kernel.panic=3`：panic 先把调用栈打印到串口，3 秒后重启。
- `kernel.panic_on_oops=0`：进程上下文中的 Oops 只结束出错的进程，路由器继续运行。

mt76 的 `126-mt76-npu-fix-rx-ring-handling` 补丁已删除，它与 Wi-Fi 在高负载
下卡死有关。删除后，ChaCha20 IPsec 满载 10 分钟、WireGuard 满载 30 分钟，
三路 AP 都保持在线。
