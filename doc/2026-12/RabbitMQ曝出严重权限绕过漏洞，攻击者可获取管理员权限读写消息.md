#  RabbitMQ曝出严重权限绕过漏洞，攻击者可获取管理员权限读写消息  
 FreeBuf   2026-12-01 10:00  
  
![FreeBuf](https://mmbiz.qpic.cn/mmbiz_gif/icBE3OpK1IX0Yiaxx1zeiaBYmLAGBsq5lLA5sbPzibh17PR6d8omIvkrpVMnqByw7Yy1wNLJWVu2we4G6CsVTnDRqeBmMW9fIjUBAp4lUzicjA1Y/640?wx_fmt=gif "")  
  
  
![RabbitMQ权限绕过漏洞](https://mmbiz.qpic.cn/sz_mmbiz_png/icBE3OpK1IX01ibfqEb8slmuFSZcOiaJppI4jbXObCnCaOgYSfLDmYSvEJ7Xfs745uNGYItfPHgeib6uJ69hL3icRtpMXCrr7C8r6DF1R9Mju8BE/640?wx_fmt=png "")  
  
  
RabbitMQ存在一处严重漏洞，攻击者无需登录就可以获取管理员权限，进而读取、伪造或删除受影响Broker上的消息。该漏洞仅影响使用OAuth2为管理界面提供认证的特定部署场景。  
  
  
RabbitMQ项目团队于2026年11月27日发布严重级别的OAuth2安全公告，正式披露该漏洞。公告将漏洞编号定为GHSA-cfvg-5q96-8mhm，CVSS评分为9.1（满分10分）。  
  
  
RabbitMQ是一款开源消息代理，核心功能是将消息暂存在队列中，等待其他应用调取处理。因此该服务一旦失陷，影响范围绝不局限于服务本身。  
  
  
应用可能将攻击者伪造的消息识别为合法指令执行；若消息被攻击者删除，对应业务流程也会因无法触达目标服务而中断。  
  
  
漏洞存在于RabbitMQ管理插件中。在受影响的部署环境下，该插件会直接使用自身存储的凭证，向企业的身份提供商请求令牌，不会先校验请求发起者的身份。  
  
  
攻击者最终获取的权限范围，取决于身份提供商授予RabbitMQ的权限等级。如果授权范围包含管理员权限，攻击者拿到的令牌就会继承对应管理员权限。  
  
  
Part  
01  
  
漏洞利用门槛极低  
  
可跨组件接管全量队列  
  
  
攻击者只要能访问到管理界面就可以发起攻击，无需持有合法账号，也不需要已登录用户的交互配合。测试显示，携带高权限的攻击令牌对管理API和AMQP 0-9-1消息服务均有效。  
  
  
攻击者还可以新建额外的管理员账号，访问Broker内所有虚拟主机（即Broker内部的逻辑隔离区域）的队列。公告仅披露了测试环境下验证的攻击路径，目前尚未收到在野利用的报告。  
  
  
该漏洞与此前可导致节点崩溃的Apache ActiveMQ漏洞、涉及Celery消息代理的Apache Airflow漏洞并无关联。对于同时运行多套消息中间件的团队，这类案例也说明补丁核查需要同时覆盖中间件节点，以及依赖这些节点的上层应用。  
  
  
Part  
02  
  
官方已推送修复补丁  
  
  
本次严重漏洞影响的版本范围包括RabbitMQ 4.4.0、4.3.3至4.3.7、4.2.9至4.2.12。管理员需根据自身使用的版本分支，升级至4.4.1、4.3.8或4.2.13安全版本。  
  
  
如果暂时无法完成补丁升级，团队可以在管理界面外层额外加设一层认证防护，或评估移除已配置的OAuth2客户端密钥是否会干扰正常登录流程，以此阻断攻击路径。  
  
  
Part  
03  
  
建议开展入侵痕迹排查  
  
同步修复同批高危漏洞  
  
  
根据GitHub安全公告的建议，团队需要核查身份提供商日志中是否存在异常令牌发放记录，检查系统中是否有陌生管理员账号，排查队列是否存在来源不明的异常操作。需要注意的是，管理界面暴露在公网并不等同于已经发生入侵。  
  
  
RabbitMQ团队在同一天还发布了另一则高危级别的管理API漏洞公告。与本次OAuth2严重漏洞不同，该漏洞的利用必须借助已登录用户的浏览器交互。  
  
  
该漏洞还影响更早的版本分支，官方已在4.1.18和3.13.22版本中完成修复。即使当前使用的版本不在本次严重漏洞的影响范围内，运行旧版本分支的团队也需要核查第二则公告的内容，及时完成修复。  
  
  
参考来源：  
  
Hackers Could Exploit Critical RabbitMQ Flaw to Gain Admin Access, Then Read or Modify Messages  
  
https://cybersecuritynews.com/hackers-exploit-critical-rabbitmq-flaw/  
  
###   
  
### 推荐阅读  
  
  
[](https://mp.weixin.qq.com/s?__biz=MjM5NjA0NjgyMA==&mid=2651351016&idx=3&sn=d224081e5f21f76580f08cd93c037d34&scene=21#wechat_redirect)  
  
  
###   
  
### 电报讨论  
  
  
[]()  
  
  
###   
  
  
  
