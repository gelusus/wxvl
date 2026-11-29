#  代码审计平台之基于diff的漏洞追踪  
原创 goddemon
                    goddemon  goddemon的小屋   2026-11-29 04:56  
  
把diff模块给落地完成了。  
  
如图  
  
引入了diff 漏洞判定  
  
分为几种类型，文件增量修改， 仓库监控，微服务分布式项目关联解决多组件之间的漏洞问题。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaickq40qnUE0fFXX6FGpYcsr1lnKD5lktPlrgxCGibImViaErENfayiaVVticUJzxdmA8nucibewWbQib504lAsleNnCAg0oleF1T5RXa4/640?wx_fmt=jpeg "")  
  
  
这里以github监控为例:  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaicmXhE2EYcJscB6ib7o8ic2rNXlDgMGQuAHibazCfAcbPwrY15wbdNqVwNBrNQZJLKknoiadI3saGfS8VU4DWkChNDLXH2QO6bWtdog/640?wx_fmt=jpeg "")  
  
  
以geoserver漏洞为例，diff得到漏洞攻击链以及修复方案：  
  
但其实在diff的过程中发现其实官网还修了很多其他漏洞，一堆越权问题，默认密码问题等等，做的修复还是蛮多的。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaicmJBLbAQibOTyBiaIQ9icICDiaUF7fSO36xP4qQd1dGLialaSfSnMBqMgJ1hkafWIj1uB5ib175YvXRtP1qicDX1ibMTQw4Xakvmn09JXI/640?wx_fmt=jpeg "")  
  
这里重点列攻击链:  
  
jdbc反序列化修复：  
  
修复方案 变成了getstring,从根本上限制了jdbc反序列化  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/XhbqU4MQaickvMiahrBibFMOhQ3h7yR8iaYsgEb8nrA6ic4icM8MaeMGShXhiceVoaicCUjv6q2DXxKN5a20DGzUc381eib3TvADGNrPR5IeCoSIgfeg/640?wx_fmt=jpeg "")  
  
  
xxe：  
  
  
修复方案-->解析前注入了 GeoServer 配置的安全 EntityResolver，进而拦截掉了外部实体  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaiclazmk6lauJPX9kZCgLaicfwoI5fRVqLrGtsscX07ch4iczPFHyBCGwL9icbf62na5SpHsvjiaIk2f3t6LhGt3MuKcVJUjvxYhuzm0/640?wx_fmt=jpeg "")  
  
  
remeber me伪造：  
  
  
修复方案 把key变成动态的了  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaicmrO7ut6UjMGicBxBEt166ov5eI6BZicBYojda6Y4qhQQunjQtf92LUqDFf0rsr7VRyq2A77MBricslphY9P5OVqepSz5prNicUYsk/640?wx_fmt=jpeg "")  
  
  
dispatcher 修复：  
  
 必须是有的service  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/XhbqU4MQaicmLMHFsynpc1Gsr5tnS4fic3YfYJicITibX4EtrdDjmKkibaiah6NibAx5j5h9qSkUEr8kovEvHGQCxCFfC2oS3zTnaEYKdtAKZAiaf4o/640?wx_fmt=jpeg "")  
  
  
报错的：泄露绝对路径 配合xxe打 读配置文件  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/XhbqU4MQaiclKZUbMr0FrLxFPEtibAH0FkibbKhdVkyF0OhWg0n84SXczK86T4RlBFCU17ZXwib2aEzIqGVHek7oMsIXUl0WIyvrzR3Q6MZQzy0/640?wx_fmt=jpeg "")  
  
修复方案：  
  
校验了storedQuery_id的长度限制，进而导致异常细节不返回客户端  
  
  
最后:那么如果想让llm直接挖掘到这些漏洞在没有修复之前不给任何提示，让它自动化挖掘到，那么需要如何引入去做呢？  
  
又是否可以形成一种通解，解决其他系统这样的类似漏洞呢？  
  
答案肯定去有的，在sast里面把trick在落地优化下 然后sast提取，做提醒机制，然后结合llm 即可百分百出。  
  
