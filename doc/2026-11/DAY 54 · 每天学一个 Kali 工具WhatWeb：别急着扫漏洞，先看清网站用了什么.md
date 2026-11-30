#  DAY 54 · 每天学一个 Kali 工具WhatWeb：别急着扫漏洞，先看清网站用了什么  
原创 0day收割机
                    0day收割机  0day收割机   2026-11-30 06:15  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/ZrTsB3aQgWAzylECOVFfgiaQ8lzcQuXlL9BsxGJIl9qKaraeNGhHZmo0cf0eFN15ic05vIsibMPZFQ8Eibhc65iaKg15tdmRSY7In8lYkTge3uQQ/640?wx_fmt=gif&from=appmsg "")  
  
DAY 54 · 每天学一个 Kali 工具  
# WhatWeb：别急着扫漏洞，先看清网站用了什么  
  
**一句话认识 WhatWeb：**  
一个**网站技术指纹识别器**  
。它通过 HTTP 响应头、页面正文、URL 和插件规则，识别 CMS、Web 框架、JavaScript 库、服务器、分析组件与嵌入式设备。**它先回答“这是什么”，再由后续工具验证“有没有问题”。**  
Kali 版本 0.6.4 ｜ arch: all ｜ 安装包约 18.76 MB ｜ Ruby 编写 ｜ 分类 Web Vulnerability Scanning  
  
![](https://mmbiz.qpic.cn/mmbiz_jpg/ZrTsB3aQgWC7ea2YeDoGKDPrlFUsrB9dWMQcUqciam2z8ez53JOxrLQChtiafHU8UhSicHs09TfyIW9Gffa0vw11Lec4cPMvm8HBkG3XI6nf10/640?wx_fmt=jpeg "")  
## 写在前面：先识别，再验证  
  
Day53 的 Crunch 解决的是“候选怎么造”，今天的主角则解决另一个更靠前的问题：**目标网站到底跑了什么技术栈？**  
不知道对方是 WordPress、Apache 还是某类设备后台，就直接把所有漏洞检查工具轮一遍，既慢又容易制造大量无效请求。  
  
更合理的顺序是：**发现资产与端口 → 识别技术栈 → 形成漏洞假设 → 用针对性检查验证 → 保存证据。**  
WhatWeb 站在第二步，价值不是“一键证明有洞”，而是让后续工作少做无用功。  
## 一、WhatWeb 是什么  
  
**官方定位：**  
“Next generation web scanner”。Kali 工具页进一步说明，它可以识别 CMS、博客平台、统计/分析组件、JavaScript 库、Web 服务器和嵌入式设备，也能识别版本号、邮箱地址、账号 ID、框架模块、SQL 错误等信息。  
注意：WhatWeb 的核心是**技术识别**  
。识别出某个版本，只代表形成了一条待验证线索，不等于已经确认存在对应 CVE。  
<table><tbody><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">基本语法</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><code style="font-family: Consolas, monospace;font-size: 12px;background: rgb(245, 245, 245);padding: 1px 4px;border-radius: 3px;"><span leaf="">whatweb [options] &lt;URLs&gt;</span></code></td></tr><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">安装</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><code style="font-family: Consolas, monospace;font-size: 12px;background: rgb(245, 245, 245);padding: 1px 4px;border-radius: 3px;"><span leaf="">sudo apt install whatweb</span></code></td></tr><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">目标形式</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">URL、主机名、IP、文件，以及 CIDR 或 </span><code style="font-family: Consolas, monospace;font-size: 12px;background: rgb(245, 245, 245);padding: 1px 4px;border-radius: 3px;"><span leaf="">x.x.x-x</span></code><span leaf=""> 范围</span></section></td></tr><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">主要输出</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">屏幕、Brief、Verbose、XML、JSON、SQL、MongoDB、Elasticsearch 等</span></section></td></tr><tr><td style="padding: 9px 10px;background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">依赖</span></section></td><td style="padding: 9px 10px;"><section><span leaf="">Ruby、ruby-addressable、ruby-ipaddress</span></section></td></tr></tbody></table>  
![](https://mmbiz.qpic.cn/mmbiz_jpg/ZrTsB3aQgWBEEme70Yz7dibMVcAcvib39wGO4vZ8ia1DyibCFW6oicGxmVAjA1iceiacDOOUibMbGTwZR0CxzmHB6rsJhghasxPNA6r6yhwtKXwUwJE/640?wx_fmt=jpeg "")  
## 二、核心原理：把网页特征与插件规则对上  
  
WhatWeb 的工作可以拆成四步：**发起请求 → 收集证据 → 插件匹配 → 汇总指纹。**  
证据主要来自响应头、页面正文、请求 URL；插件则使用文本、正则表达式、MD5、版本模式等方式判断“这个特征像不像某个产品”。  
```
# 官方示例：详细模式 + 攻击等级 3
whatweb -v -a 3 192.168.0.102
```  
  
Kali 官方输出中，目标返回 200 OK  
，标题为 Toolz TestBed  
，摘要识别出 JQuery、HTML5、Apache 2.2.22 与 Ubuntu Linux。下面这段是官方结果的精简排版：  
```
WhatWeb report for http://192.168.0.102
Status    : 200 OK
Title     : Toolz TestBed
IP        : 192.168.0.102
Summary   : JQuery, HTML5, Apache[2.2,2.2.22],
            HTTPServer[Ubuntu Linux]

Detected Plugins:
[ Apache ]      Version: 2.2.22
[ HTML5 ]       HTML version 5, detected by the doctype
[ HTTPServer ]  OS: Ubuntu Linux
                String: Apache/2.2.22 (Ubuntu)
[ JQuery ]      JavaScript library
```  
  
读结果时重点看三层：**Summary**  
 用于快速浏览；**Detected Plugins**  
 看识别依据与版本；**HTTP Headers**  
 用于回看原始证据。官方 README 还特别说明：WordPress 常可通过 <meta name="generator" content="WordPress 2.6.5">  
 识别，但小版本升级可能删掉这个标签，因此“没识别到”不代表“不是 WordPress”。  
## 三、攻击等级：速度、噪声与可靠性怎么选  
  
-a  
 控制请求强度。默认等级 1 每个目标通常只发一次 HTTP 请求并跟随重定向；等级 3 会在已命中基础插件后追加请求；等级 4 会尝试所有插件 URL，噪声明显增大。  
<table><tbody><tr><th style="padding: 9px 10px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">等级</span></section></th><th style="padding: 9px 10px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">行为</span></section></th><th style="padding: 9px 10px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">建议</span></section></th></tr><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">1 · Stealthy</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">单次请求，跟随重定向</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">大范围资产摸底默认使用</span></section></td></tr><tr><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">3 · Aggressive</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">基础命中后追加验证请求</span></section></td><td style="padding: 9px 10px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">小范围授权测试，兼顾细节与请求量</span></section></td></tr><tr><td style="padding: 9px 10px;background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><section><span leaf="">4 · Heavy</span></section></td><td style="padding: 9px 10px;"><section><span leaf="">尝试所有插件 URL</span></section></td><td style="padding: 9px 10px;"><section><span leaf="">仅在明确授权、可承受噪声时使用</span></section></td></tr></tbody></table>  
**容易踩的坑：**  
上游文档列出的是 1、3、4，并注明等级 2 未使用。不要凭感觉写 -a 2  
；需要更隐蔽就用 1，需要更多识别细节就用 3。  
## 四、常用参数速查  
<table><tbody><tr><th style="padding: 9px 8px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">参数</span></section></th><th style="padding: 9px 8px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">作用</span></section></th><th style="padding: 9px 8px;border-bottom: 2px solid rgb(5, 150, 105);background: rgb(209, 250, 229);color: rgb(6, 95, 70);text-align: left;"><section><span leaf="">使用提示</span></section></th></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-v</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">输出插件详细描述</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">看识别依据时使用</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-a 1/3/4</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">设置攻击等级</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">默认 1，别忽略请求量</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-i FILE</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">从文件读取目标</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">适合批量资产清单</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-p LIST</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">只运行指定插件</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">逗号分隔，可加 + / -</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-l / -I</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">列插件 / 看插件详情</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">先查名字再选择</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">--grep</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">只显示匹配结果</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">支持字符串或正则</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-U / -H</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">改 UA / 加 HTTP 头</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">模拟授权环境中的客户端</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">--url-prefix</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">给目标加协议前缀</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">例如批量补 https://</span></section></td></tr><tr><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">-t / --wait</span></code></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">并发数 / 请求间隔</span></section></td><td style="padding: 8px;border-bottom: 1px solid rgb(229, 231, 235);"><section><span leaf="">生产授权测试优先控速</span></section></td></tr><tr><td style="padding: 8px;background: rgb(236, 253, 245);font-weight: 600;color: rgb(6, 95, 70);"><code style="font-family: Consolas, monospace;font-size: 12px;"><span leaf="">--log-json</span></code></td><td style="padding: 8px;"><section><span leaf="">保存 JSON 结果</span></section></td><td style="padding: 8px;"><section><span leaf="">便于归档、去重和后续分析</span></section></td></tr></tbody></table>## 五、插件生态：WhatWeb 的真正护城河  
  
WhatWeb 的能力很大程度来自插件。插件可以用文本、正则、Google Hacker Database 关键词、MD5 哈希、URL 识别等方式匹配目标。Kali 工具页写“超过 900 个插件”，上游 GitHub README 目前写“超过 1800 个”，页面数字并不一致；实际使用时以本机 whatweb -l  
 列出的插件为准。  
```
# 列出全部插件
whatweb -l

# 搜索 WordPress 相关插件
whatweb --search-plugins wordpress

# 查看插件详细信息
whatweb -I wordpress

# 只运行指定插件
whatweb -p wordpress,apache,jquery -a 3 http://127.0.0.1:8080
```  
  
如果内置插件覆盖不到内部系统，还可以自定义 Ruby 插件。建议先读仓库里的 my-plugins/plugin-tutorial-*.rb  
，从文本匹配、版本提取开始，别一上来就写复杂逻辑。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/ZrTsB3aQgWCPngIicic17Vh37JDf7iagFrL7yJSn0SMYoBB1bibnwMEtlibCbGtlVGCVXEFZwM8yC1MXiaBQeBe94hDLgXODMtnqjNdicicgKYTu20A/640?wx_fmt=jpeg "")  
## 六、实战速查：9 条常用命令  
  
以下目标均使用本机或保留实验域名，仅用于自有、书面授权或隔离实验环境。  
```
# 1) 基本识别：本地实验服务
whatweb http://127.0.0.1:8080

# 2) 查看插件依据，并进行适度追加识别
whatweb -v -a 3 http://127.0.0.1:8080

# 3) 批量读取授权目标，保存 JSON
whatweb -i targets.txt --log-json=whatweb.json

# 4) 给 IP 清单统一补 HTTPS 前缀
whatweb --no-errors --url-prefix https:// 192.168.56.0/24

# 5) 只关注 WordPress、Apache 和 JQuery
whatweb -p wordpress,apache,jquery -a 3 http://lab.example.test

# 6) 自定义 User-Agent
whatweb -U "Mozilla/5.0 (Authorized-Lab)" http://lab.example.test

# 7) 添加授权测试标识头
whatweb -H "X-Lab-Authorized: yes" http://lab.example.test

# 8) 降低并发并增加请求间隔
whatweb -t 5 --wait 1 -i targets.txt

# 9) 同时保留简要结果和详细 JSON
whatweb -i targets.txt --log-brief=brief.txt --log-json-verbose=detail.json
```  
  
**工程建议：**  
批量任务先小样本验证，再逐步扩大范围。把原始 JSON、目标清单、命令参数和执行时间一起归档；后续做漏洞验证时，才能追溯“这个结论是从哪次识别、哪条证据来的”。  
## 七、冷静视角：识别准确，不等于结论准确  
  
WhatWeb 也会误判或漏判。CDN、反向代理、WAF 可能改写服务器头；SPA 的关键内容可能由 JavaScript 动态加载；管理员移除 generator 标签后，版本识别会变难；共享托管环境还可能让多个站点返回相同指纹。因此，拿到结果后至少再做三件事：**交叉验证、回看原始证据、确认版本与构建方式。**  
  
它适合回答“像什么、用了什么、还缺什么信息”，不适合直接回答“一定能打”。真正负责任的工作流，是把 WhatWeb 的识别结果作为**线索**  
，再用针对性检查、人工复核和业务验证收敛成结论。  
  
**合规提醒：**  
WhatWeb 会主动向目标发送 HTTP 请求，即使默认等级很轻，也不等于没有影响。仅限**自有系统、书面授权范围、CTF 或隔离实验环境**  
；遵守约定窗口、速率与范围，不扫描无关第三方，不尝试未授权登录或利用。涉及未授权访问、破坏计算机信息系统等行为，可能触犯《网络安全法》与《刑法》第 285、286 条。  
## 今日小结  
  
**1.**  
 WhatWeb 是技术指纹识别器，不是“自动判定漏洞”的工具。**2.**  
 默认 -a 1  
 最轻，-a 3  
 更细，-a 4  
 噪声最大；等级 2 未使用。**3.**  
 插件是核心，-p  
 可以显著缩小检测范围。**4.**  
 JSON 归档 + 原始证据，比一张“扫完”的截图更有价值。**5.**  
 记住顺序：**先识别技术栈，再做针对性验证。**  
  
如果今天这篇帮到了你，欢迎**点赞、在看、转发**  
给同样在学安全的朋友。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_gif/ZrTsB3aQgWAslpEYQUWPqYlZ6AMicuao8qheKhRTBjcV9T9KOiaNyzRNMiahkibZMQsPF6CKjL7fBzdibGJm47HmXITRybCcaXyI1W94TKI3FVzw/640?wx_fmt=gif&from=appmsg "")  
  
关注我，每天学一个 Kali 工具  
  
从入门到实战，一天一个工具，建立你的 Kali 工具箱  
原理拆解 + 实战速查 + 合规提醒，学得会、用得上、不踩线  
  
**参考来源：**  
· Kali 官方工具页：https://www.kali.org/tools/whatweb/  
· 上游 GitHub：https://github.com/urbanadventurer/WhatWeb  
· 上游 README：https://github.com/urbanadventurer/WhatWeb/blob/master/README.md  
说明：版本、参数与示例以 Kali 页面和上游 README 为依据；GitHub 主仓库当前只有图标资源，没有可直接使用的运行截图，因此本期三张配图为自制示意图。所有实战目标均为授权或实验占位。  
  
  
