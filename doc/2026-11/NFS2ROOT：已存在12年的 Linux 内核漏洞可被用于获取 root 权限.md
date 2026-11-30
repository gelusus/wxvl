#  NFS2ROOT：已存在12年的 Linux 内核漏洞可被用于获取 root 权限  
Sergiu Gatlan
                    Sergiu Gatlan  代码卫士   2026-11-30 09:41  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/Az5ZsrEic9ot90z9etZLlU7OTaPOdibteeibJMMmbwc29aJlDOmUicibIRoLdcuEQjtHQ2qjVtZBt0M5eVbYoQzlHiaw/640?wx_fmt=gif "")  
    
聚焦源代码安全，网罗国内外最新资讯！  
  
编译：代码卫士  
  
**Linux****内核网络文件系统****(NFS)****服务器中存在一个已有****12****年之久的严重漏洞（****CVE-2026-99362****），可允许远程攻击者获取****root****权限。**  
  
该漏洞由法国国家信息系统安全局  
 (ANSSI)   
的杰雷米  
·  
让发现（他于  
8  
月提交了修复方案），网络安全公司  
OpenSec  
将其命名为  
NFS2ROOT  
并于  
9  
月下旬向  
NFSD  
维护者分享了完整的远程  
root  
利用程序和补丁。该漏洞自  
Linux  
内核  
3.16  
版本（  
2014  
年  
3  
月发布）起就已存在，源于  
Linux NFS  
服务器  
 (nfsd)   
中的堆缓冲区溢出弱点。  
  
NFS2ROOT  
影响运行低于  
6.12.117  
、  
6.18.61  
、  
7.3.2  
或  
7.4-rc1  
版本  
Linux  
内核的系统，前提是  
nfsd  
（  
v4.1  
或  
4.2  
）已加载并运行，且  
TCP  
端口  
2049  
可通过互联网访问。  
  
成功利用该漏洞可使无权限的远程威胁行动者通过无需用户交互的低复杂度攻击，破坏内核内存并获取对暴露在线的易受攻击  
Linux  
服务器的  
root  
访问权限。  
  
在  
NFS2ROOT  
攻击中，威胁行动者可通过发送恶意构造的请求来利用该漏洞，这些请求会导致  
NFS  
服务器将数据写入超出已分配内存缓冲区的位置，从而读取内核内存、绕过  
KASLR  
（用于保护内核内存地址），并在已释放的内存区域放置一个可执行命令的回调。当攻击者关闭  
NFS  
连接时，内核会以  
root  
权限执行嵌入的命令，从而使攻击者获得对未修复  
Linux  
服务器的  
root  
控制权。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/t5z0xV2OYfWRicHEeo7kbcFyw9EOQ6pCD70ibP5dGplu64uejodrdgF2lgQnjBM8jpqA1ERGDFp1BDja9sbwTx1Fgic50ElQtV1nT8smM5EspQ/640?wx_fmt=gif&from=appmsg "")  
  
**应对措施**  
  
  
![](https://mmbiz.qpic.cn/mmbiz_gif/t5z0xV2OYfVkic1MSrccC5DsmoJiaDLVrM6VhE9oClOVV5ic88hMUNlyOnZe6jDZ9eu5SzI175WicHyicI8MJo6OKAx3hTZyPUMpVvUSXVhVR14M/640?wx_fmt=gif&from=appmsg "")  
  
  
  
尽管目前没有关于  
CVE-2026-99362  
在野利用的报告，但安全团队应立即应用  
Linux  
发行版供应商提供的最新内核安全更新，以阻止潜在攻击，然后重启系统以确保已使用修补后的内核。  
  
无法立即应用补丁的用户应将  
TCP  
端口  
2049  
上的  
NFS  
服务器访问限制为受信任的客户端或网络。此外，如果系统不需要  
NFS  
共享，管理员可以在  
/etc/nfs.conf  
中停止并禁用  
nfs-server  
服务。  
  
OpenSec  
表示：  
“  
端口  
2049  
在文件服务器、  
NAS  
设备、构建集群和  
Kubernetes  
存储节点上处于开放状态。自  
2014  
年以来，监听该端口的  
Linux  
内核允许任何能够访问它的人在登录之前写入内核内存。内核加固并不能消除溢出问题。请为每台主机打补丁。  
”  
  
尽管  
NFS2ROOT  
攻击没有网络特征，但据  
OpenSec  
称，安全团队仍可通过检查以下潜在利用尝试迹象进行监控：来自  
nfsd4_check_resp_size  
的内核警告、文件服务器上由内核工作线程生成的  
shell  
、来自单一来源的短  
NFSv4.1  
会话突发，以及带有  
nfsd4_*  
、  
svc_*  
或  
call_usermodehelper*  
帧的内核  
oops  
。  
  
NFS2ROOT  
是自今年年初以来披露并修复的一长串  
Linux  
权限提升安全漏洞中的最新一个，其它提权漏洞还包括  
RefluXFS  
、  
CIFSwitch  
、  
Dirty Frag  
、  
Fragnesia  
、  
PinTheft  
、  
Copy Fail  
、  
Pack2TheRoot  
和  
DirtyDecrypt/DirtyCBC  
。  
  
  
代码卫士试用地址：https://sast.qianxin.com/  
  
开源卫士试用地址：https://oss.qianxin.com/  
  
  
  
  
  
  
  
  
  
**推荐阅读**  
  
[Drupal 修复代码执行等漏洞](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247513049&idx=3&sn=5c004df9e51a9f181aea0162ecd26e1d&scene=21#wechat_redirect)  
  
  
[Drupal 修复第三方库Guzzle 的多个“高危”缺陷](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247512301&idx=1&sn=f13cc63071db6f27fb31c7ef38d91a90&scene=21#wechat_redirect)  
  
  
[CISA：这个思科 RCE 漏洞已遭活跃利用](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527816&idx=2&sn=c384a37aad4ccd136309edfc3da08093&scene=21#wechat_redirect)  
  
  
[Roundcube 预认证 SQL 注入漏洞已遭在野活跃利用](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527239&idx=2&sn=b6f2a267a7c5b273651568136a099a26&scene=21#wechat_redirect)  
  
  
[Citrix 两个 NetScaler RCE 0day 已遭活跃利用](https://mp.weixin.qq.com/s?__biz=MzI2NTg4OTc5Nw==&mid=2247527239&idx=1&sn=3b030d59dfddeecbee84c4bc01d53401&scene=21#wechat_redirect)  
  
  
  
  
  
**原文链接**  
  
https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/  
  
  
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
  
