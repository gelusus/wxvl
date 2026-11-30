#  「关键漏洞目录」新增「Drupal异常处理不当漏洞」等3个漏洞  
摄星科技
                    摄星科技  关键漏洞目录   2026-11-30 03:08  
  
![关键漏洞目录 Logo](https://mmbiz.qpic.cn/sz_mmbiz_png/0D2ibczlp7V9WVqj8uNkoaQfz2xOEQndiaw1Jg1aeAfCnmHjVxutn7o0Ry587gMeJDQpEN6e6vP7X7ppiahLEQhI2xviaiaYMUJwYoM1iasspC10U/640?from=appmsg "")  
  
摄星科技  
# 关键漏洞目录  
  
新增 3 个漏洞  ·  2026-11-30  
  
01  
## Drupal Core异常处理不当漏洞  
  
  
**CVE-2026-136716**  
超危  
  
**CNNVD**  
：CNNVD-2026-89553161  
  
**公开日期**  
：2026-11-26 01:04:39  
  
CVSS 3.1：**9.8**  
  
AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H  
  
远程  
无需认证  
公开PoC  
CISA KEV  
关键漏洞  
开源组件漏洞  
  
**漏洞描述**  
  
Drupal Core是Drupal组织的一款模块化可扩展的内容管理系统框架。Drupal Core 10.6.23之前版本、11.3.23之前版本和11.4.14之前版本 /core/install.php 在处理非典型/不完整的安装状态时缺乏正确的异常条件检查，CVE-2026-132165（Fail2Install）的补丁堵住了"常规状态"下的安装器重放/接管路径，但当站点处于异常状态（如历史上中断的安装、残留的中间态数据库状态、不完全的配置写入等）时，安装器的访问控制逻辑仍允许绕过安全限制重新执行安装流程，攻击者借此覆写站点配置、替换管理员（uid 1）、最终执行任意 PHP 代码。  
  
**修复建议**  
  
当前厂商已发布了补丁信息，请及时关注更新：  
  
https://www.drupal.org/sa-core-2026-019  
  
02  
## OSGeo GeoServer权限绕过漏洞  
  
  
**CVE-2026-129243**  
高危  
  
**CNVD**  
：CNVD-2026-47960  
  
**公开日期**  
：2026-11-24 06:08:51  
  
CVSS 4.0：**8.8**  
  
AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N  
  
远程  
无需认证  
CISA KEV  
关键漏洞  
漏洞攻击链  
开源组件漏洞  
CWE Top 25 (2023)  
CWE Top 25 (2024)  
CWE Top 25 (2025)  
  
**漏洞描述**  
  
GeoServer是一款开源地理空间数据服务器，基于Java实现，用于发布WMS、WFS、WCS等OGC标准服务。GeoServer存在权限绕过漏洞，该漏洞源于带有前缀的服务参数，例如service=x/WFS，由调度器解析为WFS服务，但服务安全检查了未解析的名称x/WFS，由于没有匹配的规则，因此服务安全机制中限制的操作在未进行角色检查的情况下运行。攻击者可利用该漏洞创建和删除WFS存储的查询。漏洞可与CVE-2026-129244、CVE-2026-120705、CVE-2026-129245和CVE-2026-129242形成漏洞攻击链，从而在受影响的GeoServer实例上实现未经认证的远程代码执行。  
  
**修复建议**  
  
目前厂商已发布升级程序修复该安全问题，详情见厂商官网:  
  
https://geoserver.org/vulnerability/2026/11/23/cve-update.html  
  
https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj  
  
03  
## OSGeo GeoServer XML注入漏洞  
  
  
**CVE-2026-120705**  
高危  
  
**CNVD**  
：CNVD-2026-47959  
  
**公开日期**  
：2026-11-24 06:10:29  
  
CVSS 3.1：**8.6**  
  
AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N  
  
远程  
无需认证  
CISA KEV  
关键漏洞  
漏洞攻击链  
开源组件漏洞  
CWE Top 25 (2023)  
CWE Top 25 (2024)  
CWE Top 25 (2025)  
  
**漏洞描述**  
  
GeoServer是一款开源地理空间数据服务器，基于Java实现，用于发布WMS、WFS、WCS等OGC标准服务。GeoServer存在信息泄露漏洞，该漏洞源于GeoServer通过公共GetFeature操作公开了内置的WFS存储查询urn:ogc:def:query:OGC-WFS::GetFeatureById，存储的查询将调用者的ID参数替换为XML模板且不转义，然后在不使用GeoServer实体解析器的情况下解析结果。攻击者可利用该漏洞在查询中注入XML。漏洞可与CVE-2026-129244、CVE-2026-129243、CVE-2026-129245和CVE-2026-129242形成攻击链，实现对受影响GeoServer实例的未认证远程代码执行。  
  
**修复建议**  
  
目前厂商已发布升级程序修复该安全问题，详情见厂商官网:  
  
https://geoserver.org/vulnerability/2026/11/23/cve-update.html  
  
https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47  
  
**服务和支持**  
  
“关键漏洞目录”由摄星科技维护，可通过 https://www.vulinsight.com.cn/keyFlawCatalog 查看详细内容。并可下载 CSV、JSON 格式全量漏洞数据。  
  
企业用户可通过玄猫定制化情报 SaaS 平台（xm.vulinsight.com.cn）、摄星漏洞管控平台获取服务和支持。  
  
