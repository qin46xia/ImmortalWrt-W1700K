# W1700K 推荐配置与 VPN 加密路径

本文记录 Gemtek W1700K（Airoha AN7581，4× Cortex-A53）的推荐配置，
以及 2026-11-24 至 2026-12-01 的实测依据。适用于 `w1700k.config`
构建的固件。本文对应的提交是 `a0a73f19a24`，Linux 版本为 6.18.60。

## 结论

| 项目 | 推荐 | 依据 |
| --- | --- | --- |
| IPsec 加密算法 | 首选 `chacha20poly1305`，备选 `aes256gcm16` | ChaCha20 吞吐约为 AES-GCM 的 1.7–2 倍 |
| AES-GCM 实现 | `ctr-aes-neon` + `ghash-neon`，带四块聚合补丁 | 比 EIP93 各版本都快，也更稳定 |
| EIP93 硬件加密 | 不启用 | GCM 场景下比 NEON 慢，详见下文 |
| 中断与 NAPI | 保持 `packet-steering.sh` 默认分配 | 手动绑核没有提升吞吐 |
| 内核崩溃处理 | `kernel.panic=3`，`kernel.panic_on_oops=0` | panic 后 3 秒自动重启，Oops 不强制重启 |
| NAT 加速 | `flow_offloading=1`，`flow_offloading_hw=1` | 走 PPE 硬件转发 |

## 加密路径

AN7581 的 CPU 没有 ARMv8 AES 和 PMULL 扩展，AES 和 GHASH 只能用
NEON 指令实现。固件包含以下模块：

- `kmod-crypto-aes-arm64-neon`：提供 `aes-neon-blk.ko`，即 `ctr-aes-neon`，
  优先级 200。
- `kmod-crypto-ghash-arm64`：提供 `ghash-ce.ko`。没有 PMULL 时，它提供
  `ghash-neon`，优先级 150。
- `target/linux/generic/pending-6.18/910-crypto-arm64-ghash-aggregate-four-blocks.patch`：
  让 `ghash-neon` 每次处理四个块，算法名和优先级不变。这个补丁来自
  [LGA1150/ponwrt PR #1](https://github.com/LGA1150/ponwrt/pull/1)。
- ChaCha20 和 Poly1305 使用内核 lib 层的 arm64 NEON 实现，即
  `CRYPTO_LIB_CHACHA_ARCH` 和 `CRYPTO_LIB_POLY1305_ARCH`。WireGuard
  使用同一套实现，IPsec 通过 `kmod-crypto-chacha20poly1305` 使用它。

`kmod-crypto-hw-eip93` 不选入固件。

### IPsec 实测

测试使用一条 ESP 隧道模式 SA。路由器 WAN 侧对端是一台 1G 有线主机，
LAN 侧是一台 2.5G 有线主机。命令为 `iperf3 -P4 --bidir`，每次 35 秒，
另有一次 10 分钟。单位为 Mbit/s，写成"路由器解密 + 路由器加密"。

| 算法与实现 | 吞吐 |
| --- | --- |
| `rfc7539esp(chacha20,poly1305)` | 308–340 + 417–430；10 分钟 317 + 435 |
| `rfc4106(gcm(aes))`，NEON，带补丁 910 | 185–203 + 204–209 |
| `rfc4106(gcm(aes))`，NEON，不带补丁 910 | 175–180 + 189–197 |
| ponwrt EIP93 r42，`gcm-aes-eip93`，中断在 CPU3 | 135–146 + 182–187 |
| ponwrt EIP93 r42，中断在 CPU0 | 141 + 145 |
| ponwrt EIP93 r37，`gcm_base(ctr(aes-eip93),ghash-neon)` | 233 + 91 |
| 参考：WireGuard，同一测试拓扑 | 355 + 295 |

上表数据在同一天按 A/B 方式测得。只有 r37 和 WireGuard 两行是前一周
测的，仅供参考。

单个 SA 的每个方向只能用一个 CPU 核处理，所以上表就是单条隧道的上限。
多条隧道或多个 SA 才能利用多核。

### 不启用 EIP93 的原因

- **内核自带驱动不可用。** 环满时它会在 softirq 里调用 `usleep_range()`，
  ESP 负载下直接 panic。
- **ponwrt r37 加密方向太慢。** 它修好了 panic，加上 `cond_resched()`
  后也不再出现 RCU stall。但 GCM 加密时，GHASH 在完成回调里串行执行，
  加密方向只有约 90 Mbit/s。
- **ponwrt r42 仍然不如 NEON。** 它把完成处理移到了 BH 工作队列，
  加密方向因此提到 145–187。但 ESP 的 skb 没有按缓存行对齐，每个请求
  都要整包复制输入和输出。解密时又要先算 GHASH 再做 CTR，两步只能
  先后进行，所以解密降到约 140。两个方向都慢于 NEON。
- **模块卸不掉。** r37 在删除所有 SA 后，模块引用计数仍然是 1，无法
  rmmod。r42 是否还有这个问题没有复查。

## VPN 配置建议

- **IPsec（strongSwan / swanctl）：** ESP 提案把 ChaCha20 放在最前，
  同时保留 AES-GCM 作为兼容备选，例如：

  ```
  esp_proposals = chacha20poly1305-x25519,aes256gcm16-x25519
  ```

  固件已经包含 `strongswan-mod-openssl`，它提供 IKE 阶段的
  ChaCha20-Poly1305。ESP 由内核 xfrm 处理。
- **手机原生 IKEv2 客户端：** 不一定支持 ChaCha20，协商失败时会退回
  AES-GCM，吞吐约为上表的 AES-GCM 档。部署前要逐个客户端确认。
- **WireGuard：** 固定使用 ChaCha20-Poly1305，单隧道约 300 Mbit/s 一档。
  它的处理能分散到多个核上。

## 中断与 NAPI 分布

`package/network/config/airoha-an7581-mt7996-board/files/usr/libexec/platform/packet-steering.sh`
的分配方式是：

- 所有硬中断留在 CPU0；
- 以太网 `napi/qdma_eth-0` 线程可以在任意核上运行；
- Wi-Fi 的 `napi/phy0-*` 线程轮流绑到 CPU1–3；
- `mt76-tx phy0` 线程绑到 CPU2。

2026-11-24 做过对照测试，把以太网 NAPI 线程固定到 CPU1–3：

| 配置 | IPsec AES-GCM 吞吐 |
| --- | --- |
| 默认 | 180 + 196，181 + 193 |
| 以太网 NAPI 固定到 CPU1–3 | 178 + 192，176 + 199 |

绑核后 CPU0 空闲到 99%，但单 SA 仍受单核上限约束，吞吐没有变化。
因此不改这套默认分配。只把硬中断移出 CPU0 的测试，提升约 3%，
同样不足以作为默认配置。

## 稳定性设置

`target/linux/airoha/an7581/base-files/etc/sysctl.d/99-kernel-oops-debug.conf`
的设置如下：

- `kernel.panic=3`：真正的 panic 仍会先把调用栈打印到串口，3 秒后
  重启，不会一直卡在 panic 状态。
- `kernel.panic_on_oops=0`：进程上下文中的 Oops 只会结束出错的进程，
  调用栈保留在 dmesg 里，路由器继续运行。

mt76 的 `126-mt76-npu-fix-rx-ring-handling` 补丁已删除。它与 Wi-Fi
在高负载下卡死的问题有关。删除后，在 ChaCha20 IPsec 满载 10 分钟、
WireGuard 满载 30 分钟的测试中，三路 AP 都保持在线。

## 测试前检查

- **确认 WAN 口是 1G。** 用 `cat /sys/class/net/wan/speed` 查看。
  2026-12-01 WAN 口曾因网线接触不良只协商到 100M，对端也只通告
  10/100。当时所有方案都被限在约 85 Mbit/s，测出的数据无效。
  重新插好网线后恢复 1G。
- **确认 SA 实际用的实现。** 换模块后，查看 `/proc/crypto` 中
  `rfc4106` 或 `rfc7539esp` 对应的 `driver` 字段。已经存在的 GCM 实例
  在 rmmod/insmod 之后不会自动切换到新模块，重启后再建 SA 最可靠。

## 网络拓扑说明

- **双重 NAT：** 当前 WAN 口接在上级路由器 192.168.2.254 后面，是
  双重 NAT。建议让上级桥接，由 W1700K 拨号；做不到时，在上级设置
  DMZ 指向 W1700K。
- **公网 IPv6：** LAN 侧已获得运营商下发的公网 IPv6 前缀，可用于
  从外部用 IPv6 直连回家。
