#  RubyGems 远程代码执行漏洞已在最新提交中修复  
sec随谈
                    sec随谈  sec随谈   2026-11-30 07:42  
  
**摘要**  
  
RubyGems.org 于 2026 年 11 月 26 日修复了一个 CVSS 评分为 9.0 的严重 RubyGems.org 远程代码执行漏洞。任何拥有推送 API 密钥的用户,都可以在所有权检查运行之前触发不安全的 RubyGems YAML 反序列化。虽然托管站点现已安全,但自行托管的团队必须立即更新。  
  
**为什么这很重要**  
  
全球的 Ruby 团队每年从 RubyGems.org 拉取数十亿个代码包(gem)。由于这个漏洞允许任何拥有推送密钥的用户攻击上传工作进程,攻击者无需拥有任何 gem 的所有权。在 Ruby 4.0.9 上,把这个漏洞与正则表达式编译器的内存缺陷结合起来,可以在工作进程中实现远程代码执行。  
  
即使在安全的 Ruby 版本上,恶意的匹配模式也可能使上传主机崩溃或耗尽内存。值得注意的是,Ruby 于 2026 年 11 月 18 日在 Ruby 4.0.10、3.4.13 和 3.3.14 中修复了七个正则表达式和字符串内存漏洞。根据 RubyGems.org GitHub 安全公告,工作人员检查了线上日志,以及 2026 年 10 月 5 日至 11 月 4 日期间推送的 29,100 个 gem。这次审计没有发现发生过真实攻击的直接证据,但由于日志保留时间较短,无法排除更早之前的尝试。同样,目前尚无公开的利用代码,也没有设定 CVE 编号。  
  
**攻击是如何运作的**  
  
**通过被忽略的标签绕过模式检查**  
  
这个 RubyGems.org 远程代码执行漏洞(CWE-502)位于 POST /api/v1/gems  
 的推送检查中。正常情况下,GemValidator::Package  
 会在创建 Ruby 对象之前,依据严格的模式(schema)检查 gemspec 的 YAML 树。然而,GemValidator::NodeInfo::IGNORED_TAGS  
 中列入了 !ruby/regexp  
 标签。  
  
由于检查会忽略该标签,像 summary  
 这样的文本字段会被当作普通文本放行。随后,主机调用 gemspec_ast.to_ruby  
,使 Psych 构建出一个真实的 Regexp  
 对象并编译其中的模式。关键在于,这一步发生在 Pusher  
 检查 gem 所有权之前。因此,任何拥有推送密钥的用户都能触及这个解析器。  
  
**在 Ruby 4.0.9 上触发内存破坏**  
  
在 Ruby 4.0.9 上的本地测试中,工作人员把这条 RubyGems YAML 反序列化路径与一个正则表达式编译器的内存缺陷串联起来。编译精心构造的模式后,会以上传工作进程的身份执行代码。工作人员仅在本地主机上测试了这条攻击链,没有在线上站点上测试。  
  
**受影响的版本**  
- 托管的 RubyGems.org:此前受影响,现已在线上服务中修补。  
  
- 自行托管的 RubyGems.org 注册中心:运行 GHSA-7h7w-m82c-x2xg 修复提交之前的提交的部署。  
  
- CVE 状态:尚未分配 CVE 编号;请通过 GHSA-7h7w-m82c-x2xg 进行跟踪。  
  
**补丁与缓解步骤**  
  
RubyGems.org 上的普通 gem 用户和作者无需采取任何行动。工作人员已经把修复推送到了线上站点。首先,他们把 !ruby/regexp  
 从 IGNORED_TAGS  
 中移除,使恶意标签返回 HTTP 422。其次,他们把原始的 to_ruby  
 调用替换为 safe_to_ruby  
,以阻止 YAML 别名并限制可用的类。  
  
此外,工作人员把 OIDC::AccessPolicy  
 的匹配规则长度上限设为 255 个字符,以防止 CPU 被耗尽。如果你自行托管了 RubyGems.org 的副本,请立即拉取最新的修复提交。同时,请将 Ruby 升级到 4.0.10、3.4.13 或 3.3.14,以封堵这个 RubyGems.org 远程代码执行漏洞。  
  
参考链接：  
  
https://github.com/rubygems/rubygems.org/security/advisories/GHSA-7h7w-m82c-x2xg  
  
