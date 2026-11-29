#  Cacti 1.2.31 零日曝光：4 个 HTTP 请求拿下监控服务器，PoC 已公开且无补丁  
原创 Violet Walker
                    Violet Walker  黑白之道   2026-11-29 01:01  
  
![](https://mmbiz.qpic.cn/mmbiz_png/nGzNudUIJ6OXbwSIJkRKzf2GV6YdZgWAoYerfXl54BRMyXK7vzsJmDgJRmBiaFibuajq5trEoaTxMRU1LPaA65DK036wUmUDF38CiatdBktX6c/640?from=appmsg "")  
> **导语**  
：开源网络监控工具 Cacti 被曝零日漏洞，攻击者用 4 个 HTTP 请求就能在监控主机上执行命令。PoC 已公开，补丁还没影儿。  
  
## 一台"看家"服务器被四个请求掀翻  
  
Cacti 是老牌开源网络监控工具，靠 SNMP 轮询路由器、交换机和服务器，再用 RRDtool 画曲线。11 月 26 日，自称"Church of Malware"创始人的研究者 ek0ms savi0r 公开了一份名为 4HTTP2SHELL（也被写作 4HTTP2ROOT）的零日利用链，目标正是最新的 Cacti Core 1.2.31。原话很直白："从全新未认证的 HTTP 会话到命令执行只用了四个请求，没有登录，没有有效 API key，没有钓鱼。"  
  
PoC 仓库已公开在 GitHub，路径是 ekomsSavior/Sad-Girls-0day-Club  
 下的 4http2shell  
 目录，里面有技术说明、演示视频和数据库状态记录。截至发稿，厂商没有发布修复版本，这个漏洞也还没有 CVE 编号，只能靠"4HTTP2SHELL""4HTTP2ROOT"这两个别名指代它。  
  
触发前提有两个：Cacti Core 1.2.31，以及开启了 guest 账号。而 guest 账号自 0.8.7 起默认关闭，真正暴露的是那些几年前为做 NOC 大屏顺手打开、之后就没再管过的实例。  
  
![PoC 公开仓库卡片](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6MickozVOHDlvSmWQKOGpz6BVg0LN8HHqd0cHRrmmRjiaY3qxwSFZL8iaiaMS3dic9H5wr4ymdpLBicWr21ArLs88V4O04mEZxg6uUAU/640?from=appmsg "PoC 公开仓库卡片")  
  
图源：GitHub 仓库页面  
## 四个请求，四层失守  
  
![Cacti 零日攻击链示意图](https://mmbiz.qpic.cn/mmbiz_png/nGzNudUIJ6NA0xZYj6OQQGb1cWnbjD3qkEtFxxImw1oYKkV9udXHwIQSTFZBXPqgasmTic31yXhUsPPhwDicbY9RJatPggiaK0w3NHNx4HSmHA/640?from=appmsg "Cacti 零日攻击链示意图")  
  
配图由华盟网生成并授权使用  
  
第一个请求是 GET auth_profile.php  
，Cacti 会给任何访客发游客会话和 CSRF 令牌，一个凭据都不用送。  
  
第二个请求是 POST auth_profile.php?action=update_data  
，把 preview_graphs_per_page  
 这个"每页显示多少张图"的数字型设置写成一串任意 SQL 字符串。写入本身用的是 prepared statement，存得干干净净；问题是这个值从没被校验是不是整数。  
  
第三个请求是 GET graph_view.php?action=preview  
，页面去读数据库里的默认值，拼进 SQL 的 LIMIT 子句。这里连踩两个坑：请求侧的 FILTER_VALIDATE_INT  
 管不到从库里读出的默认值，PDO 又默认接受多语句执行。于是 LIMIT 后面那条 UPDATE poller_item  
 真被执行了，攻击者把轮询项 arg1  
 改成了自己的命令。  
  
第四个请求是 GET graph_realtime.php?action=init  
，触发实时轮询。轮询器读出 poller_item.arg1  
，不做白名单、不做转义，直接塞进 PHP 的 popen()  
，shell 到手。  
  
研究者把这条链拆成四个失效点：游客能把数字型设置写成任意字符串；库里的默认值绕过请求侧校验；LIMIT 被当字符串拼接且 PDO 允许多语句；轮询器执行库里存着的命令串。  
## 权限高低，取决于部署  
  
演示视频里拿到的 shell 是 root，但那是实验环境里 web 和 poller 都跑在 root 下的结果。真实部署中两者通常是 www-data  
 或 apache  
 这类低权限账号，拿到的也就是同等权限。能不能拿到 shell 不会变，权限高低完全看部署。  
  
![PoC 演示视频抽帧](https://mmbiz.qpic.cn/sz_mmbiz_png/nGzNudUIJ6MtTDDmodCuyzxUsCUm2msdUibRWwj8hTKTJPLV7A9vq9gtOOicxRMt37S7Oibjn5Ul3SfMBPCyDwdwLpqvPelrjy3YYC1IA5R1icE/640?from=appmsg "PoC 演示视频抽帧")  
  
图源：PoC 演示视频  
## 安静，才是这条链最可怕的地方  
  
四个请求全是系统里最正常不过的访问：游客会话、用户资料更新、图表预览、实时图表请求。没有文件上传，URL 里也没有一眼能看出是 shell 的 payload，更没有登录事件。  
  
唯一最吵的痕迹，是 Cacti 日志里一条 "non-numeric value" 的 PHP 警告——请求照样返回 200。多数团队不会为这种警告单独设告警。  
  
真正的价值也不在一条 id  
 命令，而在 Cacti 主机里躺着的东西：各网络设备的 SNMP community string、数据库里的设备登录凭据、include/config.php  
 中的数据库账号、轮询用的 SSH key，以及所有接受监控流量的设备的信任。拿到这台机器的 shell，不必再攻那些设备，直接用 Cacti 已经在用的凭据登录即可。更阴的是，攻击者还能改 poller 表和业务数据把告警按掉——监控自己先被静音了。  
  
watchTowr 提醒，Cacti 常常是企业网络里的信任中枢，一旦拿下，横向范围远超监控服务器本身。  
## 现在该做什么  
  
厂商还没发补丁，所以先做能做的：  
- 关掉 guest 账号。在 Cacti 用户管理里把 Guest User 设为 No User（数据库层面即 settings  
 表 guest_user  
 值为 0），这一步直接拆掉整条链的入口，几乎零成本。  
  
- 把 Cacti 的 web 界面收回内网可信网段，别暴露在公网。  
  
- 查 poller 配置，看 poller_item.arg1  
 里有没有团队自己没加过的命令串；确认 preview_graphs_per_page  
 是否被写成非数字。  
  
- 在日志侧对 "non-numeric value" 警告做告警，并留意 web 根目录下突然出现的新文件——这条链的典型用法就是把标记文件落在 webroot 里再回读。  
  
- 厂商发布修复版本后第一时间升级。  
  
GitHub 上已经冒出多个衍生版的利用仓库（批量、Webshell、反弹 shell 之类），是研究者本人的 PoC 还是第三方改写需自行分辨；本文只做事件与技术分析，不提供利用方式与指引。  
## 紫队视角：被攻破的不是 Web 应用  
  
红队这波操作满分在"安静"和"选目标"上——Cacti 是网络里的监控层，信任所有设备却往往没人审；这条链从借游客身份开始，四个请求全是正常流量，日志里只留一条没人告警的 PHP 警告。  
  
蓝队其实有更省事的解法。根因是"存储层安全、消费层不安全"——写的时候用 prepared statement，读的时候字符串拼 SQL；入口又是一个默认关闭、却被很多人手动打开过的开关。所以第一课不是打补丁（还没得打），而是恢复默认安全状态：关掉 guest，把监控面收回内网。第二课是把"被打之后该看什么"写下来——这台机器一旦异常，SNMP 字符串和设备账号就该视为已泄露。  
  
攻防这事儿吧，得从两边儿看。红队证明了监控层的信任溢价有多贵；蓝队要做的，是别让这份溢价一直挂着。  
  
**版权声明**  
：本文由华盟网原创发布，保留所有权利。配图由华盟网生成并授权使用，部分图源自 GitHub 仓库与演示视频。  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/nGzNudUIJ6MbUd7ibotKUrB6wyfVYgh7eShhTEMk9TF3wKTXzIYgDtEhmZ27RQQKATEX7V0kCtaiaWTTjs0aIzVaKUhyFUIr6LCk2FyYTibbzg/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/nGzNudUIJ6OEz6udwyoPClcvPfBMq3BnpCu5St4T3yHJezy2koZY1hBOneajxV305tDKpWVy6xicCw49NUibBz7E9gUwj9c3ibBicLXeZbYvIcQ/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/nGzNudUIJ6N3icRSoeZjX7agvtl2QSBrrk2s3HRJ3UDlVRCXctFrvTdXP75xyXvXsuIe4ABiaMFiakKTCYicCg1cDdrD2ic785oic3trJ2OwP57lw/640?from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/nGzNudUIJ6OymLtCgltZWpiaFdXDjRtxUmrq8nJczzn8MgtTCeibuqMETG2V6FZgtmkh8ld1X8MwtorMVlaZ0DYygqWBSrXnrroe2ngmOG88U/640?from=appmsg "")  
> 👇 点击**阅读原文**  
，访问我的网站  
  
  
