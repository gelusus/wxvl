#  把 Claude Code 变成漏洞猎手｜Claude-BugHunter 开源安全技能包详解  
原创 维度攻防
                        维度攻防  维度攻防   2026-11-28 08:59  
  
大家好，最近在安全圈大火的 Claude-BugHunter，很多师傅已经上手体验了。 它不是独立扫描器，而是一套面向 Claude Code 的**安全技能合集**  
，一句话概括：给 Claude Code 装上一套成熟的漏洞挖掘方法论，让大模型从普通编码助手，升级成可以配合安全研究员做赏金测试、授权渗透、红队评估的 AI 搭档。  
## 🔍 什么是 Claude-BugHunter  
  
项目作者：elementalsouls，开源协议 MIT GitHub：elementalsouls/Claude-BugHunter  
  
简单来说，它把几百份公开漏洞报告里沉淀下来的思路、测试向量、绕过手法、验证逻辑、报告模板打包成可加载的技能包，原生运行在 Claude Code 环境中mcpagentsm...。  
  
核心数据： ✅ 83 个自动加载安全技能 ✅ 15 条斜杠命令 /  
 快速调用 ✅ 基于 681 份公开漏洞报告提炼 ✅ 覆盖 24 大类常见漏洞模式 ✅ 配套企业身份、基础设施攻击矩阵 ✅ 双模式交互：对话斜杠命令 + cbh  
 终端 CLI ✅ 内置验证门机制，降低 AI 幻觉，提升漏洞可信度  
  
整套流程按照标准挖洞链路设计：**范围划定 → 信息收集（OSINT）→ 漏洞探测 → 验证复现 → 证据留存 → 输出报告**  
，同时叠加红队专项能力，贴合赏金猎人、渗透测试人员日常工作流。  
  
覆盖方向：  
- Web 应用安全、API 安全  
  
- OSINT 信息测绘、资产侦查  
  
- 云服务安全、身份权限攻击  
  
- 赏金漏洞挖掘、授权红队评估  
  
- 漏洞报告标准化输出  
  
> ⚠️ 重要前置提醒 本工具仅允许在**自有资产、拥有书面授权的测试目标、赏金计划明确范围内**  
使用。禁止用于未授权测试、非法入侵，一切违规操作后果由使用者自行承担。项目文档里也明确标注了合规边界，安全人一定要守住底线GitHub。  
  
## ⚙️ 两种使用方式  
### 方式 1：Claude Code 内斜杠命令（最常用）  
  
安装完成后，在 Claude Code 对话窗口直接输入 /  
 唤起命令集，调用对应的安全技能。 不用自己反复写超长 Prompt，内置的技能已经封装好成熟的思考框架，比如：  
- 划定测试范围，排除误测目标  
  
- 对站点做侦查，梳理攻击面  
  
- 针对 XSS、SQL 注入、权限绕过、SSRF 等漏洞做定向测试  
  
- 漏洞复现验证、整理 PoC  
  
- 直接生成符合赏金平台规范的漏洞报告  
  
内置的**7 问验证门**  
是这个项目很大的亮点：AI 输出疑似漏洞之后，会自动做多轮校验，判断是否存在误报、是否缺少复现条件，减少大家花大量时间去验证 AI 瞎编的漏洞，缓解大模型幻觉痛点。  
### 方式 2：cbh CLI 终端工具  
  
独立命令行工具 cbh  
，脱离 Claude Code 对话环境运行，适合：  
- CI/CD 流水线集成、自动化定期侦查  
  
- 批量、可复现的脚本化审计  
  
- 本地实验室批量跑规则，留存日志GitHub  
  
依赖环境：Python3.9+，支持 Windows PowerShell / Linux /macOS。  
## 🧩 和传统扫描器、普通 AI 渗透 Prompt 有什么区别？  
  
很多人会问：有 Nuclei、Xray，为什么还要用 Claude-BugHunter？ 这里不是替代关系，而是互补：  
  
表格  
<table><thead><tr><th style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;font-weight: bold;"><section><span leaf="">项目</span></section></th><th style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;font-weight: bold;"><section><span leaf="">传统 POC 扫描器</span></section></th><th style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;font-weight: bold;"><section><span leaf="">Claude-BugHunter</span></section></th></tr></thead><tbody><tr><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">优势</span></section></td><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">速度快、规则成熟、批量扫已知漏洞</span></section></td><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">逻辑推理、链式绕过、业务逻辑漏洞、复杂场景分析、写报告</span></section></td></tr><tr><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">短板</span></section></td><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">很难发现业务逻辑漏洞、自定义绕过、0day 类思路</span></section></td><td style="border: 1px solid rgb(204, 204, 204);padding: 8px;text-align: left;"><section><span leaf="">速度慢、依赖模型能力、适合研究员辅助，不适合无脑批量扫</span></section></td></tr></tbody></table>  
它也不是网上那种一段万能渗透 Prompt。 普通 Prompt 是临时给 AI 指令；而它是一套**结构化方法论库**  
，内置大量历史漏洞模式、测试思路、判断逻辑，相当于把上千份赏金报告的经验固化成技能，研究员可以基于它做发散，而不是从零引导 AI 思考。  
  
适合人群： ✅ BugBounty 赏金猎人，用来梳理攻击面、梳理测试思路、写报告 ✅ 渗透测试工程师、红队队员，作为辅助思考助手 ✅ 安全研究员，学习成熟漏洞挖掘思路 ✅ 甲方安全团队，内部授权自查、代码审计辅助  
  
不适合： ❌ 新手拿来一键扫站、自动拿权限 ❌ 无授权批量刷目标 ❌ 追求高速批量 POC 扫描场景  
## 📝 快速上手简述  
1. 前置：安装 Claude Code，Python3.9+  
  
1. Clone 项目仓库  
  
1. 执行对应平台安装脚本（bash /powershell）  
  
1. 启动 Claude Code，技能包自动加载  
  
1. /  
 查看所有可用命令，选择对应阶段开始测试  
  
1. 发现疑点后，走内置验证流程，确认可复现再整理报告  
  
> 小提示：不要完全信任 AI 输出结果。无论工具怎么优化验证机制，**人工复核永远是安全测试的必要环节**  
。  
  
  
 想亲手玩玩？马上行动  
  
GitHub 仓库：github.com/elementalsouls/Claude-BugHunter  
  
官方文档：elementalsouls.github.io/Claude-BugHunter  
  
