#  WPSplinter：博通路由器曝预认证RCE，无线范围内免密直取root  
原创 Violet Walker
                    Violet Walker  黑白之道   2026-12-01 00:57  
  
![](https://mmbiz.qpic.cn/mmbiz_png/nGzNudUIJ6Ola39jHRkRrE70KkCSiagicWWBfPVVl6bzBjZ3jov4RFfLJ8ubibydSKibLpPNwPKXc0As8ksjFIFLc9ib0a8Sx0ydvCc9uowyVIQo/640?from=appmsg "")  
> **导语**  
：Hexacon 2026 大会上，研究者公开了博通 legacy WPS Monitor 栈的缓冲区溢出：身处 WiFi 覆盖范围，无需密码、PIN 或注册，路由器即以 root 执行攻击者代码。  
  
  
![无线网络中的路由器](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6MnYO3sw5r9jgiaapaEDiaUzpE5Lcyk94HYeeKZwQQUN41XLjHjnZr4mib1Rce0bOJEfocx0wFudibBADlet9gKrShKcrnnC2fa7EQ/640?from=appmsg "无线网络中的路由器")  
## 射频范围内就能开门  
  
先说结论：这回不是"又一个 CVE"，而是研究者在 Hexacon 2026 大会上讲的一个老问题——博通 legacy WPS Monitor 栈在处理 EAP-WSC 分片重组时存在缓冲区溢出。攻击者只要在 WiFi 覆盖范围内，不需要知道网络密码，不需要 WPS PIN，也不需要走完 WPS 注册流程，就能触发这个解析器。  
  
研究者 Quentin Kaiser 的技术文章标题很直白，叫《一个解析器，两个 bug，一大票路由器》。他确认的设备横跨 Actiontec、ARRIS、ASUS、Cisco、D-Link、华为、MitraStar、Netgear、Sagemcom、TP-Link、ZTE、Zyxel 等十余个品牌，牵涉 CenturyLink、AT&T、Comcast、Deutsche Telekom、Movistar 等多家运营商的定制固件。  
  
更要命的是，研究不止拿到了控制权，还展示了受控内存泄露——路由器内存里趴着的会话密钥、配置都能顺手拖走。这两件事凑在一起，意味着这不只是"蹭个网"的零碎风险，而是能顺着家门口一路摸到办公网边缘的系统级问题。  
  
更扎心的是：博通拒绝了分配 CVE，理由是受影响的软件已经过时、不在支持期内。没有补丁编号，也没有厂商公告，修不修得动，全看 OEM 和 ISP 愿不愿意主动推固件。  
## 漏洞到底长什么样  
  
根因在 wps_monitor  
 守护进程里的一个固定 2048 字节缓冲区。代码拷贝 EAP-WSC 分片时，拿来校验边界的不是真实缓冲区长度，而是攻击者可控的 16 位 declared_len  
。把 declared_len  
 写成 0xFFFF  
，边界检查当场被架空；再补一个分片进去，函数指针就被覆盖成 shellcode 的地址，等下一个 EAP 事件到来，代码便以 root 身份跑起来。  
  
整条链路四步：握手、伪造长度、越界覆盖、触发执行。PoC 里甚至写死了 MIPS32 BE 的内存地址——重组缓冲区在 0x00438414，载荷落点在 0x00438422；shellcode 用 fork()  
 让父进程干净退出、子进程去干活，尽量不留异常痕迹。  
  
![WPSplinter 攻击链](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6Pe4DgF3hxz4k012UfSGibYyhPVP5d0BJavNeJRtJnq8DuvnCLrHey36ZR0nkz7JaunMDvYuxs4EatT918AuBHuF6ArIicFZ3OXg/640?from=appmsg "WPSplinter 攻击链")  
  
配图：WPSplinter 攻击链示意（配图由华盟网生成并授权使用）  
## PoC 已开源，怎么用  
  
ricardojoserf 的 WPSplinter 是目前唯一能直接上手的工具，2026 年 11 月 28 日建仓，目前 15 星、2 fork，仓库里只有一个 README 和一个 1365 行的 Python 脚本。它没有 License、没有 Release、也没有 tag，所以"下载"的正确姿势是直接 clone：  
```
git clone https://github.com/ricardojoserf/WPSplintersudo pip install scapy
```  
  
它提供三种模式：analyze  
 在 2.4G 频段 1 到 13 频道之间来回跳，把所有开了 WPS 的 AP 找出来逐个检测；check  
 对单个 AP 做无损检测，发一个 declared_len=0xFFFF  
 的分片，看对方回不回 FRAG_ACK  
，回了就说明边界检查被绕过；rce  
 才真正投送 shellcode——支持绑定 shell（--bindport  
）、反弹 shell（--lhost/--lport  
），不给参数的话会在路由器上写一个 /tmp/wpspwn  
 当落地证明。  
  
![WPSplinter 的 rce 模式输出](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6NkYnPFIJtibK1yeiaa5qJiaC6Qric7L98Q4qaQM6snoTRcM5L1UFQdA6tNQ4EO5icElTMdru7HthSYK67woe4E9f8qhEicFSQ7TRTsU/640?from=appmsg "WPSplinter 的 rce 模式输出")  
  
反弹 shell 模式投送载荷的实际输出（截图图源：ricardojoserf/WPSplinter 仓库）  
  
前提条件也相当硬核：Linux、Python 3、Scapy，再加一块支持监听模式和帧注入的无线网卡。作者在 README 里也提醒得很清楚，这是溢出，跑在不同二进制上可能直接把 wps_monitor  
 打崩，设备得重启。  
  
README 里把验证目标写成 MitraStar GPT-2541GNAC（恢复出厂设置后测），并提醒同一套 wps_monitor  
 二进制的其他路由器可能同样中招——溢出偏移和结构体布局绑在二进制上，跟型号本身无关。  
## 谁在射程之内  
  
设备清单长得吓人，但判断口径不该是型号，而是"还在跑不跑 legacy WPS Monitor"。Kaiser 确认的 SoC 家族包括 BCM3380、BCM3383、BCM33834、BCM3390、BCM63xx、BCM65xx、BCM68xx，覆盖 eCos 与 Linux 两套平台。  
<table><thead><tr><th style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;font-weight: bold;background-color: rgb(255, 249, 249);color: rgb(239, 112, 96);"><section><span leaf="">品牌</span></section></th><th style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;font-weight: bold;background-color: rgb(255, 249, 249);color: rgb(239, 112, 96);"><section><span leaf="">代表型号</span></section></th></tr></thead><tbody><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">华为</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">HG8245D、HG8245H、HG659、B310、B315</span></section></td></tr><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">TP-Link</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">Archer C3150、C5400、VR1600、VR2800、VR900、Deco X20-DSL</span></section></td></tr><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">Netgear</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">D6200、D6300、D6400、D7000、D8500、DGN2200 系列</span></section></td></tr><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">ZTE</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">F680、H168N、ZXHN H268A、ZXHN F660</span></section></td></tr><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">D-Link</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">DSL-2640、DSL-2650、DSL-2730、DSL-2740 全系</span></section></td></tr><tr><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">MitraStar</span></section></td><td style="font-size: 0.75em;padding: 9px 12px;line-height: 22px;border: 1px solid rgb(239, 112, 96);vertical-align: top;"><section><span leaf="">GPT-2541GNAC</span></section></td></tr></tbody></table>  
好消息是 Kaiser 还放出了 YARA 规则和一个空中指纹脚本，可以对固件做静态比对，也能隔着空气识别是不是那套老实现。  
  
![check 模式的检测输出](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6PoqBaFabTZK8CrxYzpynVNxUBULYDMfERtteCy4ZXvoPOHudsqkcMiaGWWqUlOtKkBaRgm3Nj23PyPz5Aia1ibOrgmicwXsibxJQnM/640?from=appmsg "check 模式的检测输出")  
  
check 模式确认边界检查被绕过的输出（截图图源：ricardojoserf/WPSplinter 仓库）  
## 防守方能做什么  
  
第一，别把"关掉 WPS"当修复。官方 FAQ 明确说了，设置里的开关未必能移除或完全禁用这个解析器。第二，真正能根治的是固件升级——博通 2018 年起已改用 hostapd 替换 WPS Monitor，新平台基本免疫，但这批老 eCos 产品往往没有迁移路径，只能等 OEM 和 ISP 主动推，而运营商定制固件的升级节奏又不归你管。  
  
对红队来说，这个洞的战术价值同样直白：它把攻击面从"网络可达"推到"射频可达"，不需要凭证的漏洞意味着没有认证门槛、没有爆破成本，街角一台笔记本就能试。  
  
对紫队来说，最有价值的动作是把"可能受影响"变成"已验证"。一份能落地的检查清单大概是这个顺序：  
- 用官方指纹脚本或 YARA 规则扫一遍全量资产，标出还在跑 legacy WPS Monitor 的设备；  
  
- 拿到厂商对该型号、该固件版本是否受影响的明确答复，别拿"关掉 WPS"当结论；  
  
- 在有书面授权的靶场里跑一遍 check  
 模式，把复现结果连同固件版本一起归档；  
  
- 把结论写进采购清单和运维工单，替换周期与旧设备回收计划一并落纸。  
  
## 结语  
  
这个洞最值得记住的一点是：老代码不会自己退休。博通 2018 年就把 WPS Monitor 换成了 hostapd，可这批设备还趴在墙角，没 CVE 逼着厂商动手的时候，唯一能把风险摁下去的，只有资产清单和固件更新的例行节奏。这也是给采购的一条硬指标：没人维护的老型号，该退场就退场。  
  
**版权声明**  
：本文由华盟网原创发布，保留所有权利。配图由华盟网生成并授权使用，工具截图（图源：ricardojoserf/WPSplinter 仓库）版权归原作者所有。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6O2iaMibNDbpgmfmOPgKKghKaRzCvicURlg3TFSIeGiaDn3dT9mZ0HeVv3RmKFeseyib3W007qP9eztJ6SiagkuWZDhOPXpqubfh36DE/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6MWGz9bvTasUTJLDyQmsPSCaTrEiaIjVWPqSPye5nAMChqIcCjnGNF7nXk6uicv6ca1FR9UBFM6Lv8icBnuGyyFfibdYictGicicKJyD4/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6PWbXUHdZoX7A8snFEoL12zGXJH1AKXwjALibAJuvQGhI8vcv28FN3rXwgwen7mcOn0icEqXutxpHZnDhIbxN946hKxiaicAWuXVX8/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6PkU9aPoYnR7bHB0BoBmOX3JibKCcT7ytePjWxaia8rmoKD2JTpaudl5ic2uMbEoEIyJnpuBrJ7jJePpujLzDzo8nwevoibLoAtHH8/640?from=appmsg "")  
> 👇 点击**阅读原文**  
，访问我的网站  
  
  
