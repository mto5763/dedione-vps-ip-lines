# dedione原生ip vps 是不是真原生？洛杉矶四条线路怎么选、多少钱够用、能解锁 TikTok 和 ChatGPT 吗（附全套餐价格表）

dedione原生ip vps 的原生 IP 站得住。几份第三方测评用不同的 IP 检测库查过，都判定为美国原生 IP，属性是 IDC 机房 IP，不是住宅 IP，TikTok、ChatGPT、Netflix 这些美区服务基本能开。入手门槛也低，洛杉矶 Global 入门款 2核1G、20G SSD、1TB 月流量是 **$3.99/月**，年付特价档做到过 **$12.99/年**。

它不适合当算力机。有测评的 UnixBench 单核跑分 688 和 681，FIO 4K 读写从 26MB/s 到 226MB/s 不等，跑编译、跑高并发数据库会很难受。

下面按价格表、解锁情况、线路选择、真实成本的顺序写。只想快速决定的，看完这段速览就够。

> 电信宽带优先 CN2GIA 年付（1核1G $59/年）；联通选 CMIN2+CUII 年付（$29.99/年起），或走 AS4837 的 CN 线；只做外贸站、看美区流媒体、不挑延迟，Global 月付 $3.99 那台最省。移动宽带别买 Global。
> 👉 [打开 DediOne 当前在售套餐与价格](https://dedione.com/aff.php?aff=786)

## 全部套餐与价格

以下配置和价格按官网产品页与 Special 专区整理，测试 IP 一并给出，可以先 ping 再决定。库存和价格随时变动，下单页显示的为准。

### 洛杉矶 Global 国际线路（月付，测试 IP 77.73.14.1）

| 套餐 | 配置 | 存储 | 流量 / 端口 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| LAX.VPS.INTL.2C1G20G | 2核 / 1G | 20G SSD | 1TB / 1Gbps | $3.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=221) |
| LAX.VPS.INTL.2C2G40G | 2核 / 2G | 40G SSD | 2TB / 1Gbps | $7.99/月 | [ 查看该档](https://dedione.com/store/los-angeles-kvm-vps-global?aff=786) |
| LAX.VPS.INTL.2C4G80G | 2核 / 4G | 80G SSD | 3TB / 1Gbps | $15.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=223) |
| LAX.VPS.INTL.4C8G160G | 4核 / 8G | 160G SSD | 4TB / 1Gbps | $29.99/月 | [ 查看该档](https://dedione.com/store/los-angeles-kvm-vps-global?aff=786) |
| LAX.VPS.INTL.UM.2C4G40G | 2核 / 4G | 40G SSD | 不限 / 200Mbps | $39/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=225) |
| LAX.VPS.INTL.UM.4C8G80G | 4核 / 8G | 80G SSD | 不限 / 500Mbps | $79/月 | [ 查看该档](https://dedione.com/store/los-angeles-kvm-vps-global?aff=786) |

### 洛杉矶中国方向（测试 IP：CN 线 195.242.178.1，CMIN2+CUII 188.255.157.1，CN2GIA 77.73.8.1）

| 套餐 | 配置 | 存储 | 流量 / 端口 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| LAX.VPS.CN.2C1G20G | 2核 / 1G | 20G SSD | 1TB / 1Gbps | $7.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=45) |
| LAX.VPS.CN.2C4G80G | 2核 / 4G | 80G SSD | 3TB / 1Gbps | $24.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=47) |
| LAX.VPS.CN.4C8G160G | 4核 / 8G | 160G SSD | 4TB / 1Gbps | $34.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=48) |
| LAX.VPS.CN.UM.1C2G20G | 1核 / 2G | 20G SSD | 不限 / 30Mbps | $17.99/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=230) |
| LAX.VPS.CMIN2.1C1G10G-Annual | 1核 / 1G | 10G NVMe | 500G / 月 | $29.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=243) |
| LAX.VPS.CMIN2.2C2G20G-Annual | 2核 / 2G | 20G NVMe | 1TB / 月 | $59.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=244) |
| LAX.VPS.CMIN2.4C4G50G-Annual | 4核 / 4G | 50G NVMe | 2TB / 月 | $119.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=246) |
| LAX.VPS.CN2.1C1G10G-Annual | 1核 / 1G | 10G NVMe | 500G / 月 | $59/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=239) |
| LAX.VPS.CN2.2C2G20G-Annual | 2核 / 2G | 20G NVMe | 1TB / 月 | $118/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=240) |
| LAX.VPS.CN2.4C4G50G-Annual | 4核 / 4G | 50G NVMe | 2TB / 月 | $236/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=242) |

官网对这三类的写法是：CN 线为 `China Direct Optimized (4134 / 4837 / 58453)`；CMIN2+CUII 是移动走 CMIN2、联通走 CUII/AS9929；CN2GIA 是电信走 CN2GIA、移动走 CMIN2、联通走 CUII/AS9929。

### 堪萨斯 KVM 与 HDD（测试 IP 185.34.144.8）

| 套餐 | 配置 | 存储 | 流量 / 端口 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| KC-KVM-512MB | 1核 / 512MB | 10G NVMe | 不限 / 1Gbps | $2/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=189) |
| KC-KVM-1GB | 1核 / 1G | 20G NVMe | 不限 / 1Gbps | $3.5/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=190) |
| KC-KVM-2GB | 1核 / 2G | 40G NVMe | 不限 / 1Gbps | $7/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=191) |
| KC-KVM-4GB | 2核 / 4G | 80G NVMe | 不限 / 1Gbps | $15/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=192) |
| KC-KVM-8GB | 4核 / 8G | 160G NVMe | 不限 / 1Gbps | $30/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=193) |
| KC-KVM-12GB | 6核 / 12G | 240G NVMe | 不限 / 1Gbps | $45/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=194) |
| KC-HDD-1TB | 1核 / 1G | 1TB HDD RAID10 | 不限 / 1Gbps | $5/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=195) |
| KC-HDD-2TB | 1核 / 2G | 2TB HDD RAID10 | 不限 / 1Gbps | $10/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=196) |
| KC-HDD-3TB | 1核 / 3G | 3TB HDD RAID10 | 不限 / 1Gbps | $15/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=197) |
| KC-HDD-4TB | 2核 / 4G | 4TB HDD RAID10 | 不限 / 1Gbps | $20/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=198) |
| KC-HDD-5TB | 2核 / 4G | 5TB HDD RAID10 | 不限 / 1Gbps | $25/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=199) |
| KC-HDD-6TB | 4核 / 8G | 6TB HDD RAID10 | 不限 / 1Gbps | $30/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=200) |
| KC-HDD-7TB | 4核 / 8G | 7TB HDD RAID10 | 不限 / 1Gbps | $35/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=201) |
| KC-HDD-8TB | 8核 / 16G | 8TB HDD RAID10 | 不限 / 1Gbps | $40/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=202) |

堪萨斯 KVM 的 8GB 与 12GB 两档给 2 个 IPv4，其余 1 个 IPv4 加 2 个 IPv6；HDD 系列只写 1 个 IPv4。

### 年付 Special 专区

| 套餐 | 配置 | 存储 | 流量 / 端口 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 20260520-LAX.VPS.INTL.1C1G20G-Special-12.99 | 1核 / 1G | 20G SSD | 1TB / 1Gbps | $12.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20260520-LAX.VPS.CN.1C1G20G-Special-12.99 | 1核 / 1G | 20G SSD | 不限 / 100Mbps | $12.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20260520-LAX.VPS.CN.2C2G40G-Special-25.99 | 2核 / 2G | 40G SSD | 不限 / 200Mbps | $25.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20260606-LAX.VPS.CMIN2.1C1G10G-Special-19.99 | 1核 / 1G | 10G SSD | 不限 / 5Mbps | $19.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20261204-LAX.VPS.CMIN2.1C2G10G-Special-39.99 | 1核 / 2G | 10G SSD | 不限 / 10Mbps | $39.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20260616-KC.VPS.CN.1C1G30G-Special-12.99 | 1核 / 1G | 30G NVMe | 不限 / 100Mbps | $12.99/年 | [ 查看库存](https://dedione.com/store/special-vps-plans?aff=786) |
| 20260616-KC.VPS.CN.2C2G50G-Special-25.99 | 2核 / 2G | 50G NVMe | 不限 / 200Mbps | $25.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=250) |
| 20250927-KC-Special-12.99 | 1核 / 1G | 20G NVMe | 2TB / 1Gbps | $12.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=203) |
| 20250927-KC-Special-20.99 | 1核 / 2G | 40G NVMe | 4TB / 1Gbps | $20.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=204) |
| 20250927-KC-Special-40.99 | 2核 / 4G | 80G NVMe | 8TB / 1Gbps | $40.99/年 | [ 下单](https://dedione.com/aff.php?aff=786&pid=205) |

Special 专区缺货是常态。整理时看到 $12.99 那几档多数显示 0 台可售，$25.99 的洛杉矶 CN（21 台）和堪萨斯 CN（28 台）还有货，CMIN2 的 $39.99 档显示 209 台。

### 独立服务器与多 IP 机型

| 机型 | 配置 | 网络 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| 硅谷 SV1-E3 | E3 / 100Mbps 不限流量 | AS4134+4837+58453 | $45/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=145) |
| 硅谷 SV2-E5 | 双路 E5 / 1Gbps 可选 | China Optimized | $80/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=152) |
| 硅谷 SV5-E5 | 64G 内存 | China Optimized | $120/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=155) |
| 香港 HK1-E3 | 4C8T / 8G / 240G SSD | 15Mbps | $59/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=181) |
| 香港 HK3-E5 | 6C12T / 16G / 480G SSD | 30Mbps China Premium | $79/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=183) |
| 香港 HK5-Gold | Gold 6138 / 20C40T / 1T SSD | 高负载档 | $149/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=185) |
| 香港多 IP | E5-2630L / 32G / 1T HDD | 5+4×61 可用 IP / 10Mbps 不限 | $230/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=138) |
| 韩国 KR1-E3 | 4C8T / 16G / 240G SSD | 10Mbps Pure CN2 | $59/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=175) |
| 韩国 KR2-E5 | 双路 E5-2630L / 32G / 480G SSD | 标准 | $79/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=176) |
| 韩国 KR4-E3 | 4C8T / 32G | 30Mbps 含 CN2 | $138/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=178) |
| 圣何塞多 IP | E5-2690v2 或 2697v2 / 2T SSD | 5+4×61 可用 IP / China Optimized | $410/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=131) |
| 日本多 IP | E5-2630L / 16G / 1T HDD | 5+4×61 可用 IP / 10Mbps 不限 | $220/月 | [ 下单](https://dedione.com/aff.php?aff=786&pid=80) |

## 原生 IP 到底能解锁什么，哪些解锁不了

洛杉矶方向的三份测评结论基本一致。用 CN 直连线路特价机测的那份，多个数据库判为美国原生 IP，TikTok、ChatGPT、Netflix、Disney+、Reddit 可开，Claude、Gemini、Steam Currency 也能用。国际线路那台被所有脚本判为美国原生 IP、IDC 机房、低风险，流媒体测试基本全绿，本地联通带宽看 YouTube 4K 有 10 万+ 的速度。

也有解不开的。CN2GIA 那台 4核4G 机型的详细解锁报告里，正面结果和反面结果同时存在：

- TikTok、Disney+、Netflix、ChatGPT 均为原生解锁，区域 US；
- Amazon Prime Video、Hulu、HBO Max、Peacock、Paramount+、Tubi、Sling TV 等都是 Yes；
- **YouTube Premium 显示 No（Region: CN）**，Google Gemini 显示 No，Spotify 注册显示 No，Instagram Licensed Audio 显示 Failed；
- ESPN+、Fubo TV 也是 No。

同一台机器的两张检测报告里，第二张的 YouTube Premium 又变成了 Yes，说明这类结果本身有波动。想靠一台 VPS 解决所有平台的账号环境问题，预期要放低一点。

堪萨斯这边多一条 IPv6 的信息：IPv4 是原生美国，TikTok、ChatGPT、Claude、Gemini、Disney+、Netflix、Reddit 都能开；IPv6 同样是原生美国，但 **TikTok 在 IPv6 下不支持或不稳定**，ChatGPT、Disney+、Netflix 正常。主力跑 TikTok 相关业务，就用 IPv4，别指望 v6。

早期还有测评写过洛杉矶直连系列"不支持 IPv6，仅 1 个 IPv4"，现在的产品页普遍标 `1 IPv4 + 2 IPv6`。两个说法差了一年，以产品页为准，买之前在你选中的那一档确认一遍。

选好线路再谈价格更省事，下面这个入口可以直接看到当前还开着的套餐。

👉 [对比 DediOne 洛杉矶各线路套餐的当前价格](https://dedione.com/aff.php?aff=786)

## 洛杉矶四条线路怎么选

四条线用的是同一个原生 IP 池，差别在回程。三条有实测数据，一条只有官网描述。

**Global 国际线路。** 实测国内平均延迟 176ms，下载能跑到 800M 左右、上传 240M 左右。电信去程直连洛杉矶、回程直连；联通去程走 AS4837 到洛杉矶，回程也直连；移动去程走 CMI 直连，**回程大部分节点绕欧洲 Arelion 回来**，延迟明显偏高。同一份测评的说法是，电信延迟低到比不少优化线路还好，联通带宽看 4K 很流畅，移动就比较难受。

**CN 直连线路。** 另一份测评的样本平均延迟 188ms，三网去程各自直连洛杉矶，回程各自直连回国。有一个细节值得记一下：当时联通广州方向的回程经 GTT 绕到了德国法兰克福再回国。测评作者判断可能是联通侧临时问题，但说明这条线并不是任何时点、任何方向都稳定直连。

**CN2GIA。** 路由数据最干净的一份：上海电信去程第 3 跳就进 218.30.48.33（AS4134 洛杉矶），第 4 跳进 59.43 骨干，到上海落地 130ms 上下；北京电信经 GTT 到 202.97 再落地，153ms 左右；深圳电信走 59.43 广州落地，163ms 左右。另一份只有摘要的测评给出的多节点平均是 164ms，电信双程 CN2。

**CMIN2+CUII。** 官网写明移动走 CMIN2、联通走 CUII/AS9929，属于典型的三网分开优化思路。没有找到这条线的完整路由实测，只有官网描述和价格，判断依据比前三条弱。

按本地宽带给结论：

- **电信**：预算够就 CN2GIA 年付 $59 起，双程 CN2 是这份资料里最确定的一条；预算紧就 Global，电信往返直连，延迟表现不比优化线差多少。
- **联通**：CMIN2+CUII 年付 $29.99 起，或 CN 线的 AS4837；Global 联通去程 AS4837、回程直连，也能用，但要知道广州方向出现过绕德国的情况。
- **移动**：优先 CMIN2，不要选 Global。国际线路移动回程绕欧洲这一条，是这几份测评里最明确的一个问题。
- **只做外贸站、面向欧美用户、自己也主要看美区内容**：Global 最便宜那一档就够，线路差异你感知不到。

## 性能：别指望跑分

把几份测评的硬数据摆在一起，差异比价格差异还大。

| 测试对象 | 磁盘 4K 表现 | UnixBench | 国内平均延迟 |
| --- | --- | --- | --- |
| 洛杉矶 CN 直连特价机 | 读写约 26MB/s，IOPS 约 6.6K，I/O 148MB/s | 688 | 188ms |
| 洛杉矶国际线路高配测试机 | 硬盘平均读写 600MB/s | 未给出 | 176ms |
| 堪萨斯样本机 | 读写约 226MB/s，IOPS 约 56.6K | 单核 681 / 双核 1310 | 215ms |
| 洛杉矶 CN2（另一份摘要） | 读写约 254MB/s，IOPS 约 63.7K | 单核 896 / 四核 2728 | 164ms |

能读出来的结论有三条：

1. **堪萨斯的磁盘明显好过洛杉矶 CN 直连。** 前者 4K 读写 226MB/s、IOPS 5.6 万，后者只有 26MB/s、6.6K，差了将近一个数量级。要跑数据库或频繁读写小文件，堪萨斯更合适。
2. **CPU 全线偏弱。** 两个不同机房、不同线路的样本，UnixBench 单核落在 681 和 688，几乎一样。CN2GIA 那份摘要数据好一些（单核 896），但那是 4核4G 的高配档，且只有摘要，参考价值有限。
3. **Geekbench 在洛杉矶 CN 直连那台上弱到跑不出数据。** 这不是评测者的问题，是那档机器的真实水平。

建站的角度还有一条实测：装宝塔面板加默认 LNMP 环境，占了 675M 内存和 4.6GB 硬盘。1G 内存的档位装完只剩三百来兆，跑个静态站勉强，WordPress 加插件就会紧张，建议直接上 2G。

## 真实成本与几个容易踩的坑

**年付和月付的差价很大。** Global 入门款月付 $3.99，一年是 $47.88；Special 专区同等配置的年付档 $12.99，折到每月约 $1.08。差价近四倍。代价是年付特价档经常缺货，而且配置和月付档不完全对应。

**同价 $12.99/年，有两套完全不同的配置。** `20250927-KC-Special-12.99` 是 20G NVMe 加 2TB 月流量，`20260616-KC.VPS.CN.1C1G30G-Special-12.99` 是 30G NVMe 加 100Mbps 不限流量，套餐 ID 不同，线路也不同（后者标了 China Direct Optimized）。别看到 $12.99 就以为是同一个东西，点进去看配置。

**退款政策有三个版本。** 官网首页写 `30-Day Money-Back Guarantee`，KVM 产品页写 `12 Hours Money Back Guarantee`，第三方目录写 24 小时（硅谷 VPS 12 小时）。服务条款里还有一句更硬的：款项到账后不退款，除非服务未被完整提供。这几处互相矛盾，**下单前请在结账页把当次条款读一遍**，别按首页那行字做预期。

**库存随时会变。** KC-KVM-512MB 和整组 KC-HDD 在整理时就提示缺货。奔着 $2/月 那台去的，先确认有货再规划。

**IPv6 看套餐。** 现在多数产品页写 `1 IPv4 + 2 IPv6`，但旧测评里有"不支持 IPv6"的记录，个别档位（比如 KC-HDD 系列）只写 1 个 IPv4。

## 常见问题

**能装 Windows 吗？**
可以。后台重装系统时除常见 Linux 发行版外，可选 Windows Server 2012 到 2025。KVM 虚拟化，装 Windows 建议至少 2G 内存。

**支付方式有哪些？**
支付宝、银联、PayPal、USDT、比特币都支持，不需要实名，也不需要备案。

**1G 内存够建站吗？**
宝塔加 LNMP 实测占 675M 内存、4.6GB 硬盘。1G 档能起来，但余量很小，正经做站选 2G 或以上。

**移动宽带有能用的档位吗？**
有，选 CMIN2+CUII 那条线。Global 国际线路的移动回程绕欧洲，延迟会明显变差。

**原生 IP 会一直是原生吗？**
IP 属性由 IP 段决定，机房 IP 的属性不会因为用久了变化。但各平台的风控名单会变，今天的解锁结果不代表三个月后还成立。

## 下单前的两件事

按场景给结论：

- 电信用户，主要用途是访问美区服务和 AI 工具，愿意年付，**CN2GIA 1核1G $59/年**是这份资料里路由最确定的选择；
- 联通用户，**CMIN2+CUII 1核1G $29.99/年**，或者预算再低一点选 CN 线；
- 移动用户，只考虑 CMIN2，别碰 Global；
- 主要跑外贸站、面向欧美客户，**Global 2核1G $3.99/月**先跑一个月，觉得合适再转年付；
- 需要大硬盘存东西，看堪萨斯 HDD 系列，磁盘性能也是几个机房里最好的；
- 要跑编译、跑高并发、跑重负载业务，这台机器不合适，直接看独服。

下单前确认两件事：一是结账页显示的退款条款，二是你点进去的那一档属于哪条线路分类（Global、CN、CMIN2+CUII、CN2GIA 是四个不同入口，选错了价格和路由都不一样）。

👉 [从 DediOne 官网核对当前套餐与价格后下单](https://dedione.com/aff.php?aff=786)
