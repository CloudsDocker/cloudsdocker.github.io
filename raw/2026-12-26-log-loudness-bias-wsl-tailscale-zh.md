---
title: 刷屏 64 次的那行红字是无辜的——日志响度偏差与一个沉默了八天的节点
header:
    image: /assets/images/bg_raw/BingWallpaper (14).jpg
date: 2026-12-26
tags:
 - debugging
 - 网络故障
 - devops
 - observability
 - reliability
permalink: /blogs/tech/zh/log-loudness-bias-wsl-tailscale
lang: zh
layout: single
category: tech
---

> 维特根斯坦在《逻辑哲学论》中写过一句话：凡是可以说的，都可以清楚地说；凡是不能说的，就应该沉默。

# 刷屏 64 次的那行红字是无辜的

*从「盯着最吵的错误」到「按状态机读日志」——一次我自己判断错了的排查*

系统恰恰把这句话用反了。它把**能重试的事**清清楚楚说了 64 遍，把**真正致命的那件事**只说了一句，然后就沉默了八天。

---

## 事情是怎么开始的

我在 WSL2 里起了一个服务，日志一切正常：

```
INFO:     Will watch for changes in these directories: ['/.../asktrail']
INFO:     Uvicorn running on http://127.0.0.1:8030 (Press CTRL+C to quit)
INFO:     Application startup complete.
```

然后从 MacBook 上打开 `http://100.85.x.x:8030/`：

```
This site can't be reached
100.85.x.x took too long to respond.
ERR_CONNECTION_TIMED_OUT
```

答案其实已经印在上面那段日志里了——`127.0.0.1`。但我当时没看它，我去 `journalctl` 里翻 tailscaled，然后一头扎进了一个刷了 64 遍的红色错误里。

那是个诱饵。

## 读完你会得到什么

按「最有用的先讲」排，不按我当时的迂回顺序：

- **一条读日志的反直觉直觉**：错误重复的次数和它的因果权重不仅无关，而且经常**反相关**——能刷屏的错误，恰恰是那些还在重试的、不致命的错误。
- **一种区分「进程活着」和「服务活着」的具体手段**：为什么 `systemctl is-active` 返回 `active`、`Restart=on-failure` 一次都没触发，而节点已经离线八天。
- **一个 Makefile 里的求值时机陷阱**：`:=` 让绑定地址在 make **解析文件**的那一刻就定死了，而不是在服务启动时。

## 第一章：一行 banner 里藏着全部答案

Makefile 里是这么决定绑哪个地址的：

```make
TAILSCALE_IP := $(shell tailscale ip -4 2>/dev/null)
HOST ?= $(if $(TAILSCALE_IP),0.0.0.0,127.0.0.1)
```

**普通人的看法**：这是个"检测到 Tailscale 就对外暴露"的智能开关，挺好。

**资深工程师的洞察**：这里有两个独立的坑叠在一起。

第一，`:=` 是**立即展开**。make 在解析这个文件的那一瞬间就把 `tailscale ip -4` 跑掉了，结果烙进了 `--host` 参数。服务后来运行多久、Tailscale 后来恢复没恢复，都跟这个值无关了。

第二，Tailscale 客户端"装着但没登录"时，`tailscale ip -4` 的 stdout 是**空**的，不是报错。`$(if ...)` 看到空字符串，静悄悄退回 `127.0.0.1`。

| 现象 | 真实含义 |
|---|---|
| banner 显示 `0.0.0.0:8030` | 可以从 tailnet 访问 |
| banner 显示 `127.0.0.1:8030` | 只有本机能访问，远程一律超时 |
| 远程报 `ERR_CONNECTION_TIMED_OUT` | 绑在 loopback 上，内核直接丢弃远程 SYN |
| 远程报 `Connection refused` | 这是另一回事——端口没人监听 |

最后两行值得单独记住：**timeout 和 refused 指向完全不同的故障层**。refused 说明包到达了、被明确拒绝；timeout 说明包被丢进了黑洞。我一开始就该从这里分叉。

> 绑定地址不是运行时属性，是解析时属性。

## 第二章：刷了 64 遍的那行红字

翻 tailscaled 日志，扑面而来的是这个：

```
$ journalctl -u tailscaled | grep -c "address already in use"
64
magicsock: unable to bind udp4 port 41641: listen udp4 :41641: bind: address already in use
```

从 12/23 06:31 一直刷到 12/26 14:20，三天没停过。端口冲突，证据确凿，而且刚好能讲出一个自洽的故事：WSL 里的 tailscaled 抢不到 41641，所以网络有问题，所以节点不通。

我当时就是这么下的结论，而且还往前多走了一步，断言这个节点"只能走 DERP 中继"。

**这个结论是错的。**

```
$ tailscale status | grep macbook
100.121.x.x  xxx-macbook-air  macOS  active; direct [2401:xxxx:...:xxxx]:41641, tx 524436 rx 21956
```

`direct`，不是 `relay`。它一直在走直连。

原因在 magicsock 的设计里：

```
magicsock: endpoints changed: 100.96.x.x:45399 (portmap),
                              xxx.xxx.xxx.xxx:61271 (stun),
                              192.168.0.200:45399 (local), ...
```

`--port=41641` 在 magicsock 里是一个**偏好（preference），不是契约**。绑不上它不会退出、不会降级、不会报致命错，而是**静默回退到一个随机空闲端口**（这一轮是 45399），然后照常做 STUN 打洞和 portmap。

| 看起来像 | 实际是 |
|---|---|
| 64 行红色 `bind: address already in use` | 一个已经被自愈机制兜住的、不影响功能的告警 |
| `--port` 没生效 | 端口变成了非确定的，每次重启换一个 |
| "所以节点才连不上" | 完全无关。两个 tailscaled 从头到尾就没真正互斥过 |

**奥卡姆剃刀在这里被我用反了**。剃刀说的是"如无必要勿增实体"，但我把"刷了 64 遍"误读成了"最简单的解释"。重复次数不是简单性的证据，它只是**可见性**的证据。

## 第三章：真凶只说了一句话，然后就沉默了

真正的原因在另一个地方，而且只打印了一次：

```
$ tailscale status --json | jq .BackendState
"NeedsLogin"

$ tailscale status --json | jq .Health
[ "You are logged out. The last login error was: register request:
   Post \"https://controlplane.tailscale.com/machine/register\":
   connection attempts aborted by context: context deadline exceeded" ]
```

而 prefs 里写着：

```
$ tailscale debug prefs | grep -E 'LoggedOut|WantRunning'
  "WantRunning": true,
  "LoggedOut": false,
```

`LoggedOut: false` 是整件事的钥匙：**没有任何人执行过 `tailscale logout`**。节点自己去控制平面重新注册，那次 HTTPS 调用超时了（宿主机休眠唤醒，或者公司 VPN 切隧道的一瞬间），然后后端进入 `NeedsLogin`——**一个终态**。

tailscaled 不会从这个状态里爬出来。它会一直等一个人来点登录链接。等了八天：

```
$ tailscale status        # 从另一个节点看
100.124.x.x  dev-box      windows  idle; offers exit node
100.85.x.x   dev-box-wsl  linux    offline, last seen 8d ago
```

而在这八天里，本机这边所有的健康信号都是绿的：

```
$ systemctl is-enabled tailscaled → enabled
$ systemctl is-active  tailscaled → active
$ ps -o pid,etime -p 473         → 473  3-16:08:04
```

进程从没重启过。unit 里的 `Restart=on-failure` 一次都没触发——因为进程**一次都没退出**。它健康地、安静地卡在一个错误状态里。

> `Restart=on-failure` 管得了崩溃，管不了"活得好好的但已经不干活了"。

我在 [《从「假性存活」到「透明自愈」》](/blogs/tech/zh/wsl-dns-silent-failure-after-hibernation) 里写过同一个家族的故事：进程全绿、端口在听，服务却聋哑了四小时。那一篇的落点是**健康检查该锚定在哪**；这一篇的落点不一样——不是怎么**探测**故障，而是故障发生后，日志**怎么骗你**。

这里还有一个容易漏掉的检查点：**本机视角和 tailnet 视角会不一致**。要判断一个节点在不在线，得去**问别的节点**，不能问它自己。

## 第四章：日志响度偏差

把前两章放一起看，浮出来一个可以推广的东西。我给它起个名字：**日志响度偏差**。

**一个错误在日志里重复的次数，与它的因果权重不仅无关，而且常常反相关。**

机制很直白，而且是系统设计的直接后果：

| 错误类型 | 重试行为 | 日志表现 | 因果权重 |
|---|---|---|---|
| 可重试的、非致命的 | 每隔 N 秒再试一次 | **刷屏**，成百上千行 | 通常低 |
| 进入终态的、致命的 | 不重试，状态机停住 | **一行**，然后永久沉默 | 通常高 |

会刷屏的恰恰是那些系统认为"还能救"的错误；而真正致命的错误，系统放弃了，也就不说话了。于是你的 `grep -c` 和你的注意力，被系统的重试策略劫持了。

这件事我在这次排查里栽了个跟头，而且是公开栽的——我先下了"只能走 DERP"的结论，几分钟后被 `tailscale status` 里一个 `direct` 打脸，只能当场更正。

> 君子之过也，如日月之食焉：过也，人皆见之；更也，人皆仰之。

**面试拿分点**：被问到"怎么从一堆日志里定位根因"时，能说出"先按状态机分类，再看响度"的人，和只会说"看 ERROR 级别"的人，差了一个层级。正确的顺序是：先问**系统现在处于哪个状态**（`BackendState`、`Health`、prefs），再去日志里找**解释这个状态的那一行**——而不是反过来，从最吵的那行往回猜状态。

## 第五章：两个 tailscaled 共用一个网络栈

端口冲突虽然不是真凶，但它的成因值得单独讲，因为它是 WSL2 一个配置选项的直接后果。

`.wslconfig` 里有这么一行：

```ini
networkingMode=mirrored
```

镜像模式下，WSL **共享 Windows 宿主机的网卡、路由和 DNS**，不再躲在 NAT 后面。证据在接口表里：

```
$ ip -br addr
eth1   UP   192.168.0.200/24 ...        # 宿主机真实局域网 IP，没有 172.x
eth5   UP   100.124.x.x/32 ...          # Windows 那个 Tailscale 网卡，被镜像进来了
```

于是一台物理机上跑着两个 tailscaled，共用一个网络栈。Windows 那个先占住了 UDP 41641，WSL 这个就只能回退到随机端口。

修法是让开，而不是抢：

```bash
sudo sed -i.bak 's/^PORT="41641"/PORT="41642"/' /etc/default/tailscaled
sudo systemctl restart tailscaled
sudo ss -lunp | grep 41642        # 应该看到 tailscaled 占住它
```

systemd unit 是 `EnvironmentFile=/etc/default/tailscaled` 加 `ExecStart=... --port=${PORT}`，所以改这个文件就够了，不需要写 drop-in override。

但更值得想一层的是：**镜像模式下，WSL 里那个 Tailscale 节点其实是可选的**。因为 WSL 里监听 `0.0.0.0` 的服务，在宿主机的地址上就能访问到——包括 Windows 节点的 tailnet IP。实测过：

```
$ curl -s -o /dev/null -w "%{http_code}\n" http://100.124.x.x:8010/
200
```

这是 WSL 里的服务，通过 **Windows 的 tailnet IP** 响应的，全程没用到 WSL 的 Tailscale。

| 方案 | 代价 | 收益 |
|---|---|---|
| WSL 和 Windows 各跑一个节点 | 端口要手工错开；WSL 这个节点会因休眠掉进 `NeedsLogin`；要单独管 key expiry | WSL 有独立的 tailnet 身份，可以单独做 ACL、单独当 exit node |
| 只跑 Windows 一个节点 | `tailscale ip -4` 在 WSL 里返空，Makefile 的 `HOST` 检测要改 | 无端口争用；状态全在 Windows 服务里，WSL 重启不用恢复任何东西 |

第二种方案要改 Makefile 的回退逻辑：

```make
TAILSCALE_IP := $(shell tailscale ip -4 2>/dev/null || \
  /mnt/c/Program\ Files/Tailscale/tailscale.exe ip -4 2>/dev/null | tr -d '\r')
```

`tr -d '\r'` 不能省。`tailscale.exe` 输出的是 CRLF，残留的回车混进 make 变量，会生成一个看起来完全正常、实际上带着不可见字符的 `--host` 参数。

## 三类错误，三种读法

| 错误的"形状" | 典型样本 | 该怎么读 |
|---|---|---|
| **刷屏型**（可重试） | `bind: address already in use` × 64 | 看它有没有自愈兜底。多半是噪音，但会掩盖真问题——该修，优先级不高 |
| **终态型**（静默） | `register request ... context deadline exceeded` × 1 | 这是根因所在。配合状态机字段（`BackendState`/`Health`/prefs）一起读 |
| **求值时机型**（不报错） | `HOST ?= $(if $(TAILSCALE_IP),...)` | 根本不进日志。只能靠读配置和对拍启动 banner 发现 |

第三类最阴险：它连一行日志都不产生，只是让一个值在你不注意的时刻被定死。

## 立刻可以做的事

1. **在你自己的服务里，把启动 banner 里的绑定地址当成一等公民。** 去 grep 一遍你的 `Makefile` / `docker-compose.yml` / entrypoint，看有没有 `127.0.0.1` 和 `0.0.0.0` 之间的条件分支，以及那个条件是**什么时候**求值的。
2. **给你的健康检查加一条"外部视角"。** 本机 `systemctl is-active` 不算数。至少加一个"从另一个节点/另一个网络位置能不能访问到"的探针。
3. **把 `grep -c` 的结果和状态机字段分开看。** 下次排查时，强制自己先跑一遍"系统现在是什么状态"的命令，再去翻日志。
4. **如果你有机器要长期无人值守地留在 tailnet 里，现在就去管理后台把那台的 key expiry 关掉。** 默认 180 天，到期后会掉进同一个需要人开浏览器的终态。
5. **如果你在 WSL2 用 `networkingMode=mirrored`，去数一数你有几个 tailscaled。** 两个的话，要么错开端口，要么砍掉一个。

---

*最吵的那个错误，通常是系统还救得回来的那个；真正杀死它的，往往只留下了一行遗言。*
