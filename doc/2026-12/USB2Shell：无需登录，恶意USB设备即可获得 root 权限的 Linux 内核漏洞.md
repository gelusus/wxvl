#  USB2Shell：无需登录，恶意USB设备即可获得 root 权限的 Linux 内核漏洞  
 代码卫士   2026-12-01 09:11  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/Az5ZsrEic9ot90z9etZLlU7OTaPOdibteeibJMMmbwc29aJlDOmUicibIRoLdcuEQjtHQ2qjVtZBt0M5eVbYoQzlHiaw/640?wx_fmt=gif "")  
    
聚焦源代码安全，网罗国内外最新资讯！  
  
编译：代码卫士  
  
**Drivesec****公司的研究人员演示证明，精心构造的****USB****设备可让未打补丁的****Linux****机器在无人登录、未挂载驱动器、无需点击任何内容的情况下，以****root****权限运行攻击者的命令。该漏洞被称为****“USB2Shell”****，位于****Linux****内核中。**  
  
内核会在  
USB  
存储设备插入的瞬间扫描该设备，而这一过程发生在任何人登录之前。该“  
USB2Shell  
”漏洞已于  
9  
月在内核中修复，并于  
10  
月以  
CVE-2026-98232  
的编号公开，因此只有尚未安装更新的机器会受到影响。  
  
研究人员在一台测试机器上运行了该攻击，结果显示攻击并不总是成功，目前也未发现真实世界的攻击。该漏洞位于内核的  
SCSI  
内核中，具体位于一个启用名为  
“  
命令持续时间限制  
”  
的存储功能的函数里。当  
USB  
设备声称自己是一块支持该功能的  
ATA  
磁盘时，内核会把来自设备的信息复制到其栈上的一个小缓冲区中。内核使用设备自身提供的长度值，却没有将这些长度值与缓冲区大小进行核对。  
  
由于这发生在设备连接瞬间运行的自动扫描过程中，锁屏、已注销的会话或禁止挂载未知驱动器的规则都无法阻止它。在上述任何保护措施生效之前，该设备已经在与特权内核代码通信。根据内核公告，一个在长度上撒谎的设备可以读取最多  
64  
字节的内核栈内存，并修改其中  
1  
个字节。  
  
研究人员在测试机器上将这一单字节修改转化为写入内核内存任意位置的能力。他们绕过了  
KASLR  
（该机制随机化内核代码所在位置，使攻击者无法预测），构造了虚假的内核数据结构，并让设备选定的命令在设备被拔出时以  
root  
权限执行。该漏洞引入于  
Linux 6.5  
，从  
6.5  
起的所有版本在应用修复前都受影响。只有具备  
USB  
大容量存储支持（通过  
usb-storage  
或  
uas  
驱动）且有人能够接触到  
USB  
端口的系统才会暴露。  
  
研究人员在文章中描述了使用  
Cynthion  
（一种小型可编程  
USB  
工具）对一台运行内核  
6.12.22  
、开启  
KASLR  
的  
Debian  
机器运行该攻击的过程。目前没有公布成功率。研究人员表示：  
“  
虽然该利用具有概率性，但失败执行不会触发崩溃。  
”  
这意味着失败尝试不会导致机器崩溃，攻击者可以再次尝试。  
  
这些上游版本号并不能直接对应各发行版实际发布的内容，因为发行版会同时向后移植功能与修复。根据  
Debian  
的安全跟踪器，  
Debian  
标准版本  
12  
的内核从未包含有缺陷的代码，而  
Red Hat  
在其编号为  
5.14  
的内核中提供了修复。用户应检查所用发行版，而非依赖上游版本号。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/t5z0xV2OYfV0Ey3PG41XYPMdnjqWIllbZZibpSyibAUkTYIlb6MXmYVy79Ck20poRfqABSTAgewzdKNZx2iaGsjDw1xAAz7ceocibQSpdkh3vLE/640?wx_fmt=gif&from=appmsg "")  
  
**应对措施**  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/t5z0xV2OYfXFK482swf1JFCA7tiar0qXdPLA0C2wPOjWQjDn9IT2mJ7TvVmBQx4hRJPmRsNdE7Y5WWSNKcfJ97MRqGEvHpGV96DQp72WsjgE/640?wx_fmt=gif&from=appmsg "")  
  
  
  
更新到包含修复的内核，或向后移植上游修复提交。如果无法立即更新：在不需要读取  
USB  
存储的机器上阻止  
usb-storage  
和  
uas  
驱动加载。使用  
USB  
允许列表（如  
USBGuard  
）或  
authorized_default=0  
设置，要求设备在内核为其加载驱动前先获得批准。研究人员提供了一个用于检查系统的脚本，但它可能漏掉厂商向后移植的修复方案，因此应将其结果视为提示而非证据。  
  
该漏洞最初是由  
Google  
为  
Linux  
内核构建并交给  
Linux  
基金会的  
AI  
代码审查系统  
Sashiko  
发现的。  
Sashiko  
在内核邮件列表中报告了该漏洞。  
Drivesec  
公司表示也发现了该漏洞，编写了修复方案，并构建了可工作的利用程序，而  
AI  
并未编写该利用程序。  
  
Google  
表示，根据一份项目回顾，  
Sashiko  
今年已在  
528  
个  
Linux  
内核  
CVE  
修复中获得致谢，但该公司同时警告说，现在就对该工具应得多少功劳作出强有力的断言  
“  
还为时过早  
”  
。  
  
在  
Android  
上，研究人员只发现了内存泄漏，而非  
root  
。版本  
6.6  
及更新的手机内核受影响，并会向设备交出部分内核内存，但研究人员检查的构建版本（包括  
Google  
的通用  
Android  
内核和一台三星  
Galaxy A16  
上的内核）使用了一种编译器检查，阻止了修改内存的步骤。  
  
目前尚未发现利用该漏洞的攻击，也未确认任何受害者。截至发稿时，该漏洞尚未被加入  
CISA   
的  
KEV  
目录。物理攻击很难在大量机器上实施，而且修复方案自  
9  
月起就已可用。研究人员指出，实际关注点在于陌生人能够接触到  
USB  
端口的设备：自助服务终端、支付终端、车载信息娱乐单元、电动汽车充电桩和智能家居中枢。这些设备均未被证明遭到入侵。这些例子只是说明开放端口的重要性，并不是受影响产品清单。  
  
  
代码卫士试用地址：https://sast.qianxin.com/  
  
开源卫士试用地址：https://oss.qianxin.com/  
  
  
  
  
  
  
  
  
  
**推荐阅读**  
  
[phpAfterShell：从PHP会话缺陷到代码执行](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527795&idx=1&sn=f49679953c3552007ca6130152a7a334&scene=21#wechat_redirect)  
  
  
[OpenJDK 中严重漏洞Java4Shell可导致 RCE](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527770&idx=1&sn=29c50f47425bfb4309c457280d2f1d84&scene=21#wechat_redirect)  
  
  
[CISA：Linux 严重漏洞已用于 PHP2Shell 攻击活动](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527580&idx=1&sn=86377c86b3c45bfd471679fd7a089ec4&scene=21#wechat_redirect)  
  
  
[CISA：PHP2Shell 漏洞已遭利用](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527536&idx=1&sn=6c207a14ce6a2416be690ad8bcc931a9&scene=21#wechat_redirect)  
  
  
[Node2Shell：Node.js 修复严重的 RCE 漏洞](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527504&idx=2&sn=030c1ac0d75994a886f32e1d67735f9f&scene=21#wechat_redirect)  
  
  
  
  
  
**原文链接**  
  
https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html  
  
  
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
  
