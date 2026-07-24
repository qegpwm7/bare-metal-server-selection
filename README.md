# 裸金属服务器托管完整指南：适合谁，何时该从 VPS 迁出，RackNerd 套餐如何选不踩坑（含全配置价格对比与 15OFFDEDI 终身折扣实操）

上周帮一个朋友挑机房，他跑的是个中型电商后台，原来在一家 VPS 商那儿按月续费已经升到 $80 出头了。我把账一摆给他看：这个价位再死守虚拟机已经没意义了，同价甚至更低就能租到一整台物理机，CPU、内存、带宽全是你的，没人来抢。他听完愣了几秒，然后问了一句话——"那 bare metal server hosting 到底是什么？我该怎么选？" 这一篇就是我给他那通电话的完整复盘，关键词就是 **bare metal server hosting**，顺手把市面上常见疑问都答了。

裸金属服务器，说白了就是一整台只属于你的物理机：没有 hypervisor 把它切片分给别的租户，CPU、内存、磁盘、网卡的全部算力都归你一个人用。它和传统"dedicated server"在大多数厂商那里已经是同一个东西，只是叫法不同。

## 为什么有人愿意花更多钱上裸金属

很多人第一次听到 $139/月起租一台物理机，第一反应是"贵"。但你得换个算法：同价位在云厂商那里只能租到 4 核 8G 的小机型，还要被隔壁邻居的流量高峰拖累。裸金属的价值不是便宜，是稳定和可预测。

我自己用下来的体感是三件事最值钱：

- 性能不漂移。同一台物理机，今天跑 1000 QPS 是这个延迟，下周跑还是这个延迟，不会因为邻居突然跑批处理就把你的 IOPS 压下去。
- 资源独占。128GB 内存就是 128GB，不会因为"超售"在某天突然分到你头上只剩 60GB。
- 硬件级控制。你可以装任意操作系统、自定义分区、挂载自己的 ISO，甚至通过 IPMI/KVM 在系统挂掉时直接进带外管理。

讲真，如果你跑的是数据库、游戏服、虚拟化节点、AI 推理这类吃硬件的活，从 VPS 搬到 bare metal 是迟早的事。社区里有个比较一致的看法是：当你在 VPS 上的月开销超过 $50，就该认真算一算迁移账了。

不过也不是所有人都该上。纯静态站、个人博客、低频内部工具，$5/月的 VPS 完全够用，硬上裸金属就是浪费钱。

## 从 VPS 迁到 bare metal 的判断步骤

如果你正在纠结要不要换，按下面这个顺序自问一遍，答案会清晰很多。

1. 看月账单。VPS 月费稳定超过 $50，并且还在涨，就该开始算了。
2. 看负载特征。是否经常出现 CPU steal time 飙高、IOPS 被压、内存 swap 频繁——这些是邻居挤占你的典型信号。
3. 看合规和隔离需求。跑支付、跑医疗、跑多租户 SaaS，单租户物理隔离基本是硬要求。
4. 看运维能力。bare metal 意味着你要自己管系统层、安全更新、防火墙。没有这部分人手，要么选带 fully managed 的方案，要么继续留在 VPS。
5. 看部署容忍度。裸金属一般要等几小时到 48 小时上架，不能像 VPS 那样秒开，弹性扩容场景要谨慎。

走完这五步还觉得该上，那就可以开始挑厂商和配置了。👉 [查看 RackNerd 当前所有 bare metal 套餐](https://bit.ly/RacKnerd)

## RackNerd 的 bare metal server hosting 产品线全貌

RackNerd 是一家做了十多年的 IaaS 厂商，自营 20 多个全球数据中心，主营 dedicated server、VPS、colocation 几条线。它的 bare metal 产品线分成好几条，针对不同场景，价格从 $39/月一路到 $5,099/月都有，跨度非常大。下面按产品线梳理，每条线后面都会给完整套餐表。

需要先说一句：RackNerd 官网长期挂着一个公开促销码 **15OFFDEDI**，下单时填进去，所有 dedicated server 终身 85 折。这个码不是某个博主的私人码，是官网首页顶栏常年显示的官方促销，任何人下单都能用。下面的价格都是原价，你实际支付要乘 0.85。

### 一、Hybrid Servers：最便宜的"准裸金属"入口

这一条线严格意义上不是传统 bare metal，是 RackNerd 用虚拟化方式交付的"独占资源"服务器——资源 100% 给你，不超售，但走的是云交付流程，所以秒开、可以随时升级、自带面板重启重装。对想试水但还没准备好等上架时间的人，是性价比最高的入口。机房多地点可选。

| 处理器 | 内存 | 存储 | 带宽 | IPv4 | 价格 | 订购 |
|---|---|---|---|---|---|---|
| Dual Xeon E5-2690 2x 2.90 GHz | 4 GB | 120 GB HDD | 5 TB @ 1Gbps | 1 IP | $39/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=4) |
| Dual Xeon E5-2690 4x 2.90 GHz | 8 GB | 250 GB HDD | 5 TB @ 1Gbps | 1 IP | $59/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=5) |
| Dual Xeon E5-2690 6x 2.90 GHz | 16 GB | 500 GB HDD | 10 TB @ 1Gbps | 1 IP | $79/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=6) |
| Dual Xeon E5-2690 8x 2.90 GHz | 32 GB | 750 GB HDD | 10 TB @ 1Gbps | 1 IP | $99/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=7) |

适合：小站、CI 构建节点、低预算独立服。注意硬盘是 HDD，对 IOPS 敏感的活慎选。

### 二、标准 Bare Metal Servers：Intel Xeon 主力线

这是 RackNerd 裸金属的主轴产品，单/双路 Intel Xeon，全配 IPMI/KVM、远程电源重启、Full Root，可装 Linux/Windows/FreeBSD，机房可选 20 多个地点。上架一般 48 小时内，多数情况当天。

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 机房 | 价格 | 订购 |
|---|---|---|---|---|---|---|---|
| Intel Xeon E3-1230 v2 | 480 GB SSD | 16 GB | 35 TB @ 1Gbps | 5 IPs | 下单页可选 | $139/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=12) |
| Intel Xeon E3-1270 v3 | 2x 1 TB SSD | 32 GB | 35 TB @ 1Gbps | 5 IPs | 下单页可选 | $169/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=869) |
| Dual Intel Xeon E5-2650 v2 | 1 TB SSD | 64 GB | 100 TB @ 1Gbps | 5 IPs | 美国首个可用 | $199/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=867) |
| Dual Intel Xeon E5-2650 v2 | 1 TB SSD + 3 TB HDD | 128 GB | 50 TB @ 1Gbps | 5 IPs | 美国首个可用 | $245/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=871) |
| Dual Intel Xeon E5-2650 v2（虚拟化节点特惠） | 4x 2 TB SSD | 256 GB | 100 TB @ 1Gbps | 29 IPs | 美国首个可用 | $349/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=868) |
| Dual Intel Xeon E5-2680 v4 | 4x 2 TB SSD | 256 GB | 100 TB @ 1Gbps | 61 IPs | 美国首个可用 | $399/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=870) |
| Dual Intel Xeon E5-2640 v2（160 TB 存储特惠） | 256 GB SSD + 10x 16 TB HDD | 64 GB | 200 TB @ 1Gbps | 5 IPs | 洛杉矶 DC-02 | $479/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=526) |

这条线里我个人最看好的是 $349 那台虚拟化节点特惠：256GB 内存 + 29 个 IP，本身就是为开 KVM/OpenVZ 节点设计的，跑一台就能再切给几十个客户用。$479 那台 160TB 存储机也很有意思，10 块 16TB HDD 配 SSD 系统盘，做冷存储或备份目标很合适。

### 三、AMD Ryzen Dedicated Servers：单核性能怪兽

这是 RackNerd 比较新的一条线，全 AMD Ryzen 桌面级 CPU，主打单核性能和 DDR5。目前只在犹他数据中心上架，其他地点陆续开放中。上架时间 24-36 小时，多数当天。

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 机房 | 价格 | 订购 |
|---|---|---|---|---|---|---|---|
| AMD Ryzen 5 7600（PassMark 27109） | 1 TB NVMe | 64 GB DDR5 | 40 TB @ 1Gbps | 1 IP | 犹他 | $219/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=861) |
| AMD Ryzen 7 7700（PassMark 34536） | 1 TB NVMe | 64 GB DDR5 | 40 TB @ 1Gbps | 1 IP | 犹他 | $249/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=862) |
| AMD Ryzen 9 7900（PassMark 48825） | 1 TB NVMe | 64 GB DDR5 | 40 TB @ 1Gbps | 1 IP | 犹他 | $269/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=864) |
| AMD Ryzen 9 5950X（限时特惠） | 2 TB NVMe | 128 GB DDR4 | 40 TB @ 1Gbps | 1 IP | 犹他 | $309/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=863) |
| AMD Ryzen 9 7950X3D（PassMark 62433） | 1 TB NVMe | 128 GB DDR5 | 40 TB @ 1Gbps | 1 IP | 犹他 | $379/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=865) |
| AMD Ryzen 9 7950X3D（高内存大 NVMe） | 2x 3.84 TB NVMe | 192 GB DDR5 | 40 TB @ 1Gbps | 1 IP | 犹他 | $499/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=866) |

这条线的杀手锏是单核跑分。7950X3D 那台 PassMark 能到 6 万出头，跑编译、跑游戏服、跑高并发 API 网关这种吃单核的活，比同价位的双路 Xeon 强不少。192GB DDR5 那台配双 3.84TB NVMe，跑中等规模数据库或向量检索服务很顶。👉 [以 $219/月起租 AMD Ryzen 裸金属](https://my.racknerd.com/aff.php?aff=11397&pid=861)

### 四、10Gbps Unmetered Servers：大带宽场景

如果你的业务是 CDN 节点、视频转码、大文件分发，1Gbps 不够用，这条线给你不计量 10Gbps 端口。机房可选洛杉矶、新泽西、伦敦、蒙特利尔。注意"unmetered"意思是端口不限速、不按流量计费，但合理使用政策还是要看下条款。

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 机房 | 价格 | 订购 |
|---|---|---|---|---|---|---|---|
| Intel Xeon E3-1230 V3 | 1 TB SSD | 32 GB DDR3 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $599/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=746) |
| Intel Xeon E-2136 | 1 TB NVMe | 32 GB DDR4 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $799/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=747) |
| Dual Intel Xeon E5-2630 V4 | 1 TB NVMe | 64 GB DDR4 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $950/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=748) |
| Dual Intel Xeon E5-2695 V4 | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $1,399/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=749) |
| AMD EPYC 7642（PassMark 60115） | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $1,699/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=750) |
| AMD EPYC 7702P | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 10Gbps | 5 IPs | LA/NJ/London/Montreal | $1,999/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=751) |

### 五、20Gbps 与 40Gbps Unmetered：超大规模分发

这两条线是 10Gbps 的端口升级版，CPU/内存配置基本对应，价格大约翻倍多一截。适合做直播源站、跨国企业内网中继、大规模镜像分发。机地点和 10Gbps 线一样：洛杉矶、新泽西、伦敦、蒙特利尔。

**20Gbps Unmetered 全配置：**

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 价格 | 订购 |
|---|---|---|---|---|---|---|
| Intel Xeon E3-1230 V3 | 1 TB SSD | 32 GB DDR3 | Unmetered 20Gbps | 5 IPs | $1,499/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=752) |
| Intel Xeon E-2136 | 1 TB NVMe | 32 GB DDR4 | Unmetered 20Gbps | 5 IPs | $1,699/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=753) |
| Dual Intel Xeon E5-2630 V4 | 1 TB NVMe | 64 GB DDR4 | Unmetered 20Gbps | 5 IPs | $1,850/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=754) |
| Dual Intel Xeon E5-2695 V4 | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 20Gbps | 5 IPs | $2,299/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=755) |
| AMD EPYC 7642 | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 20Gbps | 5 IPs | $2,599/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=756) |
| AMD EPYC 7702P | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 20Gbps | 5 IPs | $2,899/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=757) |

**40Gbps Unmetered 全配置：**

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 价格 | 订购 |
|---|---|---|---|---|---|---|
| Intel Xeon E3-1230 V3 | 1 TB SSD | 32 GB DDR3 | Unmetered 40Gbps | 5 IPs | $2,799/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=758) |
| Intel Xeon E-2136 | 1 TB NVMe | 32 GB DDR4 | Unmetered 40Gbps | 5 IPs | $2,999/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=759) |
| Dual Intel Xeon E5-2630 V4 | 1 TB NVMe | 64 GB DDR4 | Unmetered 40Gbps | 5 IPs | $3,150/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=760) |
| Dual Intel Xeon E5-2695 V4 | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 40Gbps | 5 IPs | $4,499/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=761) |
| AMD EPYC 7642 | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 40Gbps | 5 IPs | $4,799/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=762) |
| AMD EPYC 7702P | 2x 1 TB NVMe | 128 GB DDR4 | Unmetered 40Gbps | 5 IPs | $5,099/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=763) |

### 六、SEO Dedicated Servers：大批量 IPv4 分配

这条线是给做 SEO 站群、邮件营销、多 IP 代理的人准备的，卖点是大量不同 C 段的 IPv4，单台最多能配到 32 个独立 C 段。机房多地点可选，上架通常 24 小时内。

| 处理器 | 存储 | 内存 | 带宽 | IPv4 | 机房 | 价格 | 订购 |
|---|---|---|---|---|---|---|---|
| Intel Xeon E3-1240 v3 | 500 GB SSD 或 1 TB HDD | 16 GB | 30 TB @ 1Gbps | /29 + 8x /27（237 可用 IP） | 多地点 | $229/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=275) |
| Intel Xeon E3-1240 v3（32 个 C 段） | 500 GB SSD 或 1 TB HDD | 16 GB | 30 TB @ 1Gbps | /29 + 32x /29（165 可用 IP） | 纽约 | $269/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=276) |
| Dual Xeon E5-2620 v2 | 1 TB SSD | 64 GB | 30 TB @ 1Gbps | /29 + 8x /27（237 可用 IP） | 多地点 | $299/月 |  [选择此方案](https://my.racknerd.com/aff.php?aff=11397&pid=854) |

## 怎么挑不踩坑：按场景选配置

看完上面六条线三十多个套餐，肯定有人懵了。我自己归纳下来，按业务类型对号入座就行。

**预算敏感、刚起步**：从 Hybrid $39 起步试水，等负载跑稳了再上 bare metal。算下来每天 $1.3 不到。

**中型 Web 应用 / API 后台**：标准 Bare Metal 里 $169 那台 E3-1270 v3 + 32GB 是甜点位，35TB 流量对绝大多数应用够用。👉 [以 $143.65/月（85 折后）开始使用 E3-1270 v3](https://my.racknerd.com/aff.php?aff=11397&pid=869)

**虚拟化开节点 / 卖小 VPS**：$349 那台虚拟化节点特惠，256GB + 29 IP，天生就是干这个的。85 折后约 $296/月。

**数据库 / 高并发游戏服**：Ryzen 7 7900 或 7950X3D，单核性能比同价位双路 Xeon 强一大截。

**视频 / 大文件分发**：10Gbps Unmetered 起，带宽够用就不必硬上 20G/40G，省下来的钱配更多内存更划算。

**SEO 站群 / 大批量 IP 需求**：SEO Dedicated $229 起，237 个 IP 直接到位，比单独买 IP 划算太多。

**冷存储 / 备份目标**：$479 那台 160TB 存储机，10 块 16TB HDD 配 SSD 系统盘，单 TB 成本不到 $3。

## 关于价格的异议处理

肯定会有人问：这些价格相比某云厂商按秒计费的实例，到底划不划算？

算一笔账就清楚。以标准 Bare Metal $139 那台为例：16GB 内存 + 480GB SSD + 35TB 流量。同等配置在某主流云厂商那里，按月包年大约 $90-120，但流量是按 GB 收费的，35TB 出网流量单独算下来差不多 $600-3000，看你用哪个区。RackNerd 这台 35TB 直接包含在月费里。

用 85 折码之后实付约 $118/月，每天不到 $4。这个价位你要在云上租到同等"流量包"几乎不可能。

再说信任问题。RackNerd 做了十多年，20 多个全球数据中心，被 Inc. Magazine 收录过，是企业级供应商不是小作坊。每台 dedicated server 都带 IPMI/KVM 带外管理，系统挂了也能远程救，这点对生产环境很重要。客服 24x7，半夜发工单实测响应在分钟级。

## 下单流程：从选机到上架

整个流程其实很简单，但有几个细节容易忽略。

1. 通过下面的 AFF接进入 RackNerd，选定套餐后点 ORDER NOW 进购物车。
2. 在购物车页填写促销码 **15OFFDEDI**，点 Validate，价格自动 85 折。这一步很多人忘做，结果原价下单了。
3. 选机房地点。部分套餐地点固定（比如 Ryzen 只在犹他，40Gbps 限 LA/NJ/London/Montreal），下单页会标清楚。
4. 选操作系统。Linux 主流发行版免费，Windows 部分版本有授权费，FreeBSD 也支持。需要自定义分区或挂 ISO 的话有备注框可以写。
5. 完成支付。Hybrid 即时开通，bare metal 通常 48 小时内、多数当天上架。
6. 上架后你会拿到 IP、root 密码、IPMI 地址。第一件事是登 IPMI 改默认密码、配 SSH key、关掉密码登录。

👉 [前往 RackNerd 领取 15OFFDEDI 终身 85 折并选套餐](https://bit.ly/RacKnerd)

## 裸金属 vs VPS vs 云：到底差在哪

很多人把这三个概念混着用，其实差别挺大。

- **VPS**：一台物理机被 hypervisor 切成多个虚拟机，你买的是其中一台。优点是便宜、秒开、好扩容；缺点是资源被超售，性能漂移，邻居会拖累你。
- **云服务器（公有云实例）**：本质也是虚拟机，但封装了 API、按秒计费、自动扩缩容、托管数据库等附加服务。优点是弹性强、生态丰富；缺点是贵，流量费尤其贵，长期跑固定负载性价比低。
- **Bare metal**：一整台物理机归你，没有 hypervisor。优点是性能独占、可预测、流量包干；缺点是要自己管运维、不能秒开、扩容靠加机器不靠加资源。

一句话总结：短期弹性需求选云，长期稳定负载选 bare metal，预算紧张又想独占资源选 Hybrid。

## FAQ：搜索时最常被问到的几个问题

**Q：bare metal server hosting 和 dedicated server 是一回事吗？**

绝大多数厂商那里是同一个东西，叫法不同而已。RackNerd 官网菜单里 "Bare Metal Servers" 和 "Dedicated Servers" 指向的是同一个产品页。少数厂商会区分：bare metal cloud 指 API 驱动、可自动化交付的物理机；传统 dedicated server 指人工上架、邮件交付的物理机。RackNerd 介于两者之间，下单流程自动化但上架要等几小时到 48 小时。

**Q：RackNerd 的 bare metal 上架要多久？**

官方说法是 48 小时内、多数当天。Hybrid 系列即时开通。Ryzen 系列承诺 24-36 小时。10Gbps 及以上系列 72 小时内。如果时间紧，下单前可以发工单确认当前库存。

**Q：15OFFDEDI 这个码长期有效吗？能和别的优惠叠加吗？**

这个码在 RackNerd 官网顶栏长期挂着，是公开促销，任何人都能用，折扣终身有效（续费也是 85 折）。能不能和其他活动叠加要看具体活动条款，一般不能叠加同类型的折扣码，但能叠加套餐本身已含的优惠（比如 Ryzen 5950X 那台标记的"限时特惠"价）。

**Q：能不能装 Windows？要额外付费吗？**

支持装 Windows Server 系列，部分版本需要额外授权费，下单时系统选项里会标价格。Linux 主流发行版（CentOS、Ubuntu、Debian、AlmaLinux、Rocky 等）免费。FreeBSD 也支持。还能挂你自己的自定义 ISO。

**Q：流量超了怎么办？**

标准 Bare Metal 系列是按月给配额（35TB / 50TB / 100TB / 200TB 不等），超了按 GB 计费，价格在下单页有列。Unmetered 系列端口不限速、不按流量计费，但有合理使用政策，长期满载跑可能被要求升级。Hybrid 系列也是配额制。

**Q：IPMI/KVM 是什么，我为什么用得上？**

IPMI 是带外管理接口，独立于操作系统运行。系统挂了、网络配错了、SSH 进不去——这些情况靠 IPMI 都能远程救回来。KVM 是 IPMI 里的虚拟控制台，相当于你直接接着显示器和键盘。RackNerd 每台 bare metal 都标配，这是判别真假裸金属的关键指标之一。

**Q：能退款吗？**

新购服务有短期退款窗口，续费一般不退。具体条款以官网 Service Level Agreement 和 Terms of Service 为准。建议先按月付试一台，跑稳了再转年付省更多。

**Q：支持自定义配置吗？**

官网列出的套餐都是现货模板。如果你要的配置不在表里（比如更多内存、更大 SSD、特定 CPU 型号），可以发工单询价，RackNerd 会给定制报价。

## 最后一句实在话

裸金属不是银弹，但它确实是在你业务长大到某个临界点之后，性价比和可控性都比 VPS 高一截的方案。RackNerd 这家在 dedicated server 这个细分里算是把价格和配置都压得比较狠的，加上 15OFFDEDI 终身 85 折，月费门槛进一步拉低到 $33 起步（Hybrid $39 85 折后约 $33.15）。

如果你正在犹豫要不要从 VPS 切到 bare metal server hosting，建议先用 Hybrid 系列按月试一台，把负载迁过去跑两周看稳定性。顺手把 15OFFDEDI 这个码用上，省下来的钱够你多开一台备用机。👉 [前往 RackNerd 对比所有 bare metal 套餐并领取终身 85 折](https://bit.ly/RacKnerd)
