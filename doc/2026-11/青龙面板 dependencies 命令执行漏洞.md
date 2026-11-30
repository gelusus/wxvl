#  青龙面板 dependencies 命令执行漏洞  
Superhero
                    Superhero  Nday Poc   2026-11-30 07:31  
  
![图片](https://mmbiz.qpic.cn/mmbiz_png/Melo944GVOJECe5vg2C5YWgpyo1D5bCkYN4sZibCVo6EFo0N9b7Kib4I4N6j6Y10tynLOdgov9ibUmaNwW5yeoCbQ/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&randomid=8n1b48rw&tp=webp#imgIndex=0 "")  
  
![图片](https://mmbiz.qpic.cn/mmbiz_png/Melo944GVOJECe5vg2C5YWgpyo1D5bCkhic5lbbPcpxTLtLccZ04WhwDotW7g2b3zBgZeS5uvFH4dxf0tj0Rutw/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&randomid=vx7xykg3&tp=webp#imgIndex=1 "")  
  
![图片](https://mmbiz.qpic.cn/mmbiz_png/Melo944GVOJECe5vg2C5YWgpyo1D5bCk524CiapZejYicic1Hf8LPt8qR893A3IP38J3NMmskDZjyqNkShewpibEfA/640?wx_fmt=other&from=appmsg&wxfrom=5&wx_lazy=1&wx_co=1&randomid=x3261qcu&tp=webp#imgIndex=2 "")  
  
内容仅用于学习交流自查使用，由于传播、利用本公众号所提供的  
POC  
信息及  
POC对应脚本  
而造成的任何直接或者间接的后果及损失，均由使用者本人负责，公众号Nday Poc及作者不为此承担任何责任，一旦造成后果请自行承担！  
  
  
**01**  
  
**漏洞概述**  
  
  
青龙面板 dependencies V2.20.1版本存在远程命令执行漏洞，未经身份验证的恶意攻击者可以利用该漏洞远程执行任意命令，获取系统权限。  
**02******  
  
**搜索引擎**  
  
  
fofa:  
```
app="青龙-定时任务管理面板" || icon_hash=="-254502902" || body="cdn.jsdelivr.net/npm/sockjs-client@1/dist/sockjs.min.js" || body="umi.af6461f2.js"
```  
  
![](https://mmbiz.qpic.cn/mmbiz_png/8o9dnzNIF1gvyU1TsgvNGOpbuV7avFSniaUjd6wkOp8ZibNWyCicYhnLKTlzd4dAkXs1UyTR7gib2dgwohxXibxeQkVvCj4M2EDOY5axrYkzt5Iw/640?wx_fmt=png&from=appmsg "")  
  
  
**03******  
  
**漏洞复现**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/8o9dnzNIF1hQGW1uBjWU0AsNQEicv7JQVVCsRrZ762MgqqCkJc4ibOBapL1IichicF1Sa9HFIGe7vibFrB8JAdibfIs16MOfZSl9aibp54ibCN6CJBg/640?wx_fmt=png&from=appmsg "")  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/8o9dnzNIF1hda4cEfdat2605m7uam54wicVmxkGIUt895Rkbq5EPcTFG9wg7qodKTWvZLXEVFWxuBuObjeZOyskkgIdpSkjrmmcGC10HeqjY/640?wx_fmt=png&from=appmsg "")  
  
  
**04**  
  
**自查工具**  
  
  
nuclei  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/8o9dnzNIF1hxGThfnIsGNLbRkmkoTVsX02Xq4JLcicJmWpkqqTttlVUXJwO6FMd2s1ceOEjNRkm2owEEx1lnJOu4UdW8nI1RBxlNBsiah2W7A/640?wx_fmt=png&from=appmsg "")  
  
afrog  
  
![](https://mmbiz.qpic.cn/mmbiz_png/8o9dnzNIF1g9kYQnJ8iaAMIulUhMWSj14uNAeeAWpqbpCPDGJAsFtCicRSHicPvsaZiaElTh6Pibb9gJ2S4fTeBAicNFxEQZ58Sf9r89ia0LRpBTK0/640?wx_fmt=png&from=appmsg "")  
  
  
**05******  
  
**修复建议**  
  
  
1、关闭互联网暴露面或接口设置访问权限  
  
2、升级至安全版本  
  
  
**06******  
  
**内部圈子介绍**  
  
### 【Nday漏洞实战圈】🛠️  
  
专注公开1day/Nday漏洞复现 · 工具链适配支持  
  
✧━━━━━━━━━━━━━━━━✧  
  
🔍 **资源内容**  
  
▫️ 整合全网公开1day/Nday漏洞POC详情  
  
▫️ 适配Afrog/Nuclei检测脚本  
  
▫️ 支持内置与自定义POC目录混合扫描  
  
🔄 **更新计划**  
  
▫️ 每周新增7-10个实用POC（来源公开平台）  
  
▫️ 所有脚本经过基础测试，降低调试成本  
  
🎯 **适用场景**  
  
▫️ 企业漏洞自查 ▫️ 渗透测试 ▫️ 红蓝对抗 ▫️ 安全运维  
  
✧━━━━━━━━━━━━━━━━✧  
  
⚠️ **重要声明**  
  
▫️  
仅限合法授权测试，严禁违规使用  
  
**▫️虚拟资源服务，购买后不接受任何形式退款**  
  
▫️  
付款  
前请评估需求，慎重考虑  
  
![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/8o9dnzNIF1ianRooljWicibXLyYkn7FCkWKiaItUH2kBcjV8H8ovJg1duT4TQMkmAKZsgK4W0G9jSib4OnsIutQ0dicZLTasic3bTzZ8XNUKqBuuok/640?wx_fmt=png&from=appmsg&watermark=1&wxfrom=5&wx_lazy=1&tp=webp#imgIndex=8 "")  
  
  
