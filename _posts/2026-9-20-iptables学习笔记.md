---
layout: post
title: "学习笔记"
subtitle: "iptables学习笔记"
date: 2026-09-20
author: "杨奕城"
tags:
  - 运维
  - Linux
  - 网络
  - 防火墙
---

# iptables

## iptables 中的链

Netfilter 在网络协议栈中提供多个钩子点（hook）；iptables 的内置链挂接到这些钩子上，并按规则处理经过的数据包。常见的五个链是 INPUT、OUTPUT、FORWARD、PREROUTING 和 POSTROUTING。

|链名|作用|
|--|--|
|`INPUT`|发往本机的数据包|
|`OUTPUT`|本机发出的数据包|
|`FORWARD`|经过本机转发的数据包|
|`PREROUTING`|路由前处理（DNAT）|
|`POSTROUTING`|路由后处理（SNAT）|

## iptables 中的表

表（Table） 是按功能分类的规则容器。每个表只在特定的钩子点上注册自己的规则检查函数。

|表名|用途|常用链|
|--|--|--|
|`filter`|**过滤数据包**（默认）|INPUT、OUTPUT、FORWARD|
|`nat`|**网络地址转换**|PREROUTING、POSTROUTING、OUTPUT|
|`mangle`|**修改数据包头部**（TTL、TOS等）|所有链|
|`raw`|**连接追踪豁免**|PREROUTING、OUTPUT|

## 各表包含的链

|表|包含的链|说明|
|--|--|--|
|**filter**|INPUT、FORWARD、OUTPUT|最常用，负责过滤|
|**nat**|PREROUTING、OUTPUT、POSTROUTING|地址转换|
|**mangle**|PREROUTING、INPUT、FORWARD、OUTPUT、POSTROUTING|**全五链都有**|
|**raw**|PREROUTING、OUTPUT|连接追踪豁免|
|**security**（较新）|INPUT、FORWARD、OUTPUT|SELinux 相关|

## iptables命令

Ubuntu 通常由 UFW 管理防火墙规则。若改为直接维护 iptables 规则，应先规划迁移并确认持久化方式；不要在远程 SSH 会话中贸然关闭防火墙，否则可能失去连接。避免同时用多个管理工具修改同一套规则。

### 关闭防火墙服务

#### ubuntu

```
查看服务状态
root@ubuntu24:~# systemctl is-active ufw
active
禁用防火墙服务
root@ubuntu24:~# systemctl disable --now ufw
```

#### rocky

```
查看服务状态
[root@rocky9 ~]# systemctl is-active firewalld
active
关闭防火墙服务
[root@rocky9 ~]# systemctl disable --now firewalld.service
```

### 查看规则

```
iptables -L -n -v           # 列出所有规则（详细数值格式）
iptables -L INPUT -n -v     # 只看 INPUT 链
iptables -t nat -L -n -v    # 查看 nat 表
```

- -L：列出规则（list）
- -n：数字显示IP和端口（不解析域名）
- -v：详细信息（流量统计）

### 添加规则

```
# 允许本地回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许特定端口（SSH）
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 允许特定IP访问80端口
iptables -A INPUT -p tcp -s 192.168.1.100 --dport 80 -j ACCEPT

# 拒绝所有其他输入
iptables -A INPUT -j DROP
```

- -A：追加到链尾（Append）
- -I：插入到链首（Insert），如 iptables -I INPUT 1 ...
- -R    Replace，替换指定编号规则，如 iptables -R INPUT 2 ...
- -p：协议（tcp/udp/icmp/all）
- -s：源地址（source）
- -d：目标地址（destination）
- --dport：目标端口
- --sport：源端口
- -i：入接口（input interface）
- -o：出接口（output interface）
- -j：跳转目标（jump）：ACCEPT/DROP/REJECT/LOG

#### 常用动作（-j target）

|动作|说明|
|--|--|
|`ACCEPT`|允许通过|
|`DROP`|丢弃（静默，不通知对方）|
|`REJECT`|拒绝（返回错误包，如ICMP端口不可达）|
|`LOG`|记录日志（继续匹配下一条）|
|`DNAT`|目标地址转换（nat表）|
|`SNAT`|源地址转换（nat表）|

#### 协议类型 -p 

|值|说明|
|--|--|
|`tcp`|TCP 协议|
|`udp`|UDP 协议|
|`icmp`|ICMP 协议（ping）|
|`all`|所有协议（不写 `-p` 时的默认值）|

#### 协议隐式扩展（不额外写 -m）

当使用 -p tcp 或 -p udp 时，iptables 自动加载对应的协议扩展模块，可直接使用以下选项

##### -p tcp

```
--dport 80              # 目标端口（可写范围：80:443）
--sport 1024:65535      # 源端口
--tcp-flags SYN,ACK,FIN,RST SYN    # 检查标志位（检查SYN,ACK,FIN,RST中哪些被置位，且SYN必须置位）
--syn                   # 等价于 --tcp-flags SYN,RST,ACK,FIN SYN（仅匹配新建连接的SYN包）
```

##### -p udp

```
--dport 53              # 目标端口
--sport 1234            # 源端口
```

#### -m 显式加载扩展匹配模块

```
iptables -m 模块名 [模块选项...]
```

|模块|用途|常用选项|
|--|--|--|
|**`state`**|连接状态匹配（旧版）|`--state NEW,ESTABLISHED,RELATED,INVALID`|
|**`conntrack`**|连接状态匹配（新版，推荐）|`--ctstate NEW,ESTABLISHED,RELATED,INVALID`|
|**`multiport`**|多端口匹配|`--dports 22,80,443` 或 `--sports 1024:65535`|
|**`iprange`**|IP 范围匹配|`--src-range 192.168.1.10-192.168.1.100`|
|**`limit`**|速率限制|`--limit 5/minute --limit-burst 10`|
|**`time`**|时间匹配|`--timestart 09:00 --timestop 18:00 --weekdays Mon,Tue`|
|**`recent`**|动态黑名单/防暴力破解|`--set`, `--rcheck`, `--seconds 60`, `--hitcount 3`|
|**`string`**|包内容字符串匹配|`--string "badword" --algo bm`|
|**`comment`**|规则注释|`--comment "Allow SSH from office"`|
|**`mac`**|MAC 地址匹配|`--mac-source 00:11:22:33:44:55`|

### 删除规则

```
# 按规则内容删除
iptables -D INPUT -p tcp --dport 80 -j ACCEPT

# 按行号删除（需先查看编号）
iptables -L INPUT --line-numbers
iptables -D INPUT 2
```

### 清空规则

```
iptables -F          # 清空当前表（默认 filter）中的规则
iptables -X          # 删除自定义链
iptables -Z          # 清空计数器
```

### 规则保存与还原

```
iptables-save > iptables.rules
iptables-restore < iptables.rules
```

<br/>

## 面试题

### 1.什么是 iptables？

iptables 是 Linux 内核 netfilter 框架的用户态配置接口。它通过操作内核中的规则集，控制网络数据包在 IP 层的流转行为，包括过滤（允许/拒绝）、修改（NAT/QoS 标记）和重定向。

本质：iptables 本身不处理数据包，它只是将规则写入内核；真正的包处理由内核 netfilter 钩子完成。

### 2.iptables 的基本结构是什么？

|层级|说明|
|--|--|
|**表（Table）**|按功能分类的规则容器：`filter`、`nat`、`mangle`、`raw`、`security`|
|**链（Chain）**|内核协议栈中的 5 个钩子点：`PREROUTING`、`INPUT`、`FORWARD`、`OUTPUT`、`POSTROUTING`|
|**规则（Rule）**|由匹配条件（`-p`、`-s`、`-m` 等）和动作（`-j`）组成的具体条目|

### 3.iptables 的匹配条件有哪些？

#### 通用匹配（无需 -m）

- -p tcp|udp|icmp|all：协议
- -s 192.168.1.0/24：源地址
- -d 10.0.0.1：目标地址
- -i eth0：入接口
- -o eth0：出接口

#### 隐式扩展（-p 自动加载）

- -p tcp：--dport、--sport、--tcp-flags、--syn
- -p udp：--dport、--sport
- -p icmp：--icmp-type

#### 显式扩展（需 -m）

- -m conntrack --ctstate NEW,ESTABLISHED：连接状态
- -m multiport --dports 22,80,443：多端口
- -m iprange --src-range 192.168.1.10-192.168.1.100：IP 范围
- -m limit --limit 5/minute：速率限制
- -m time --timestart 09:00：时间控制
- -m recent：动态黑名单

### 4.如何设置一个简单的防火墙规则？

```
# 清空现有规则
iptables -F
iptables -X

# 默认策略：拒绝输入，允许输出和转发
iptables -P INPUT DROP
iptables -P OUTPUT ACCEPT
iptables -P FORWARD DROP

# 允许本地回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 允许 SSH、HTTP、HTTPS
iptables -A INPUT -p tcp -m multiport --dports 22,80,443 -j ACCEPT

# 允许 ping（可选）
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# 记录并丢弃其他尝试（调试用）
iptables -A INPUT -j LOG --log-prefix "IPTABLES_DROP: "
iptables -A INPUT -j DROP
```

### 5.如何持久化 iptables 规则？

```
iptables-save > iptables.rules
iptables-restore < iptables.rules
```

### 6.iptables 和 firewalld 的区别是什么？

|特性|iptables|firewalld|
|--|--|--|
|**本质**|直接操作内核 netfilter 规则|基于 iptables/nftables 的**动态防火墙管理守护进程**|
|**规则更新**|需全部重载（`-F` 后重建）|支持**运行时**增删规则，不中断现有连接|
|**区域概念**|无|有（public、internal、trusted 等），按接口分配|
|**语法**|命令行逐条操作|使用 `firewall-cmd`，支持 XML 配置|
|**底层**|直接写 netfilter|底层后端取决于发行版、版本及配置；较新的系统常使用 nftables 后端|
|**适用场景**|服务器脚本化、精细化控制|桌面、需要频繁动态调整的场景|

firewalld 不是 iptables 的替代品，而是管理层；你仍然可以通过 iptables -L 看到 firewalld 生成的底层规则。

### 7.如何使用 iptables 实现端口转发？

```
# 0. 开启 IPv4 转发并按发行版方式持久化
sysctl -w net.ipv4.ip_forward=1

# 1. DNAT：修改目标地址（PREROUTING）
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80

# 2. SNAT/MASQUERADE：确保回程流量经过网关（POSTROUTING）
# 如果网关与 192.168.1.10 同网段，且 192.168.1.10 的网关指向本机，可省略
iptables -t nat -A POSTROUTING -p tcp -d 192.168.1.10 --dport 80 -j MASQUERADE

# 3. filter 表允许转发
iptables -A FORWARD -p tcp --dport 80 -d 192.168.1.10 -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### 8.iptables 的性能如何优化？

#### 1.规则排序优化

高频命中的规则放前面：将 ESTABLISHED,RELATED 的允许规则放在链的最前面，避免每个回包遍历大量规则。

DROP 规则前置：对于明确要拒绝的流量（如已知攻击源），尽早 DROP。

```
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT  # 最高频
iptables -A INPUT -p tcp --dport 22 -j ACCEPT                           # 高频
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -s 10.0.0.0/8 -j DROP                                 # 明确拒绝
iptables -A INPUT -j DROP                                               # 默认拒绝
```

#### 2.减少连接追踪负载

对不需要追踪的大流量（如 DNS、NTP）跳过 conntrack

```
iptables -t raw -A PREROUTING -p udp --dport 53 -j CT --notrack
iptables -t raw -A PREROUTING -p udp --dport 123 -j CT --notrack
```

#### 3.使用 ipset 替代大量单 IP 规则

```
ipset create blacklist hash:ip
ipset add blacklist 1.2.3.4
ipset add blacklist 5.6.7.8
iptables -A INPUT -m set --match-set blacklist src -j DROP
```

#### 4.内核参数调优

```
# 增大 conntrack 表
echo 2000000 > /proc/sys/net/netfilter/nf_conntrack_max

# 缩短超时时间（高并发场景）
echo 300 > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_established
```

#### 5.开机自动加载规则

### 9.如何调试 iptables 规则？

#### 1.使用 LOG 目标

在可疑规则前后插入日志

```
iptables -A INPUT -p tcp --dport 22 -j LOG --log-prefix "SSH_HIT: " --log-level 4
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
查看日志：dmesg -T | grep SSH_HIT 或 journalctl -k | grep SSH_HIT
```

####  2.查看规则计数器

```
iptables -L -n -v
关注 pkts 和 bytes 列，确认规则是否被命中。
```

#### 3.逐步测试法

```
从最简单的规则开始（如仅允许 lo），逐步添加并测试，定位导致问题的规则。
```

### 10.iptables 如何与 NAT 配合使用？

|类型|链|目标|功能|
|--|--|--|--|
|**DNAT**|`PREROUTING`、`OUTPUT`|`DNAT`、`REDIRECT`|修改目标地址/端口，用于端口转发、透明代理|
|**SNAT**|`POSTROUTING`|`SNAT`、`MASQUERADE`|修改源地址，用于共享上网|

nat 表只做地址转换，不决定数据包是否被允许通过。必须在 filter 表的 FORWARD 链中显式允许转发流量，否则 DNAT 后的包会被默认策略丢弃。
