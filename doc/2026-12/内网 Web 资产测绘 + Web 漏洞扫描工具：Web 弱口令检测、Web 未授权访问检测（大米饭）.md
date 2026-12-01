#  内网 Web 资产测绘 + Web 漏洞扫描工具：Web 弱口令检测、Web 未授权访问检测（大米饭）  
little-XI-ZHUO
                    little-XI-ZHUO  夜组安全   2026-11-30 23:30  
  
免责声明  
  
由于传播、利用本公众号夜组安全所提供的信息而造成的任何直接或者间接的后果及损失，均由使用者本人负责，公众号夜组安全及作者不为此承担任何责任，一旦造成后果请自行承担！如有侵权烦请告知，我们会立即删除并致歉。谢谢！  
**所有工具安全性自测！！！VX：**  
**NightCTI**  
  
朋友们现在只对常读和星标的公众号才展示大图推送，建议大家把  
**夜组安全**  
“**设为星标**  
”，  
否则可能就看不到了啦！  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/icZ1W9s2Jp2WrOMH4AFgkSfEFMOvvFuVKmDYdQjwJ9ekMm4jiasmWhBicHJngFY1USGOZfd3Xg4k3iamUOT5DcodvA/640?wx_fmt=png&from=appmsg "")  
  
## 工具介绍  
  
内网 Web 资产测绘 + Web 漏洞扫描 / 风险检测工具：Web 弱口令检测、Web 未授权访问检测。  
  
离线运行，图形界面，不依赖 AI。  
  
  
## 它做什么  
  
给一段 IP 或网段，它会：  
1. **扫端口、识别服务、抓网页标题**  
  
1. **Web 弱口令**  
：自动找登录表单并试口令，支持表单登录、HTTP Basic、HTTP Digest（含无 <form>  
 的 JS 登录页）  
  
1. **Web 未授权访问**  
：51 条特征，命中就给证据  
  
1. **表格加一列「风险」**  
，按严重/高危/中危/低危/信息着色，点行看完整证据  
  
1. **一键导出风险 CSV**  
（UTF-8 BOM，Excel 直接打开）  
  
1. **状态栏进度条**  
：百分比、已完成/总数、Web 检测进度、已用时间和预计剩余，完成时机是真实的（扫描和检测全部结束才显示「已完成」）  
  
只做 Web。SSH、数据库、Redis 这类协议层弱口令不碰。  
## 快速开始  
```
1. 装 Java 8（必须是 8，Java 11+ 不带 JavaFX）2. 双击 build.bat（或 python -I tools/build.py）3. 双击 dist\BigRiceScan.bat4. 点「新建扫描」，填网段，点「开始扫描」5. 看「风险」列，点行看证据，点「导出风险」存 CSV
```  
### 建桌面快捷方式  
  
不想每次进 dist  
 目录找 bat，双击一次 dist\create-shortcut.bat  
 就行，会在桌面生成BigRiceScan.lnk  
，图标用的是自带的那张。  
  
快捷方式指向 dist\BigRiceScan.bat  
，图标取自 dist\BigRiceScan.ico  
（也是同一套图标）， 所以桌面图标和窗口标题栏是同一个。  
  
删除快捷方式直接删桌面那个 .lnk  
 就行，不会动程序本体。  
  
界面长这样：  
```
┌─────────────────────────────────────────────────────────────────────────┐│ [logo] 新建扫描 停止 去除空节点 ☑自动去除空节点 ☑Web弱口令 ☑未授权检测 导出风险 │├──────────┬──────────────────────────────────────────┬───────────────────┤│ 树        │ 地址 │ 风险 │ Shiro │ SSL │ 服务器 │ …   │ 运行日志           ││ 主机→端口 │      │      │      │     │       │      │ 详情              │├──────────┴──────────────────────────────────────────┴───────────────────┤│ 已完成（Web 服务 14 个，存在风险的 12 个，共 20 条）                        │└─────────────────────────────────────────────────────────────────────────┘
```  
## 两个关键改进  
### 1. 「完成」是真的  
  
状态栏不扫描完就显示 complete，那时扫描任务还在跑，结果要等好几秒才陆续进表格。  
  
现在只有**扫描任务和 Web 检测全部结束**  
才显示完成：  
```
scanning...  →  (扫描中… 剩余 N)  →  (Web 检测中… 剩余 N)  →  收尾中…             →  已完成（Web 服务 14 个，存在风险的 12 个，共 20 条）
```  
  
已经显示完成后又来了新结果，会自动撤回重来。  
### 2. Web 风险检测  
  
**弱口令**  
（工具栏「Web弱口令」）  
  
<table><thead><tr><th style="color: rgb(66, 75, 93);font-size: 13px;line-height: 1.5em;letter-spacing: 0em;text-align: left;font-weight: bold;background: none left top / auto no-repeat scroll padding-box border-box rgb(240, 240, 240);height: auto;border-style: solid;border-width: 1px;border-color: rgba(204, 204, 204, 0.4);border-radius: 0px;padding: 5px 10px;min-width: 85px;"><section><span leaf="">方式</span></section></th><th style="color: rgb(66, 75, 93);font-size: 13px;line-height: 1.5em;letter-spacing: 0em;text-align: left;font-weight: bold;background: none left top / auto no-repeat scroll padding-box border-box rgb(240, 240, 240);height: auto;border-style: solid;border-width: 1px;border-color: rgba(204, 204, 204, 0.4);border-radius: 0px;padding: 5px 10px;min-width: 85px;"><section><span leaf="">做法</span></section></th></tr></thead><tbody><tr style="color: rgb(66, 75, 93);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">表单登录</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">首页 + 47 个常见登录路径找带密码框的表单；无 </span><code><span leaf="">&lt;form&gt;</span></code><span leaf=""> 的 JS 登录页会构造虚拟表单提交；带验证码的只标记不爆破</span></section></td></tr><tr style="color: rgb(66, 75, 93);background-attachment: scroll;background-clip: border-box;background-color: rgb(248, 248, 248);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">HTTP Basic</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">根路径及 </span><code><span leaf="">/manager/html</span></code><code><span leaf="">/admin</span></code><code><span leaf="">/druid/index.html</span></code><code><span leaf="">/api/overview</span></code><code><span leaf="">/console</span></code><code><span leaf="">/solr/</span></code><code><span leaf="">/nacos/</span></code><span leaf=""> 返回 401 时试对应默认口令</span></section></td></tr><tr style="color: rgb(66, 75, 93);background-attachment: scroll;background-clip: border-box;background-color: rgb(255, 255, 255);background-image: none;background-origin: padding-box;background-position-x: left;background-position-y: top;background-repeat: no-repeat;background-size: auto;width: auto;height: auto;"><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">HTTP Digest</span></section></td><td style="padding-top: 5px;padding-right: 10px;padding-bottom: 5px;padding-left: 10px;min-width: 85px;border-top-style: solid;border-bottom-style: solid;border-left-style: solid;border-right-style: solid;border-top-width: 1px;border-bottom-width: 1px;border-left-width: 1px;border-right-width: 1px;border-top-color: rgba(204, 204, 204, 0.4);border-bottom-color: rgba(204, 204, 204, 0.4);border-left-color: rgba(204, 204, 204, 0.4);border-right-color: rgba(204, 204, 204, 0.4);border-top-left-radius: 0px;border-top-right-radius: 0px;border-bottom-right-radius: 0px;border-bottom-left-radius: 0px;"><section><span leaf="">同上（摄像头、部分网络设备用这种）</span></section></td></tr></tbody></table>  
  
产品专属默认口令优先：Nacos、WebLogic、Jenkins、Druid、XXL-JOB、Zabbix、Grafana、Harbor、GitLab、 Nexus、phpMyAdmin、Kibana、Solr、若依、致远、泛微、用友、金蝶、通达、Tomcat、ActiveMQ、 海康/大华、打印机、网络设备。  
  
通用字典默认只试 8 组，判成功靠和「随机账号」基线对比，出现锁定提示立即停手。  
  
**未授权访问**  
（工具栏「未授权检测」）  
  
Spring Actuator（env/heapdump/mappings/beans/jolokia/gateway）、Jolokia、Swagger/Knife4j、Druid、 Nacos、Jenkins、Tomcat Manager、JBoss、ActiveMQ、H2 控制台、Docker API、Kubelet、K8s API/Secrets、 Consul、etcd、Harbor、Hadoop Yarn/HDFS、Flink、Spark、Elasticsearch、Solr、RabbitMQ、Grafana、Kibana、.git.svnWEB-INF/web.xml.env  
、phpinfo、pprof、metrics、Web 目录下的备份文件、目录浏览。  
  
命中必须同时满足「返回 200 + 响应里有关键字」，避免把单页应用的兜底首页误报。  
## 调字典  
  
jar 同目录放 BigRiceScan-dict.txt  
（见 dist\BigRiceScan-dict.example.txt  
）：  
```
# 每行 用户名:口令，会替换内置的 8 组通用口令max=20admin:Company@2024test:Test@123
```  
  
max=N  
 是通用字典最多试几组（默认 8）。产品专属默认口令不受这个额度限制。  
  
改完重启生效。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/WibL3bOeESMKBv2yZRTQomPQx8mzViaficbicx4ztoiczYrn1h3QpiaXicxTyA9vicqaiaAmsUpgXiaA0NIQVKFYwSph5FicHHZM61sZSkAZt0Yvyic8AG8/640?wx_fmt=png&from=appmsg "")  
  
  
## 工具获取  
  
  
  
点击关注下方名片  
进入公众号  
  
回复关键字【  
261201  
】获取  
下载链接  
  
  
## 往期精彩  
  
  
往期推荐  
  
[Minihunt — 微信小程序 AI 自动化渗透测试平台](https://mp.weixin.qq.com/s?__biz=Mzk0ODM0NDIxNQ==&mid=2247498140&idx=1&sn=63b9e5194c29092c1048be34e66de18b&scene=21#wechat_redirect)  
  
  
[BugX — 自主代码审查与智能测试智能体](https://mp.weixin.qq.com/s?__biz=Mzk0ODM0NDIxNQ==&mid=2247498124&idx=1&sn=46e3279d47cde7108b8c5cd503cc069f&scene=21#wechat_redirect)  
  
  
[破军 Pojun  |  AI 自主渗透测试平台 · 从一句话目标到可交付漏洞报告](https://mp.weixin.qq.com/s?__biz=Mzk0ODM0NDIxNQ==&mid=2247498109&idx=1&sn=db94b65379dd7ed326326ea66b535a98&scene=21#wechat_redirect)  
  
  
[面向红队和渗透测试人员的 AMSI 绕过技术——反射、内存修补、系统调用、混淆。一套全面的 AMSI（反恶意软件扫描接口）绕过技术](https://mp.weixin.qq.com/s?__biz=Mzk0ODM0NDIxNQ==&mid=2247498108&idx=1&sn=857843d18a91a44d8be664ae601a162b&scene=21#wechat_redirect)  
  
  
[ARTEX-IOT：固件解包 · 二进制逆向· PoC 生成与复现（可自主录屏）· 组件级漏洞挖掘与覆盖度追踪。自动化IOT漏洞挖掘](https://mp.weixin.qq.com/s?__biz=Mzk0ODM0NDIxNQ==&mid=2247498107&idx=1&sn=1f4be306cdce2e3c3a3bde567494c1cf&scene=21#wechat_redirect)  
  
  
![](https://mmbiz.qpic.cn/mmbiz_png/OAmMqjhMehrtxRQaYnbrvafmXHe0AwWLr2mdZxcg9wia7gVTfBbpfT6kR2xkjzsZ6bTTu5YCbytuoshPcddfsNg/640?wx_fmt=other&wxfrom=5&wx_lazy=1&wx_co=1&random=0.8399406679299557&tp=webp "")  
  
