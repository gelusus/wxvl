#  暗网兜售One-Click谷歌账号劫持工具，多款Windows 0Day在售  
 FreeBuf   2026-12-01 10:00  
  
![FreeBuf](https://mmbiz.qpic.cn/sz_mmbiz_gif/icBE3OpK1IX36icYPlIuh3fiafcqcw8D6JTPuBstJB0Iib1lia469iaF0I1ia67gNk3bZo8be3BibLr1wicuFv8zjRTaeQgNXeYeZRhkgiaJC6ppTncjI/640?wx_fmt=gif "")  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/icBE3OpK1IX1I388OhufZf58afkkIzPfia2sQDhqicefAVbPxLAD3Ozibl7aicVzapAcXiccsrAo1WAQyIkExT5oCzOiaUF4tEn58ib2MiaGibyEOHcsA/640?wx_fmt=png&from=appmsg "")  
  
  
一名地下卖家声称，用户只需点击托管在谷歌合法域名上的链接，即可劫持对应的谷歌账号。其他卖家则在兜售所谓的Windows 0Day，其中一款工具据称可以在保持微软Defender正常运行的同时，阻断其更新。需要说明的是，这些挂牌信息仅代表卖家的宣传内容，无法证明相关工具真实可用，也不能证实其已被用于实际攻击。  
  
  
2026年1月至10月的监测数据显示，涉及微软产品的广告占所有被统计挂牌信息的32%，占比最高。WordPress相关广告占15%，位列第二；谷歌服务相关广告占5%。这些数据仅统计卖家的广告宣传内容，不代表攻击者实际利用各平台的频率，也不反映受影响的用户规模。  
  
  
BI.ZONE的研究人员发现了这些挂牌信息，注意到有卖家介绍了一款可阻断Defender更新的恶意软件。研究人员在11月27日发布的威胁报告中指出，即便这些广告内容尚未经过验证，也能帮助防御方在厂商发布安全公告或推出修复补丁前，明确需要重点监测的方向。  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/icBE3OpK1IX1p75KALLCwHwkibvknnUU6l1ga3Op2nC6F4noee7M90FafzV6I9oLaSaiajFQgYqmLTfBDIRgicCIAIFKBVJHOkO0WgKf9BeQf5A/640?wx_fmt=png&from=appmsg "")  
  
  
Part  
01  
  
One-Click谷歌账号劫持工具  
  
  
相关谷歌类商品的描述显示，这套利用链可在用户点击链接后，接管账号当前的活跃登录会话。会话机制允许用户无需在每个页面重复输入密码，即可持续保持登录状态。  
  
  
此前已有多篇关于浏览器会话Cookie窃取的报道，解释了已认证会话的攻击价值，但BI.ZONE目前既无法证实这款在售的谷歌工具通过窃取Cookie实现攻击，也无法确认其具体运行原理。  
  
  
另有其他类型的恶意软件无需利用谷歌自身漏洞，即可滥用已登录账号的权限。例如此前披露的隐藏Chrome扩展滥用案例中，Remus Stealer就可以从受害者浏览器内部直接读取Gmail邮件内容。  
  
  
这属于完全不同的攻击场景，不能作为这款One-Click利用工具真实有效的证据。明确这一区别十分关键，因为相似的攻击结果可能对应完全不同的攻击路径，会直接影响后续调查方向。  
  
  
微软相关的挂牌商品覆盖Windows内核、Office、Outlook、Defender以及远程访问服务。其中一名卖家售卖Windows内核本地提权漏洞利用工具，本地提权指攻击者已经在设备上执行代码后，进一步获取更高系统权限的过程。  
  
  
![WordPress插件0Day利用工具包（来源：BI.ZONE）](https://mmbiz.qpic.cn/mmbiz_png/icBE3OpK1IX1ibog9jCzG6p1ymwV7uwyfMh1qx475daUK1BicPUBlOwXfLDxRE119dfKCfDmwAFCofFBNSnzv6zABkv8NV2wus6cDH1fuJUER4/640?wx_fmt=png "")  
  
  
本地提权与远程代码执行不同，后者可以让攻击者直接获得设备的初始访问权限。统计显示，两类漏洞利用工具分别占挂牌总量的27%和34%。  
  
  
在Defender相关的挂牌信息中，卖家声称这款恶意软件可以冻结安全情报更新和组件更新，同时杀毒软件表面上仍保持正常运行状态。  
  
  
此前已有关于微软Defender更新故障的相关报告，这类报告说明，更新失败或扫描异常确实值得排查，但这并不代表系统一定遭到了篡改。  
  
  
BI.ZONE建议，企业不要仅依赖杀毒软件的“已启用”状态判断安全性，应当实际检查终端是否正常接收最新更新。  
  
  
Part  
02  
  
补丁发布前可主动排查  
  
  
防御工作首先要从互联网暴露的服务入手。统计显示，44%的广告中卖家声称攻击目标面向互联网开放，34%的广告声称利用过程无需登录权限。  
  
  
这两个数据为独立统计结果，并不代表有34%的挂牌商品同时满足两个条件。此前披露的Windows远程桌面漏洞已经说明，暴露在公网的远程访问服务值得重点关注。企业应当将相关服务的访问权限限制在受信任网络或VPN范围内，在可行前提下禁用未使用的功能。  
  
  
![FortiVPN（FortiClient VPN）0Day（来源：BI.ZONE）](https://mmbiz.qpic.cn/sz_mmbiz_png/icBE3OpK1IX3h5jUVAuKLEN0PGia2V6biaAGy4R02LPLfSPueme9jNOMoJea00ZQ17iaG9pDXWnePKcFVURO59Zz8dOJZlOKV4jIZYtNfdNbbfM/640?wx_fmt=png "")  
  
  
如果怀疑发生账号劫持事件，要重点排查同一账号会话是否出现在不同设备或IP地址下。针对Windows终端，要排查是否有未知进程意外获取SYSTEM权限，以及终端上的Defender更新是否停滞。  
  
  
针对边界设备，要排查异常出站连接、配置变更以及新建账号情况。这些异常信号只是启动调查的依据，并不代表事件一定与暗网挂牌的攻击工具相关。  
  
  
BI.ZONE同时提醒，不要仅根据产品名称和粗略描述就随意分配漏洞编号。即便某次公开披露的漏洞信息与挂牌描述部分匹配，研究人员也无法证实二者指向同一个漏洞。  
  
  
相关补丁发布后，企业应当及时部署，同时回溯挂牌信息发布之日到补丁安装期间的历史日志，排查是否有此前未被发现的攻击活动。  
  
  
Part  
03  
  
相关失陷指标（IoC）汇总  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/icBE3OpK1IX15IE15LgZu3SJIsofTXQQO3CFsMWypX3ffNl3RKFFOraMM70VOyCnsbSpc7W0V6Caia0887smDxIibeibnAcXHu46few2tKicsHaY/640?wx_fmt=png&from=appmsg "")  
  
  
注意：文中涉及的IP地址和域名均已做无害化处理（例如替换为[.]格式），防止意外解析或触发超链接。请仅在MISP、VirusTotal或内部SIEM等受控威胁情报平台内恢复原始地址进行分析。  
  
  
参考来源：  
  
Hackers Advertise One-Click Google Account Hijacks and Windows Zero-Days on Dark Web  
  
https://cybersecuritynews.com/one-click-google-account/  
  
###   
  
### 推荐阅读  
  
  
[](https://mp.weixin.qq.com/s?__biz=MjM5NjA0NjgyMA==&mid=2651351016&idx=3&sn=d224081e5f21f76580f08cd93c037d34&scene=21#wechat_redirect)  
  
  
###   
  
### 电报讨论  
  
  
[]()  
  
  
###   
  
  
  
