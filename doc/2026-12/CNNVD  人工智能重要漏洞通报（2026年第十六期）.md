#  CNNVD | 人工智能重要漏洞通报（2026年第十六期）  
 中国信息安全   2026-12-01 02:07  
  
[](https://cisat.cn/all/14915419?from_tag=1)  
  
  
漏洞情况  
  
根据国家人工智能安全漏洞库（AIVD）统计，近期（2026年10月31日至2026年11月30日）共采集重要人工智能漏洞332个，AIVD对这些漏洞进行了收录。本周人工智能类漏洞主要涵盖了AutoGPT、FlowiseAI、DeepSeek等多个厂商（项目）。AIVD对其危害等级进行了评价，其中超危漏洞25个，高危漏洞135个，中危漏洞172个。  
  
## 一人工智能漏洞增长数量情况  
  
  
近期AIVD采集人工智能漏洞332个。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/uOZw5Efn8evMIicpIa98hf7dFkcRQiawJENp1RI07p6ORTakuSE2jhSvqpTvHNB0TNbLCARNIH7T1Fjz2fLpWBI39t9DmUagAsPPMvxZFnUCQ/640?wx_fmt=png&watermark=1#imgIndex=3 "")  
  
图1 近五周漏洞新增数量统计图  
  
## 二人工智能漏洞具体情况  
  
  
近期共采集重要人工智能漏洞332个，包括AutoGPT、FlowiseAI、DeepSeek等多个厂商（项目）的漏洞。其中超危漏洞25个，高危漏洞135个，中危漏洞172个。具体如表1所示：  
  
表1 人工智能漏洞列表  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/uOZw5Efn8evT0uuSVxYOLBxwwBWkYxxuiayOr8Q7Jd8eDx0N5hZKz7icKwVsiaGd8EgQFWicd8UsuU5WbflmwHTIaliaaaJILs4lpPxSruZ4e4aw/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4 "")  
  
## 三重要人工智能漏洞实例  
  
  
近期重要漏洞实例如表2所示。  
  
表2 本期重要漏洞实例  
  
![](https://mmbiz.qpic.cn/mmbiz_png/uOZw5Efn8eva1tSh38cUNtWbtiaVNNm1xuUZMVnvBxuyQTOHs8OM9AqnXAFmxicERjw5DfXGcyib0XntpOiaAeiaN8YMLsuKGVKraFko5BB1BwCo/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5 "")  
  
**1. FlowiseAI Flowise权限许可和访问控制问题漏洞（CNNVD-2026-51831419）**  
  
FlowiseAI Flowise是FlowiseAI公司开源的一款可视化编排语言模型应用流程的工具。  
  
FlowiseAI Flowise 3.1.4及之前版本存在权限许可和访问控制问题漏洞，该漏洞源于存在沙箱逃逸问题，攻击者利用该漏洞可以执行任意操作系统命令。  
  
目前厂商已发布升级补丁以修复漏洞，参考链接：  
  
https://github.com/flowiseai/flowise  
  
**2. DeepSeek Harness授权问题漏洞（CNNVD-2026-88391556）**  
  
DeepSeek Harness是中国DeepSeek公司开源的一款智能体（Agent）运行时框架。  
  
DeepSeek Harness 0.1.2-alpha.2之前版本存在授权问题漏洞，该漏洞源于缺少对用户的身份验证，攻击者利用该漏洞可以执行任意命令、拦截实时会话流量和日志。  
  
目前厂商已发布升级补丁以修复漏洞，参考链接：  
  
https://github.com/deepseek-ai/deepseek-harness/commit/3e24087bfaeabe40b58ba2f7b936895b8f93fe27  
  
**3. vLLM输入验证错误漏洞（CNNVD-2026-35433136）**  
  
vLLM是vLLM组织开源的一个适用于LLM的高吞吐量和内存高效推理和服务引擎。  
  
vLLM 0.28.0版本至0.33.0之前版本存在输入验证错误漏洞，该漏洞源于对用户的输入验证不当，攻击者利用该漏洞可以导致系统拒绝服务。  
  
目前厂商已发布升级补丁以修复漏洞，参考链接：  
  
https://github.com/vllm-project/vllm/security/advisories/GHSA-q9v9-qpjp-fc24  
  
  
（来源：CNNVD）  
  
  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/LJwWAbW20CjauiaQEcdBr1THD0oeQicYZKaT1MUmOoRibicxklQ98OMQwMNGL44An2lBEoibzqr6Y2gvRKWpuSVdPeIn3QtmflEBmDic1ib0C69AsI/640?wx_fmt=png&from=appmsg "")  
[](https://cisat.cn/)  
  
