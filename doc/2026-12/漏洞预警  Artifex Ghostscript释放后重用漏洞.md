#  漏洞预警 | Artifex Ghostscript释放后重用漏洞  
浅安
                    浅安  浅安安全   2026-11-30 23:50  
  
**0x00 漏洞编号**  
- # CVE-2026-125396  
  
**0x01 危险等级**  
- 高危  
  
**0x02 漏洞概述**  
  
Ghostscript是由Artifex Software开发的开源解释器，主要用于处理PostScript、PDF、PCL等页面描述语言，广泛应用于打印系统、文档转换、图像处理及预览生成场景。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/NQlfTO30MhxHrib1ChjD8Z6bPHWseC7ibfBWmBU6ggmAPM0g1ALVG9CLuK0YSxwkdeoVtdnHdMZibYriaCzFMGFy4rpkmxUNMzc8ntGiaDE87oq0/640?wx_fmt=png&from=appmsg "")  
  
**0x03 漏洞详情**  
  
**CVE-2026-125396**  
  
**漏洞类型：**  
释放后重用  
  
**影响：**  
执行任意代码  
  
**简述：**  
Artifex Ghostscript存在  
释放后重用  
漏洞，由于其gs_fonts.ps中的.putgstringcopy过程在调用特权操作符.forceput前未对操作数类型进行检查。攻击者可构造恶意PostScript或PDF文档，故意触发类型错误，并通过自定义错误处理程序恢复可用的.forceput引用。随后利用save/restore机制造成释放后使用，获得写任意地址的原语，进而破坏-dSAFER状态并执行任意代码。  
  
**0x04 影响版本**  
- Artifex Ghostscript < 10.08.0  
  
**0x05****POC状态**  
- 已公开  
  
**0x06****修复建议**  
  
**目前官方已发布漏洞修复版本，建议用户升级到安全版本****：**  
  
https://www.ghostscript.com/  
  
  
  
