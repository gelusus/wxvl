#  12 年前的 Linux 内核漏洞允许黑客无需密码接管服务器  
爱拍照的老李
                    爱拍照的老李  爱拍照的老李   2026-11-29 01:00  
  
**导****读**  
  
  
  
Linux 内核的内核 NFS 服务器 nfsd 中存在一个预认证堆溢出漏洞，未被检测到长达 12 年。该漏洞被追踪为 CVE-2026-99362，被称为 NFS2ROOT，CVSS 3.1 评分为 9.8。仅需一个针对 2049 端口的未认证 TCP 连接即可破坏内核内存并导致获取 root shell。  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/PaFY6wibdwyKrpL6u9k855iaGT5gAJkVoluzBSGOZ1wrrGaaF19Z8px0BsDD65Gx0QyOlhRAqLxf1FGj6iahqc1I8bnFbZckzcWZXuz6YqtD0M/640?wx_fmt=jpeg&from=appmsg "")  
  
  
如果你的 Linux 服务器支持 NFS 协议，任何能访问 2049 端口的攻击者都可以完全控制服务器。无需密码、无需账号、无需额外操作。12 年来，仅靠一条 TCP 连接就足以破坏内核内存，而 OpenSec 的 Antara 工具更是将这一漏洞直接转化为了根权限 shell。  
  
  
暴露的主机包括运行 NFSv4.1 或 4.2（默认版本）的文件服务器、网络附属存储设备、构建集群以及 Kubernetes 存储节点。  
  
  
每个 NFSv4.1 会话槽都会缓存其最后一条回复，且客户端会协商缓存大小。客户端可以将 ca_maxresponsesize_cached 设置为最小值，这样每个槽都会收到一个长度为零的 sl_data[] 缓冲区。随后，nfsd4_sequence() 会在接受会话槽序列号之前缩小回复缓冲区的大小。  
  
  
一个带填充的 COMPOUND 标签紧随 SEQUENCE 操作码填充缓冲区，因此编码器会返回而不设置错误状态。服务器将该操作视为成功，并将完整回复复制到空槽中。  
  
  
Linux 系统上 AnyDesk 中类似的堆缓冲区溢出漏洞，也让远程攻击者可通过单个暴露的 TCP 端口获得 root 权限执行代码。上游 KASAN 报告显示存在一次 80 字节的写入操作，其中 61 个字节超出堆对象范围，且这 40 个字节由客户端指定。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/PaFY6wibdwyLEaoRqStPbvnZSbrgMvDn6FAOQ0G2cR2lZwq6HWI5luK99oJiagB7fwBsBHW5WDvbRtTsG8icWa8d1ngk43FLTTsPUvU0CbPy74/640?wx_fmt=png&from=appmsg "")  
  
  
OpenSec 表示，其 Antara 工具发现了该漏洞，并在无需人工干预的情况下构建了完整的攻击链。该内存溢出会破坏相邻槽位的记账数据，随后的重放请求会泄露3.8千字节的内核堆信息，从而暴露内核地址随机化（KASLR）的偏移量。  
  
  
一个伪造的指针触发了一次任意释放操作。攻击者利用NFS客户端名称构建伪造的回调函数，将其填充到已释放的内存中。当攻击者断开连接时，nfsd会调用该回调函数，内核将以root权限运行/bin/sh。  
  
  
这种越界写入在解析器中反复出现，正如通过 WordPress 上传触发代码执行的 libheif 堆缓冲区溢出所展示的那样。  
  
  
该漏洞仍未公开。内存不安全的 C 语言组件已成为自动化研究的热门目标，而HEIF 劫持图像解码器攻击路径则展示了一个堆缺陷如何在多个平台上扩散。  
  
  
受影响的内核及修复方案  
  
  
法国网络安全局（ANSSI）的热雷米·让（Jérémy Jean）独立发现了该漏洞，并于2026年8月17日提交了上游修复程序。OpenSec于9月22日附带可利用的漏洞代码报告了该问题，11月发布了编号为CVE-2026-99362的漏洞公告及相关补丁。  
  
  
固定版本为 Linux 6.12.117、6.18.61、7.3.2 和 7.4-rc1。发行版内核需要应用列出了 CVE 的更新，之后需重启。  
  
  
无法立即打补丁的管理员应将 tcp/2049 限制在存储网络。可通过一条丢弃来自其他源范围流量的 nftables 规则实现这一点。在 /etc/nfs.conf 中禁用 NFSv4.1 和 4.2 也能关闭该路径，但这会同时禁用 pNFS 以及 4.2 版的部分功能。  
  
  
该流量为合法的NFS流量，因此不存在网络特征。防御人员应警惕来自nfsd4_check_resp_size的内核警告、包含nfsd4_*、svc_*或call_usermodehelper*框架的系统崩溃、由内核工作进程生成的shell，以及单一来源发出的大量短NFSv4.1会话。内核加固无法消除该溢出问题，因此所有NFS服务器主机都需要安装打了补丁的内核。  
  
  
漏洞详情：  
  
https://opensec.in/blog/nfs2root-cve-2026-99362  
  
  
新闻链接：  
  
https://gbhackers.com/12-year-old-linux-kernel-flaw/  
  
****  
扫码关注  
  
爱拍照的老李  
  
**讲述普通人能听懂的安全故事**  
  
  
