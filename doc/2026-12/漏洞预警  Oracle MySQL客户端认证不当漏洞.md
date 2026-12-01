#  漏洞预警 | Oracle MySQL客户端认证不当漏洞  
浅安
                    浅安  浅安安全   2026-11-30 23:50  
  
**0x00 漏洞编号**  
- # CVE-2026-114952  
  
**0x01 危险等级**  
- 高危  
  
**0x02 漏洞概述**  
  
Oracle MySQL Server与Oracle MySQL Cluster是Oracle公司维护的关系型数据库管理系统与集群解决方案。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/NQlfTO30Mhxq2qZcmtHY34Io0cK9KsthgPNbxibOn3FMqvniblmc9MvjnS7NTtR7tnWmoRZFnP1lTtMAtibqsDnbfjwdVHfmRrKEkBWEgYmSIs/640?wx_fmt=png&from=appmsg "")  
  
**0x03 漏洞详情**  
  
**CVE-2026-114952**  
  
**漏洞类型：**  
认证不当  
  
**影响：**  
获取敏感信息  
  
**简述：**  
Oracle MySQL客户端存在认证不当漏洞，由于客户端程序在处理网络协议时未能正确执行身份验证或访问控制，导致未经身份认证的远程攻击者可以通过多种协议利用该缺陷，绕过服务器施加的权限检查，获得对数据库的未授权控制。  
  
**0x04 影响版本**  
- 8.4.0 <= MySQL Server <= 8.4.13  
  
- 9.7.0 <= MySQL Server <= 9.7.4  
  
- MySQL Server 26.10  
  
- 8.0.0 <= MySQL Cluster <= 8.0.50  
  
- 8.4.0 <= MySQL Cluster <= 8.4.13  
  
- 9.7.0 <= MySQL Cluster <= 9.7.4  
  
- MySQL Cluster 26.10  
  
**0x05****POC状态**  
- 未公开  
  
**0x06****修复建议**  
  
**目前官方已发布漏洞修复版本，建议用户升级到安全版本****：**  
  
https://www.mysql.com/  
  
  
  
  
