#  GeoServer存在远程代码执行漏洞预警  
原创 建哥聊安全
                        建哥聊安全  建哥聊安全   2026-11-30 01:57  
  
# 一、漏洞简述  
  
**GeoServer 是一款 Java 开发、开源免费的地理空间数据服务端（GIS 服务器）**  
，属于 OSGeo 项目，遵循 OGC（开放地理空间联盟）标准对外发布地图和空间数据OSGeo。  
  
    本次为5个独立漏洞串联形成的未认证远程代码执行攻击链，CNVD评级高危。默认配置下无需账号、无需用户交互，攻击者通过WFS入口即可完整利用；相关PoC、技术细节已公开，存在在野利用。 成功利用可以GeoServer进程权限执行任意命令，容器默认root部署时可直接获取服务器最高权限，造成空间数据泄露、服务沦陷。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/QJTLZsy5trEQOqzXKSSAO4eggRYvdfCZZ2HfgZjGlAhhcQ0UyxaKYibpLJDHIciaWnUEfdibKEoozN9WaTOxqic4fX2fAdb0D0hsIx74ckrAcZY/640?wx_fmt=png&from=appmsg "")  
  
受影响版本：  
- GeoServer ≤ 2.27.6  
  
- GeoServer 2.28.0～2.28.5  
  
- GeoServer 3.0.0～3.0.1  
  
修复基线版本：3.0.2 / 2.28.6 / 2.27.7 及以上  
  
## 二、漏洞原理（五步攻击链）  
1. **CVE-2026-129244 路径泄露**  
：WFS存储查询超长ID触发异常，回显服务器文件路径，拿到数据目录位置  
  
1. **CVE-2026-129243 访问控制绕过**  
：利用带分隔符的服务名解析差异，匿名绕过安全策略操作存储查询  
  
1. **CVE-2026-120705 文件读取**  
：构造带XInclude的查询，通过file协议读取users.xml，获取账号摘要与签名密钥  
  
1. **CVE-2026-129245 伪造管理员会话**  
：使用默认remember-me密钥离线伪造合法管理员Cookie  
  
1. **CVE-2026-129242 反序列化RCE**  
：管理员权限下注册恶意JDBC用户服务，触发反序列化，执行任意代码  
  
![](https://mmbiz.qpic.cn/mmbiz_png/QJTLZsy5trFNH27wGTf1kJTcMldxrNUC24JicJpbHFRsQ53wIGsjgL2PKWtvISuX9luBK1qkolVd1slhwmjUCicBuwaO0vlZQAMZd7jUJ3wu4/640?wx_fmt=png&from=appmsg "")  
## 三、处置方案（按优先级执行）  
  
✅ P0【首选：升级修复】 立即升级至 3.0.2、2.28.6、2.27.7 或更高版本，整条攻击链才能完整阻断，单补某一环无效。  
  
✅ P1【临时防护，无法立刻升级时】  
1. 网络收敛：WAF/反向代理拦截公网匿名访问 /geoserver/wfs  
、/geoserver/rest  
  
1. 特征拦截：拦截超长storedQuery_id、x/WFS  
 类异常service参数、XInclude、file:// 请求  
  
1. 配置加固：更换remember-me密钥、重置管理员密码；关闭非必要StoredQuery、JDBC用户服务  
  
1. 权限收敛：禁止以root运行GeoServer，收紧数据目录权限  
  
> 提示：临时措施仅抬高攻击门槛，不能替代补丁。  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/QJTLZsy5trE9xAUymCsButC4DZ5z2rtslN8Z6APg8vBTx85TibPo9LB5LKFIbtWbo6KZ0ItfuNQUolEYTicH3Vt7up6zXF6ZbjpFcKlJP1RKM/640?wx_fmt=png&from=appmsg "")  
## 四、自查清单  
  
☑ 核查GeoServer版本是否落在受影响范围  
  
☑ 审计访问日志：是否存在超长storedQuery_id、异常service参数、大量WFS/REST异常访问   
  
☑ 检查wfs/query目录，确认是否存在陌生、新增的存储查询文件   
  
☑ 检查配置：users.xml是否被异常读取、是否存在陌生JDBC安全服务配置   
  
☑ 核查登录记录：是否出现来源异常的remember-me管理员会话  
  
☑ 确认进程运行身份，排查是否为root权限运行  
  
![](https://mmbiz.qpic.cn/mmbiz_png/QJTLZsy5trGic5cricEve5IicBdzqnPFPf5Res4jqw0IGqYSRJOn3RROtkocKjkU5PYxdjXuNg3clGqKqk2WLbCia23qia2xcTZibicu9yqEkSFA0c/640?wx_fmt=png&from=appmsg "")  
  
免责声明：本文仅为安全预警与加固指引，加固前请先在测试环境验证业务可用性；防护策略根据自身业务场景调整。  
   
  
往期推荐：  
  
[紧急预警｜VMware高危漏洞安全预警（CVE‑2026‑123903 CVE‑2026‑123910/CVE‑2026‑123911）](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491743&idx=1&sn=f0799c53c706ea5b9ec9ee455e92138d&scene=21#wechat_redirect)  
  
  
[紧急预警｜PHP php2shell高危漏洞，无需认证可RCE！](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491292&idx=1&sn=ee025241e4aefd2c186abfee07857174&scene=21#wechat_redirect)  
  
  
[2026护网行动红队高危漏洞排查通知｜附自查清单](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491308&idx=1&sn=e3a4cdd6f79c5634ec525deda0759501&scene=21#wechat_redirect)  
  
  
[文件上传&抓包修改后缀名](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491727&idx=1&sn=e0ce79bde7f8ab5cecb698370136a799&scene=21#wechat_redirect)  
  
  
[文件上传&客户端绕过之删除浏览器事件](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491709&idx=1&sn=c55d221a4961235f734a92387078fce0&scene=21#wechat_redirect)  
  
  
[文件包含&上传图片马](https://mp.weixin.qq.com/s?__biz=MzYzOTAwMjY5NQ==&mid=2247491395&idx=1&sn=e848aa7660b6fddc63aa90abb95c6e2b&scene=21#wechat_redirect)  
  
  
