#  XSLT 注入：Java 扩展函数实现远程代码执行  
原创 土拨鼠的安全屋
                    土拨鼠的安全屋  土拨鼠的安全屋   2026-12-01 09:46  
  
12月1日，安全研究员 DarkShadow 公开讨论了一类比较复杂的远程代码执行问题：它通常不是某一个接口直接能打穿，而是把多个看起来很普通的功能串在一起，最终在系统里执行了代码。问题的关键，指向 Java 环境中 XSLT 样式表的扩展函数能力。  
  
很多人只把 XSLT 当成把 XML 转成网页或报表的工具。但在 Java 生态里，部分 XSLT 处理器还支持扩展函数，允许样式表调用运行时能力。一旦系统会处理用户提供、或用户能够影响的样式表，又没有关闭这类扩展，样式表就不再只是转换规则，而可能触及服务器本地的执行能力。  
  
具体利用过程如下：  
```
[1. 探测指纹并换取匿名 Session + XSRF-TOKEN]        ↓[2. 调公开查询接口获取一条合法的记录 UUID]        ↓[3. 携带 Token 未授权上传嵌有 Java 反射链的 .xsl 模板]        ↓[4. 拼接 UUID + 模板名触发渲染，回显执行任意系统命令]
```  
#### 步骤一  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/iacXZPDffOXyaNrltRk054OVdayH5Oe72vN8tcPK9TtljR3Fnhvwp0krEBI5IRWh5naRp5icWzdzdicjdA96cMoAhiatIuTDS0IMibWmJ8mWB8Ok/640?wx_fmt=webp&from=appmsg "")  
#### 步骤二  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/iacXZPDffOXxKcS0QGg8AaEUicoa0mzQNYgpP6tctKM3p1MVOsGlr6PwywDs7xO0hkdRAY79TsHm0aOYO7HZXtgljlBGFqDx3wflJyhXLehSA/640?wx_fmt=webp&from=appmsg "")  
#### 步骤三  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/iacXZPDffOXxX2zvHdHoLlIa1JU0MCDg4ete7Klfg0McuZicFjlTrWIa1897zgiciasctHICAvf2UwAg9rCZwfHa0NwQrsr4u9sXFZcJumFnrhk/640?wx_fmt=webp&from=appmsg "")  
#### 步骤四  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/iacXZPDffOXz0dQ04aynms2MydgOvRAX13D0JalKbVNVvy96NA3KLbDe4uxvMWGISoAW1f12VWxEgSosRhkYBlo5M6Z7ibxLA9tIxKL5azOicA/640?wx_fmt=webp&from=appmsg "")  
  
  
  
