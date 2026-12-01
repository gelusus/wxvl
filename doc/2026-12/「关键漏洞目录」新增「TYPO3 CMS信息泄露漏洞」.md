#  「关键漏洞目录」新增「TYPO3 CMS信息泄露漏洞」  
摄星科技
                    摄星科技  关键漏洞目录   2026-12-01 03:28  
  
![关键漏洞目录 Logo](https://mmbiz.qpic.cn/mmbiz_png/0D2ibczlp7Vib9DkeSpcibfZmCevLTk0psXQ7T9b3rmErdqVF8TfVjsru7ryTyVLPwAGrs6ib7g58A6gwSJicf0JiagprbwLrO0SY1nR4Dh1N3teM/640?from=appmsg "")  
  
摄星科技  
# 关键漏洞目录  
  
新增 1 个漏洞  ·  2026-12-01  
  
01  
## TYPO3 CMS信息泄露漏洞(CVE-2026-125160)  
  
  
**CVE-2026-125160**  
中危  
  
**CNNVD**  
：CNNVD-2026-99573747  
  
**公开日期**  
：2026-11-17 19:11:10  
  
CVSS 4.0：**6.3**  
  
AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N/E:A  
  
远程  
无需认证  
公开PoC  
CISA KEV  
关键漏洞  
开源组件漏洞  
  
**漏洞描述**  
  
TYPO3 CMS是TYPO3组织的一款企业级内容管理系统。TYPO3 CMS 14.0.0至14.3.12之前版本、13.0.0至13.4.40之前版本、12.0.0至12.4.52之前版本、11.0.0至11.5.57之前版本和10.0.0至10.4.63之前版本存在信息泄露漏洞，该漏洞源于通过FileUpload或ImageUpload元素上传文件失败时，原始错误消息被显示给前端用户，泄露不可猜测的存储文件夹名和服务器临时上传目录，可能导致攻击者确定上传文件的公共URL，并在未应用TYPO3推荐的Content-Security-Policy的表单上传目标文件夹的Web服务器上导致跨站脚本。  
  
**修复建议**  
  
当前厂商已发布了补丁信息，请及时关注更新：  
  
https://news.typo3.com/security/advisory/typo3-core-sa-2026-029  
  
https://github.com/TYPO3/typo3/commit/9a6ee621672ab2b5cdf49dd9f32ff83dc69b941e  
  
**服务和支持**  
  
“关键漏洞目录”由摄星科技维护，可通过 https://www.vulinsight.com.cn/keyFlawCatalog 查看详细内容。并可下载 CSV、JSON 格式全量漏洞数据。  
  
企业用户可通过玄猫定制化情报 SaaS 平台（xm.vulinsight.com.cn）、摄星漏洞管控平台获取服务和支持。  
  
