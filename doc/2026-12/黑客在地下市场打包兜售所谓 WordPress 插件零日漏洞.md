#  黑客在地下市场打包兜售所谓 WordPress 插件零日漏洞  
原创 网络安全9527
                    网络安全9527  安全圈的那点事儿   2026-12-01 06:23  
  
在 2026年1月至10月记录到的零日漏洞广告中，WordPress 占 15%，仅次于 微软的 32%。  
   
这些 WordPress 广告里，几乎所有目标都是第三方插件，只有一则指向核心平台。  
   
卖家按“批量”打包出售：其中一则广告一次性推出 LiteSpeed Cache 插件的 5 个漏洞，另一则列出涉及订阅与认证类插件的 7 个缺陷。  
   
零日广告为何值得关注  
   
与已知漏洞的利用相比，零日被投入真实攻击的频率更低，但更难防御。这类利用上架出售时，漏洞通常既没有补丁，也没有公开描述。  
   
厂商可能根本不知道它的存在。很多情况下，这则广告就是防御方唯一的早期预警——它能告诉你：哪个产品或软件类别受影响、利用需要什么前置条件、去哪里找失陷迹象。  
   
漏洞类型分布  
<table><tbody><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">类型</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">占比</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">远程代码执行（RCE）</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">34%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">本地权限提升（LPE）</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">27%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">信息泄露</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">10%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">认证绕过 / 会话劫持、安全工具绕过、钓鱼</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">各 7%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">SQL 注入类访问、拒绝服务</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">各 3%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">免认证文件上传</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">2%</span></section></td></tr></tbody></table>  
RCE 与 LPE 合计 61%，构成市场主力。典型用法是：RCE 打初始入口，LPE 之后再拿 SYSTEM 或 root 权限。  
   
广告里的“杀伤力”信号  
   
- 34% 的广告声称利用无需认证——只要知道目标地址就能打；  
​  
- 25% 声称利用对当前最新版本依然有效；  
​  
- 部分广告还附赠漏洞扫描器，或现成的受影响站点清单。  
   
这指向针对互联网暴露系统的大规模攻击计划：卖家声称的可攻击设备数量，从几千台到超过一百万台不等。  
   
攻击目标覆盖 Windows 内核及其他组件、Microsoft Office、Outlook、Microsoft Defender，以及 RDP、RD Web 这类远程访问服务。  
   
WordPress 之外的厂商分布  
<table></table><table><caption></caption><colgroup><col/><col/></colgroup><tbody><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">厂商/平台</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">占比</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">Fortinet（FortiClient VPN、FortiGate、FortiManager）</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">7%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">Linux</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">7%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">谷歌服务</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">5%</span></section></td></tr><tr><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">macOS</span></section></td><td style="border:1px solid #d0d0d0;padding:4px;"><section><span leaf="">2%</span></section></td></tr></tbody></table>  
剩下的 37% 是零散提及，包括 Roundcube、MariaDB、myBB、WinRAR、Kerio Connect、TerraMaster NAS、Discord、Ledger 等。  
  
   
  
其中一则 WordPress 广告属于“文件上传”类：插件缺陷可让攻击者无凭据地把文件写进公开目录。  
  
   
  
几个值得注意的条目  
  
   
  
- 一款可绕过杀毒软件的 Microsoft Office 利用；  
  
​  
  
- 一条一键接管 Google 账号的攻击链；  
  
​  
  
- 一个能冻结 Microsoft Defender 更新的工具；  
  
​  
  
- 一个 Roundcube 利用，可伪造发件人并注入窃取凭据的表单；  
  
​  
  
- 一个 MariaDB 数据库漏洞利用，据描述可让低权限账号读取其他数据库用户的表和行。  
  
   
  
披露情况：多数仍未公开  
  
   
  
BI.ZONE 为 70% 的广告找到了可能的公开对应项。其中 77% 截至 2026年11月仍没有公开披露的对应漏洞。  
  
   
  
将近一半广告发布于上半年，意味着已有四个多月过去仍未公开。  
  
   
  
剩下 23% 的情况是：在广告发布后 2 天到 4 个月之间出现了部分匹配的漏洞披露。但由于补丁常常成批发布，研究人员无法确认两者是同一个缺陷。  
  
   
  
⚠️ 漏洞被公开披露，并不等于风险结束：  
  
   
  
- 有一则广告在其补丁发布的同一天上线；  
  
​  
  
- 另一则是在补丁发布约两周后才出售，卖家还声称支持某些厂商受影响版本清单里没有列出的操作系统版本。  
  
   
  
此外，买家还在搜集针对边界 VPN 的利用（包括已知漏洞），因此未打补丁的系统始终处于暴露状态。  
  
   
  
时间窗口极短  
  
   
  
广告下架速度非常快：一则24 小时内关闭，另一笔交易不到 6 小时就完成。  
  
   
  
这意味着防御方需要持续监控，而不是偶尔抽查。即便卖家隐藏了产品名，声明中的软件类别与漏洞类型也足以让团队自查暴露面。  
  
   
  
WordPress 管理员该做什么  
  
   
  
1. 审计已安装插件，删掉不用的；  
  
​  
  
2. 限制上传目录的写入与执行权限；  
  
​  
  
3. 在站点前面部署 Web 应用防火墙（WAF）；  
  
​  
  
4. 监控异常文件与新增管理员账号。  
  
   
  
⚠️ 在补丁到位之前，不依赖更新的缓解措施可能是长达数月的唯一防线。  
  
