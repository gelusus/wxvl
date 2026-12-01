#  一张软链接，搬空你的相册：iOS mediaanalysisd 竞态漏洞  
原创 Red Hunter
                    Red Hunter  黑白之道   2026-12-01 00:57  
  
![](https://mmbiz.qpic.cn/mmbiz_png/nGzNudUIJ6NSEIUdMveBbQRb431bd9fv8uGfcBDQpicVasoJZnW9IiadtZOyZ3nEq7E3nP4BrFV1HasDTriajSxJjdvvvXDOUcwaSazlaaR0eE/640?from=appmsg "")  
> **导语**  
：iPhone 上任何一个上架 App Store 的应用，不弹权限窗，就能把你整个相册连同隐藏和最近删除的照片打包带走。漏洞编号 CVE-2026-113915，出在 mediaanalysisd 里一个只查路径、不查文件的竞态窗口。  
  
## 守门人自己把门打开了  
  
iOS 的照片隐私模型本来很硬：隐藏和最近删除相册要 Face ID 解锁，应用碰照片必须弹权限框。负责给照片打标签、做场景识别的守护进程 mediaanalysisd，是这条链上的关键一环。它住在 /System/Library/PrivateFrameworks/MediaAnalysis.framework/mediaanalysisd  
，跑着 VCPMediaAnalysisDaemon  
。  
  
逆向出来能看到，它一共起了九个 XPC 监听器，但从沙箱里能连上的只有三个：com.apple.mediaanalysisd.analysis  
、com.apple.mediaanalysisd.service.public  
、com.apple.mediaanalysisd.videosession.public  
。  
  
问题出在连接校验。listener:shouldAcceptNewConnection:  
 会比对进来的监听器是不是 _publicServiceListener  
 或 _videoSessionListener  
，是的话直接跳过鉴权；走其他监听器才会去查 com.apple.mediaanalysisd.client  
 这个 entitlement。公开服务不查 entitlement，任何沙箱应用都能连上。  
  
连上之后导出的协议是 VCPMADServicePublicServerProtocol  
，里面有两个方法同时收文件 URL 和沙箱扩展令牌：requestImageProcessing:forAssetURL:withSandboxToken:...  
 和 requestVideoProcessing:assetURL:sandboxToken:...  
。  
## 校验和读取，不在同一个时间点  
  
令牌怎么来的？守护进程在 consumeSandboxExtension:url:  
 里做两步：先用 XPC 连接的审计令牌调 sandbox_check_by_audit_token  
 检查客户端能不能读这个路径，通过后再 sandbox_extension_consume  
 激活扩展。关键在这里：校验绑的是路径字符串，不是文件本身。  
  
![CVE-2026-113915 攻击链](https://mmbiz.qpic.cn/mmbiz_png/nGzNudUIJ6NrrlExOOgzOmdy3MsTGJdDePwaytgySyiaKsH1F5zBCDC0rRZEomZriagnjPtiaP9ZdUgqnCTfjch6XqLO6Fdw7bXnaJazUhcibiaY/640?from=appmsg "CVE-2026-113915 攻击链")  
  
而真正的文件打开发生在后面。守护进程把 URL 存进 asset 的 _url  
，任务塞进调度队列，等调度器哪天轮到它，VCPMADServiceImageProcessingTask run:  
 才逐个跑子任务，VCPMADVIFaceTask  
 调 loadPixelBuffer  
，最后由 VCPImageManager  
 按 self->_url  
 打开文件。沙箱扩展要等处理结束才释放。  
  
校验发生在提交前，读取发生在调度后。中间这一段时间差，就是那个窗口。  
## 一次 rename 就够了  
  
利用方在自己容器里放一张 8×8 的纯绿小图当诱饵，用 sandbox_extension_issue_file  
 申请自己那个诱饵路径的读取令牌，然后发出处理请求。等上几十微秒，用 rename()  
 把一个指向 /private/var/mobile/Media/DCIM/100APPLE/IMG_XXXX.HEIC  
 的软链接原子替换到原路径上。守护进程再去按路径打开时，跟着软链接走进了用户的照片库，它本身带 TCC 权限，处理结果原样回传给应用。  
  
怎么知道成没成？看返回图第一个像素。绿色说明竞态输了，守护进程读到的是诱饵；不是绿色，说明真照片到手。相册里的文件名有规律，IMG_0001  
 到 IMG_9999  
，扩展名试 HEIC、JPG、PNG 三种，组合爆破即可。视频那条链路是同样的问题。  
  
PoC 已开源在 https://github.com/andrd3v/CVE-2026-113915 ，Objective-C 写的，完整逆向分析见 https://ptswarm.com/blog/cve-2026-113915-racing-mediaanalysisd-to-exfiltrate-the-ios-photo-library/ ，Apple 官方安全公告在 https://support.apple.com/en-us/149227 。  
## 评分、修复与处置  
  
Apple 在 2026 年 10 月 26 日分配了 CVE-2026-113915，官方描述是"竞态条件，已通过额外校验修复"，影响面写的是"应用可能访问到敏感用户数据"。NVD 给的 CVSS 3.1 评分是 4.7（AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:N/A:N），本地利用、需要一定复杂度、但泄露的是高敏感度数据。  
  
修复版本覆盖 iOS 26.7.2 与 27.2、iPadOS 26.7.2 与 27.2、macOS Sequoia 15.8.2、macOS Tahoe 26.7.2、macOS Golden Gate 27.2，以及 tvOS 27.2、visionOS 27.2、watchOS 27.2。  
  
报告人名单里有四个名字：Abodi Dawoud、Lupus Nova 的 Rodolphe Brunetti、Positive Technologies 的 Ilya Andr，以及 Zhongquan Li。时间线是 7 月 18 日报给 Apple，9 月份送上了针对当时最新 beta 系统的 PoC，10 月 26 日拿到编号。  
  
处置上没有花招：升到上面的版本。同时把 mediaanalysisd 的异常调用纳入监控，重点看沙箱内应用短时间内批量调用图像处理服务、且路径指向自己容器目录的情况。漏洞本身不是用来越狱的，它只偷照片，但拿到相册往往意味着拿到住址、证件、工作内容和家人。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6N2ibWQIuk2z6DNn5aBLpXPT6bm8QzUvYubqlvhrg1ibJ4MNDia2XXNxw3AD787rXlrKfsRTrbyic0xBunhYib2PcMeQDRhHFNibDlF4/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6P2msic38hzxxI3VnvqjYXZQc2AI7YPYUhiayd0VVibpclZJLV2FU6jjiczB0nqkV2WsIjXmmUqibPegBIgDGgrFh9SlfMaUmdWBqrc/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6Mtib80VOjhruUbxIRQk4ruuYDU1KpVibzKVN3oeESQofGA4rgWCmM9AianbUgaIIHncfPRTo96xxaIhyhXuymcZTjaHIibT2wXGLA/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/nGzNudUIJ6N2nGYm0o3VtGwCAM1NicpGiaMSOmTQOiaZ1OeITAceG0Ts0eibXmWdUNmZibUBvwUkU5baaWlWmaZ7fibicrDNj4TUGuBSZDLlIVQvyU/640?from=appmsg "")  
> 👇 点击**阅读原文**  
，访问我的网站  
  
  
