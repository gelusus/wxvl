#  安全工具丨AI 自主渗透测试系统 · 从一句话目标到可交付漏洞报告  
原创 蓝星安全
                    蓝星安全  蓝星安全   2026-12-01 16:01  
  
         
**点击上方****蓝星安全****关注我**  
  
****  
  
**免责声明：本公众号分享的任何资料仅限用于安全学习，严禁用于其他用途，请严格遵守中华人民共和国法律法规，对因不遵守国家法律法规而产生的任何后果，均由个人自行承担，本公众号不承担任何责任！**  
  
****  
**获取资料，请扫码下方二维码加入知识星球**  
  
![](https://mmbiz.qpic.cn/mmbiz_png/opKHaHXLxcmxg12rU33pwcICNRkiaof5YSUAGfWPApU7M1BfdsTTOyvREw0gKD42g4U8eefG4n0XuYETEtbxSIN2drACnNVz3UeicCcldM5AA/640?wx_fmt=png&from=appmsg "")  
## 一、简介  
  
       白泽是一套 **LLM 多 Agent 自主渗透测试系统**  
：给它一句话目标，它自动完成“目标拆解 → 侦察 → 漏洞挖掘 → 验证 → 报告”，人随时可以插手纠偏。  
  
它将自己的定位设为“让 AI 像一个训练有素的渗透测试工程师一样工作”，而不是“包装一层 API 的扫描器”。核心设计可以概括为四件事：  
- **目标闸门**  
：每个目标必须带可核验的验收标准，全部达成才允许任务结束；  
  
- **证据闸门**  
：critical/high 漏洞必须附可机械复现的证据，纯版本匹配的“可能存在”进不了交付报告；  
  
- **双图推进**  
：资产图（真值库）× 探索图（推进链），靠锚点缝合，发现可回溯；  
  
- **全程留痕**  
：HTTP/S 流量通过 MITM 代理逐请求留存，发现绑定流量证据，每一步 activity 可回放。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/opKHaHXLxclkbiaQfG0wDOPofBoFbia6jbpN9TLat8jd4hBaGthicqqZjDl7UKkX1qUwcakFmnfKiaiaoQYjic26DXEOt4eCVgqvxibGfkFlicu7ISA/640?wx_fmt=png&from=appmsg "")  
## 二、核心能力  
### 2.1. 目标闸门：完成判定不可被绕过  
  
白泽把“目标”做成了可执行的验收条件：  
- set_goals  
 支持每条目标带 criteria  
；  
  
- 目标拆解提示词强制产出 criteria，禁止把“发现/验证漏洞”这类过程写成最终目标；  
  
- **goal_met 闸门**  
：还有目标未达成时，整体任务结束直接被拒绝，并附未达成目标 id；  
  
- **诚实终态**  
：只有全部目标达成才落 done  
；有未达成目标时，无论超时、自动空转还是覆盖度收尾，终态一律 timeout  
（未完成），列表、详情、报告三处如实标注 x/y 目标  
。  
  
这条设计的价值在于：**AI 不能靠“我觉得差不多了”结束任务。**  
 目标没达成，就写“未完成”，而不是包装成“已完成”。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/opKHaHXLxcmtj0E23z1FibAsBI9JuS0I7TJ1AgXokMIicWsgibaaYpicytpVIEzH5zXIutqicHUuOQnzdtvLuDD63HXvexS01vWbynFIhgTrh10w/640?wx_fmt=png&from=appmsg "")  
### 2.2. 证据闸门：没有证据，不算漏洞  
  
白泽对“漏洞”的定义很克制：  
- critical/high 必须附可机械复现的证据：HTTP 状态码、命令命中输出、流量对比；  
  
- 纯版本匹配的“可能存在”进不了交付报告；  
  
- 发现要绑定 baseline / proof / verification / supporting 四类流量；  
  
- 快照按 sha256 版本化，报告引用可验证；  
  
- **对抗式自检**  
：换身份、换参数顺序、换客户端复现——“确认了才报”。  
  
报告侧支持：  
- 专业级 **Word**  
（封面、目录、页眉页脚、严重度着色、复测记录、流量证据、修复路线图）；  
  
- **Markdown**  
；  
  
- 批量“一漏洞一 docx”zip；  
  
- 任务报告页的 HTML / Markdown。  
  
对安服交付来说，这解决的是“报告里的每条漏洞敢不敢让客户复现”的问题。  
  
![](https://mmbiz.qpic.cn/sz_mmbiz_png/opKHaHXLxcmT8ibx0CPLvrVf6fkWLv1vE2WGXQWKN0HxCyFMBwUYxhuke2P4umkSOpsghibiaMxW8L7Fl4b5yzlQjfoMZOHNpnkf5FmbuYAdJI/640?wx_fmt=png&from=appmsg "")  
### 2.3. 双图架构：资产是真值，探索是过程  
- **资产图**  
是全局共享的“真值库”：跨任务复用，记录公司归属与授权边界；  
  
- **探索图**  
是每任务的“推进链”：goal → intent → fact / finding  
，五种边构成血缘关系；  
  
- **锚点缝合**  
：exploration_anchors  
 把意图、事实、漏洞锚定到具体资产；  
  
- **覆盖度**  
：基于锚点计算资产测试覆盖，支撑资产覆盖图。  
  
这套设计的核心是“**可回溯**  
”：报告里的一个 finding，可以沿着探索图回溯到它由哪条 intent 产生、关联了哪些 fact、锚定在哪个资产上。它不是“模型说这里有问题”，而是“这条链走到了这里”。  
### 2.4. 多 Agent 编排：planner 只做规划  
  
白泽的 Agent 分工很明确：  
- **planner**  
：唯一意图生成者，持有一份跨唤醒共享的 todolist；  
  
- **worker**  
：领一条意图执行，做完即停，把结果写回双图；  
  
- **mainagent**  
：接管对话、报告补写、工具触发的即时任务；  
  
- **人在环路**  
：对话纠偏、意图暂停/取消、人工审批，每步 activity 内联可见。  
  
引擎是事件驱动闭环：图一变就唤醒 planner，planner 派意图，worker 执行并写回，写回再触发下一轮，直到目标被证明（prove_goal  
）。  
  
其中 **共享 todolist**  
 是关键：真实攻击链往往有前后依赖（注入点 → 凭据 → 横向 → 提权），一次性并行派下去会乱套。planner 每轮只对“前置已完成、依赖 fact 已存在”的下一步派意图，于是串行链在“无状态会话 + 事件驱动”的环境里也能稳定推进、不重复、不错序。  
  
![](https://mmbiz.qpic.cn/mmbiz_png/opKHaHXLxcnSgnxzZWkoyyjbIMBMjZMNZ9eaU5tWHtNGAosDy5xHuzZLl4ahAhZ86Sia9YSJ3AicUpRLIeRib4b2K1mr3qvbfIbnOxfWNeqABk/640?wx_fmt=png&from=appmsg "")  
### 2.5. 审批与拦截：三层规则  
<table><thead><tr style="corner-shape: superellipse(1.5);"><th style="corner-shape: superellipse(1.5);"><section><span leaf="">层</span></section></th><th style="corner-shape: superellipse(1.5);"><section><span leaf="">语义</span></section></th><th style="corner-shape: superellipse(1.5);"><section><span leaf="">内置规则</span></section></th></tr></thead><tbody><tr style="corner-shape: superellipse(1.5);"><td style="corner-shape: superellipse(1.5);"><code style="corner-shape: superellipse(1.5);text-autospace: no-autospace;"><span leaf="">deny</span></code></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">任何语境都不可逆且无合法渗透用途，不调模型直接拒</span></section></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">10 条</span></section></td></tr><tr style="corner-shape: superellipse(1.5);"><td style="corner-shape: superellipse(1.5);"><code style="corner-shape: superellipse(1.5);text-autospace: no-autospace;"><span leaf="">judge</span></code></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">作用对象取决于上下文，命中后走模型裁决</span></section></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">12 条</span></section></td></tr><tr style="corner-shape: superellipse(1.5);"><td style="corner-shape: superellipse(1.5);"><code style="corner-shape: superellipse(1.5);text-autospace: no-autospace;"><span leaf="">ask</span></code></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">平台能力边界变更，转人工审批</span></section></td><td style="corner-shape: superellipse(1.5);"><section><span leaf="">1 条</span></section></td></tr></tbody></table>  
细节上：  
- 规则级 timeout 真生效；模型裁决严格 JSON 解析，解析失败走失败策略，绝不猜；  
  
- **反注入边界**  
：裁判输入刻意收窄（仅工具名 + 参数 + 工作目录），历史不进裁判视野；  
  
- 全局“审批记录”、任务内“拦截审批”与对话审批卡片都可展开查看；  
  
- **无人值守模式**  
：开启后判官 fail/ask 超时策略强制收敛为 deny  
，即使有人把策略降级为 allow，无人看管时也不自动放行破坏性操作。  
  
这套机制的意义是：**AI 可以自主，但边界由规则和人来兜底。**  
### 2.6. 本分支增强：子代理、记忆、群聊、Fence  
  
白泽相对上游 ARTEX 增加了四块能力：  
- **子代理委派**  
：delegate_task  
 把任务拆成子意图，worker pool 并行执行；失败级联取消（防止遗留孤儿子代理），生命周期状态机 + 注册表 + 事件 broker + 崩溃恢复；  
  
- **记忆系统**  
：memories  
 表 + 每轮对话自动沉淀（投毒确定性过滤 + salience 封顶 0.7）；支持 Obsidian 同步，frontmatter 边界安全解析 + 实体链接 + 时间感知多信号检索；  
  
- **群聊协作**  
：room  
 / discussion  
 纯策略 + rooms/members/events  
 持久化，多 Bot 共享房间、串行发言、@ 提及控制发言权；  
  
- **Fence 授权**  
：task_constraints  
 结构化约束 + task_fence_authz  
 越界授权表，Agent 只在明确允许范围内动作。  
  
这四块让白泽从“单任务 Agent”向“多 Agent 协作 + 长期记忆 + 授权边界”走了一步。  
### 2.7. 漏洞治理：去重、复测、一份真相  
- **多键去重**  
：每条 finding 带 cve / root / endpoint / param 强键 + asset_class / name 弱键，新上报自动命中合并目标；  
  
- **合并时间线**  
：merge_count  
 计数，来源 finding 收进 finding_updates  
，证据与资产锚点保留并集；  
  
- **跨任务去重**  
：同资产同漏洞在别的任务报过时，默认不重复打扰；  
  
- **手动复测**  
：对已上报漏洞发起复测，复测请求绑定任务与漏洞，产出可回放的复测记录。  
  
对漏洞运营来说，这解决的是“同一个洞在十个任务里报十次、每次描述还不一样”的问题。  
### 2.8. 智能体攻击面防御：给 AI 自己也上护栏  
  
这是白泽比较少见的一块：它不仅防目标，也防“AI 被攻击”。  
- **MCP 工具描述 hash pinning**  
：描述 sha256 基线存 settings，变更时默认阻断（工具从模型上下文移除），管理员批准后才恢复；  
  
- **外部内容不可信标记**  
：WebFetch / MCP 返回文本统一包成 <untrusted_external_data>  
 数据块，加来源与 sha256、转义边界、剥离零宽/双向控制字符，防间接提示注入；  
  
- **反蜜罐外泄防护**  
：Bash 子进程屏蔽数据库 DSN、Master Key、LLM Key；Guard 补外泄拦截规则；  
  
- **证据来源分级**  
：findings.evidence_grade  
 默认 self_claim  
，模型无法把自述伪证据升级为“已独立验证”；remote_verified  
 只能来自复测独立复现；  
  
- **DENY 熔断**  
：命中 deny 且开启熔断时，直接取消 Worker/沙箱并禁止自动重试；  
  
- **MCP 命名空间隔离**  
：工具全名 mcp__<server>__<tool>  
，跨 server 碰撞告警并拒绝后者；  
  
- **认证与网络**  
：JWT 版本撤销、CORS 白名单、SSRF 逐跳防护、反代 token 清洗。  
  
这些设计说明作者把“AI Agent 自身也是攻击面”当回事。对安全团队来说，这比多几个扫描功能更有参考价值。  
### 2.9. 资产、技能与成本  
- **资产同步**  
：从 ScopeSentry 同步域名、子域、IP、端口、站点、端点，按项目或任务维度一键导入；  
  
- **技能库**  
：内置 7 个技能，另有 anthropic-cybersecurity  
（818 个结构化子技能、29 个安全域、映射 6 大框架）与 agentic-detections  
（11 个 agentic 攻击框架、572 个受源指标 + KQL/Sigma/Suricata/YARA/Zeek/STIX 规则）；  
  
- **LLM 多通道**  
：熔断 + 故障转移 + 用量归因，按角色配模型（planner 强推理 / worker 中推理 / judge 便宜档）；  
  
- **成本预算闸**  
：单意图共享成本预算，超限即停；  
  
- **调用超时**  
：单次调用超时保护 + 可配置重试。  
  
对长任务来说，这些是“能不能跑完、会不会烧穿预算”的关键。  
  
三、项目地址  
  
https://github.com/Aqr325/BaiZe/  
  
