#  Juniper Session Smart Conductor 严重漏洞已遭利用  
Ionut Arghire
                    Ionut Arghire  代码卫士   2026-12-01 09:11  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/Az5ZsrEic9ot90z9etZLlU7OTaPOdibteeibJMMmbwc29aJlDOmUicibIRoLdcuEQjtHQ2qjVtZBt0M5eVbYoQzlHiaw/640?wx_fmt=gif "")  
    
聚焦源代码安全，网罗国内外最新资讯！  
  
编译：代码卫士  
  
**Juniper Networks****（瞻博网络公司）和美国网络安全与基础设施安全局（****CISA****）警告称，威胁行动者一直在利用****Session Smart Conductor****中严重的可远程利用的操作系统命令注入漏洞（****CVE-2026-103406****，****CVSS****评分****9.8****）。**  
  
该漏洞影响  
Session Smart Conductor  
的  
AutomatedProvisioner  
服务，可能导致攻击者通过特殊构造的  
Salt minion ID  
以  
root  
权限执行任意命令。  
Session Smart Conductor  
是一种集中式管理和策略解决方案，用于跨网络编排和管理  
Session Smart Router  
。  
Salt minion ID  
是路由器向  
Salt master  
（  
Session Smart Conductor  
）注册时的唯一  
ID  
。  
  
10  
月  
28  
日，  
Juniper Networks   
修复了该漏洞以及  
Session Smart Router  
和  
Session Smart Conductor  
中的另外  
17  
个漏洞。上周二，该公司更新公告称该漏洞已遭利用。该公司在公告中提到，“  
Juniper SIRT  
已收到至少一例针对  
CVE-2026-103406  
的恶意利用报告。我们鼓励客户尽快升级到修复版本，同时采取措施缓解该漏洞。  
”  
上周三，  
CISA  
将该漏洞添加到其已知被利用漏洞（  
KEV  
）目录中，敦促联邦机构根据  
BOD 26-04  
的要求在三天内完成修复。尽管  
BOD 26-04  
仅适用于联邦文职行政部门机构，但建议所有组织审查  
CISA  
的  
KEV  
列表，并尽快解决相关安全弱点。  
  
Juniper Networks  
公司已在  
Session Smart Router  
和  
Session Smart Conductor  
版本  
7.2.3  
、  
7.1.7  
和  
7.0.5  
中修复该漏洞。  
CISA  
还将五个  
Mitel MiCollab  
漏洞、一个  
Vates Xen Orchestra  
问题以及三个  
Danfoss AK-SM 800A  
系列漏洞添加到  
KEV  
列表中。  
  
  
代码卫士试用地址：https://sast.qianxin.com/  
  
开源卫士试用地址：https://oss.qianxin.com/  
  
  
  
  
  
  
  
  
  
**推荐阅读**  
  
[Juniper Networks PTX严重漏洞可导致路由器遭完全接管](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247525129&idx=2&sn=0315a8afa05e856df83c5d71fc10d9b5&scene=21#wechat_redirect)  
  
  
[Juniper Networks 修复多个严重的 Junos Space 漏洞](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247524163&idx=2&sn=cfef545f117f95276ee5407dd826e0f2&scene=21#wechat_redirect)  
  
  
[Juniper 修复Session Smart 路由器中严重的认证绕过漏洞](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247522278&idx=2&sn=076acb12a1297f5e59b788217253c1ac&scene=21#wechat_redirect)  
  
  
[Juniper 紧急修复严重的认证绕过漏洞](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247519930&idx=1&sn=fb9fb97863d38cac47e2e8c94fdfc267&scene=21#wechat_redirect)  
  
  
  
  
  
**原文链接**  
  
https://www.securityweek.com/critical-juniper-session-smart-conductor-flaw-exploited-in-attacks/  
  
  
题图：Pixa  
b  
ay Licens  
e  
  
  
**本文由奇安信编译，不代表奇安信观点。转载请注明“转自奇安信代码卫士 https://codesafe.qianxin.com”。**  
  
  
  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/oBANLWYScMSf7nNLWrJL6dkJp7RB8Kl4zxU9ibnQjuvo4VoZ5ic9Q91K3WshWzqEybcroVEOQpgYfx1uYgwJhlFQ/640?wx_fmt=jpeg "")  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/oBANLWYScMSN5sfviaCuvYQccJZlrr64sRlvcbdWjDic9mPQ8mBBFDCKP6VibiaNE1kDVuoIOiaIVRoTjSsSftGC8gw/640?wx_fmt=jpeg "")  
  
**奇安信代码卫士 (codesafe)**  
  
国内首个专注于软件开发安全的产品线。  
  
   ![](https://mmbiz.qpic.cn/mmbiz_gif/oBANLWYScMQ5iciaeKS21icDIWSVd0M9zEhicFK0rbCJOrgpc09iaH6nvqvsIdckDfxH2K4tu9CvPJgSf7XhGHJwVyQ/640?wx_fmt=gif "")  
![]( "")  
![]( "")  
  
   
觉得不错，就点个 “  
在看  
” 或 "  
赞  
”   
  
