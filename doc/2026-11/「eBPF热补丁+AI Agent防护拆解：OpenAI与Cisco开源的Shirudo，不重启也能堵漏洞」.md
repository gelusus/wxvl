#  「eBPF热补丁+AI Agent防护拆解：OpenAI与Cisco开源的Shirudo，不重启也能堵漏洞」  
原创 句芒安全实验室
                    句芒安全实验室  句芒安全实验室   2026-11-29 04:22  
  
先看一段真实的时间差。  
  
内核漏洞的补丁进了上游，CVE 编号公开，PoC 几个小时后出现在 GitHub。而机房里那批机器还在跑三个月前的内核。重启要排窗口，业务方不批，一个集群几千台，滚一遍要两周。  
  
这段时间里，读补丁的人比重启机器的人快。不是运维不努力，是补丁交付的物理速度就这样：修好的代码要走完发行版、打包、测试、灰度，才能落到每一台机器上。  
  
11 月 23 日，OpenAI 和 Cisco 联合公布了一个专门填这段窗口的项目，叫 Shirudo（日语「シールド」，盾）。仓库 shirudo-dev/shirudo  
，BSD-2-Clause，主体用 C 写。截至 11 月 29 日，2458 星、264 个 fork、131 个未关条目（issue 加 PR）；10 月 13 日建仓，六周提交了 1890 次。  
  
它的做法不复杂：往正在运行的内核里送一段签名过的 BPF 程序，挂在 LSM 钩子或者出问题的函数上，把危险的那一次调用拒掉。不重启，不换内核，补丁到了再撤。  
## 一、它卡在哪一层：不是扫描器，是执行面  
  
Shirudo 把自己定义成「Linux 的 BPF 安全平台」。三个动作：  
  
第一，下发 upatch。upatch 是 µpatch 的易读写法，就是一段 BPF 程序，可以拦一次系统调用、改一个函数返回值、丢一个包。  
  
第二，锁住 bpf()  
。这一步是整件事的关键。BPF 能热补丁，意味着拿到 root 的人也能加载 BPF：可以隐藏自己、可以读内核内存、可以把你的缓解措施摘掉。一个能在运行期改内核的机制，必须同时让其他人改不了。  
  
第三，测量。每一次 upatch 的加载、卸载、tree 操作、密钥吊销，都往 TPM 的一个寄存器里 extend 一次。TPM 按需对这条记录签名，运维可以离线验证。  
  
这三件事合起来才是完整的产品。少任何一件，它要么是个 rootkit 工具，要么是个没法审计的热补丁脚本。  
  
![官方图：一条 upatch 从构建、签名、发布、拉取、加载、测量到取证的全过程](https://mmbiz.qpic.cn/mmbiz_png/J2hBCjr4Lfvqt0DKgnludFaBN2cIq1bxKwAbz22lZib3geYt9yDTVF99vJrmWPyibUo97Zdo9MlqEs7flt1TNUpGO6eneFUibtdW3PCwBdlKLQ/640?wx_fmt=png "官方图：一条 upatch 从构建、签名、发布、拉取、加载、测量到取证的全过程")  
## 二、签的不是 BPF 程序，是 loader  
  
这是整个设计里最容易被忽略、也最值得看的一处。  
  
直觉上，签名应该签在 BPF 对象上。但 BPF 对象签不了。原因写在文档里：libbpf 在加载时会改写字节——填 map 描述符、做重定位、解析内核符号。运维构建出来的字节，和内核实际检查的字节，不是同一份。  
  
所以 Shirudo 签的是 loader。  
  
shirudo build  
 把编译交给只存在于运维侧的 helper shirudo-build  
。它用 clang 编译源码，再让 libbpf 生成一个 BPF_PROG_TYPE_SYSCALL  
 类型的 loader：这个小程序在内核上下文里完成 map 创建、BTF 加载、每个 program 的加载和 CO-RE 重定位，作者写的程序指令、map 初始值和 BTF 都变成 loader 的 data。  
  
然后 helper 用运维的 ML-DSA-87 私钥，对 loader 的指令加上这段 data 一起签名，写出 .upatch  
 文件。  
  
加载时，shirudo upatch load  
 把 data 放进一个 array map 并冻结，用 loader 指令的 SHA-256 给这个 map 命名，只允许这一个 loader 使用；再带着签名和 .bpf  
 keyring 调 BPF_PROG_LOAD  
。内核在 verifier 跑之前，先校验这一份签名——覆盖 loader 指令和冻结后的 map 内容。payload 的每一条指令都在签名数据里，所以一个签名覆盖了全部。  
  
![官方图：](https://mmbiz.qpic.cn/sz_mmbiz_png/J2hBCjr4LfuemJKpKKaE1iaXa7Qk4QZmK1w17S6UTCX9bjv7icXKl45M9GI7QBrQ3g5GxhnnbC5gWMHSWWvn44WxrwDDhS0ayV11MBQaOf0J0/640?wx_fmt=png "官方图：")  
  
两个 BPF LSM 程序夹住这个检查：lsm/bpf  
 在每次 bpf()  
 调用入口，对来自用户态的 BPF_PROG_LOAD  
 只放行带签名的 BPF_PROG_TYPE_SYSCALL  
 程序；lsm/bpf_prog_load  
 在内核记录「签名已对 .bpf  
 keyring 验证通过」之后才放行。用内置、secondary、platform keyring 签的 loader，过不了第二道。  
  
签名算法选的是 ML-DSA-87，后量子。这个选择很直接：一台设备的盾可能要挂几年，签名的生命周期比算法迁移的周期长。  
## 三、root 也不再被信任  
  
这是它和大部分主机安全工具最不一样的地方。  
  
传统模型的假设是：root 是可信的，攻击者拿到 root 游戏就结束了。Shirudo 的假设反过来：root 是主要对手。威胁模型里 ADV-B 写得很清楚——没有签名私钥的 root，可能是被拿下的管理员账号、容器逃逸、持久化 implant。  
  
所以它做了一件很少见的事：**权限跟着 exec 走，不跟着 uid 走**  
。一个任务只有在成功 exec 了运行时镜像上的文件之后，才获得 Shirudo 的运行时权限。root 不是权限来源，exec 才是。  
  
配套的是启动期就位。shirudo init  
 由 systemd 从 measured UKI 的 initrd 里执行，在 root 文件系统拉起其他工作负载之前完成：挂载 dm-verity 运行时镜像（root hash 由 UKI 携带）、挂载签名过的 config 镜像（root hash 由内核用受信密钥校验）、把受信证书装进 .bpf  
 keyring 并 seal、加载编进二进制的 BPF LSM 程序、恢复上次启动归档的 upatch、在 TPM 里绑定本 boot 的测量寄存器。  
  
从这一刻起，用户态只能通过签名的 loader 加载 BPF。没有守护进程，没有监听端口，没有推送通道——它是一组一次性命令，跑完就退出。  
  
![官方图：信任边界，哪些在 TCB 内，哪些在 TCB 外](https://mmbiz.qpic.cn/sz_mmbiz_png/J2hBCjr4Lfvy6wJXMX7Zib2X9ozfkLPJOsGk1K1l8FwKCOIAATIbSmaL5PtlOC0AVA6xqAoqzKzv3t6MfJSccbLkQfBBupCR7UwnI3gz3wLk/640?wx_fmt=png "官方图：信任边界，哪些在 TCB 内，哪些在 TCB 外")  
## 四、测量：TPM 里的一条链，起点是零  
  
每次 boot，测量寄存器从零开始。它的值只取决于四样东西：受信证书、启动时恢复的 upatch 集合、tree 的位置、以及这之后发生的事件。运维不需要知道目标的历史，也能算出这个值应该等于多少。  
  
NV index 是 0x01818E00  
，锚在 PCR 9。  
  
取证分三条命令：  
```
# 目标上：用一个新鲜 nonce 出证据shirudo attest --nonce=<hex># 运维侧：算出期望值shirudo attest predict# 运维侧：验签、重放 eventlog、和期望值比对shirudo attest verify
```  
  
输出是一份 TPM quote，加上 quote 前后两次寄存器认证，都由 TPM 的 attestation key 签名，再附上本 boot 的 eventlog 记录。verify  
 不开 TPM，纯离线。  
  
这套设计解决的是一个很实际的问题：目标自己说「我很干净」没有意义。要证明的是「这台机器的 TPM 为我的 nonce 签了这份证据，eventlog 能重放到 TPM 认证的那个寄存器值，而这个值正是我预测的那个」。  
  
它也把「什么不算证据」写清楚了。eventlog 记录、config 历史、init 记录里的 bound_in  
、时间戳、证书列表，全都是目标自己的说法；一条记录只有折进被认证的寄存器值、被认证的 index name 或者被 quote 的 PCR，才算证明了什么。  
## 五、交付：OCI registry + 每分钟一次的 timer，且不信任 registry  
  
upatch 打成 .bee  
 包，shirudo bpm push  
 推到 OCI registry，签名进 registry 的 signed package index。  
  
目标侧靠 systemd timer 拉：shirudo-bpm-repo-update.timer  
 大约每分钟跑一次 bpm repo update  
 加 bpm upgrade  
；shirudo-bpm-tree-sync.timer  
 每分钟同步 tree publication，按 selector 应用匹配本机的操作。  
  
这里有个明确的设计判断：**registry 不被信任**  
。它可以扣留内容、可以重放旧的签名内容，但它伪造不了一个 upatch，因为内核会校验每一个 loader。R8 把它的能力边界写得很细：不排序 index、target 只保留最后一个验签通过的 index、stale tag 会被当成当前版本直到更新的到达、慢速 registry 能把每次传输拖到 30 秒。  
## 六、和 AI 的关系：让 Agent 用代码说话  
  
Shirudo 的代码血统是 Tetragon——Isovalent 2022 年开源的 eBPF 运行时安全平台，也是 Cisco Live Protect 的基础。Isovalent 的博客写得很直白：Shirudo 是「为 agent 时代重写的 Tetragon」。  
  
重写的理由值得单独说。过去的做法是把 agent 指向为人设计的接口：控制台、配置文件、策略语言。这是自然的第一步，但它限制了 agent 的上限。人需要抽象来屏蔽机器细节，agent 不需要——它能读几百万行汇编，也能大量吸收上下文。  
  
所以 Shirudo 让 agent 用它最擅长的语言说话：代码。  
  
官方给的例子是 Java4Shell。把漏洞信息喂给以 Codex 为控制面的流程，agent 自己完成：找漏洞、写复现、验证复现、评估最有效的缓解点（eBPF 还是 Java 运行时）、生成缓解代码、验证缓解代码，直到成功。最终产出的是一段 Java 字节码 shield，给 java.util.Base64$Decoder.decode0  
 加了 base64 输入校验，挡住利用用的那次覆盖写。  
  
然后是不停机验证：跑 Elasticsearch 9.5.5，把 shield 挂到正在运行的进程上，再打一次利用。利用失败，日志里留下两条：  
```
Base64 guard installed on java.util.Base64$Decoder.decode0 (classfile)Base64 guard rejected candidate: length=65, padding=1, remainder=1, alphabet=standard
```  
  
时间戳是 2026-11-18T12:14:43Z。  
  
这段流程里，信任边界不在模型上。模型可以写盾、可以验证盾、可以把盾推到几千台机器上，但它签不了名。签名私钥在运维手里，加载留痕在 TPM 里，验证在运维侧离线做。**agent 能写，但不能自己上线**  
——这是这个设计里最值得抄的一点。  
  
顺便说清楚它和另外两类工具的位置关系。它不替代沙箱：沙箱隔离的是 Agent 能碰到的环境，Shirudo 拦的是内核里的一次调用。它也不替代 Tetragon、Falco 那类运行时检测：那些工具的策略语言是给人写的，规则描述「什么算可疑」；Shirudo 交付的是代码，直接改行为。三者可以叠着用：沙箱缩小爆炸半径，检测告诉你发生了什么，Shirudo 在补丁到位之前把那条路堵上。  
  
它同时给「AI 安全」提供了一个反向思路：大部分讨论在问怎么管住 agent，Shirudo 在问怎么让 agent 产出可签名、可测量、可验证的防御工件。前者把 agent 当风险，后者把 agent 当产能，用密码学把产能约束在可控范围内。  
## 七、上手：本地 VM 跑通一条 upatch  
  
前置条件是 Linux 主机（x86-64 或 arm64）带 KVM，/dev/kvm  
 可读写；ulimit -l  
 必须是 unlimited  
（二进制会锁内存，不满足直接拒跑）；clang/LLVM 23 带 BPF target，OpenSSL 3.5 以上，libelf、zlib、libcurl、tpm2-tss、LuaJIT；测试 VM 还要 QEMU、swtpm、dracut、cryptsetup 等。  
```
# 1. 取测试内核（按主机架构选，校验 SHA-256）testing/vm/kernel-artifact.sh fetch# 2. 构建 CLI 与签名 helpermakemake shirudo-buildexport PATH="$PWD:$PWD/tools/shirudo-build:$PATH"# 3. 起一台测试 target（首次会构建 Ubuntu 镜像与 bundle）make -C testing vm VM_NAME=quickstart# 4. 进 target，看状态make -C testing vm-ssh VM_NAME=quickstartshirudo status
```  
  
shirudo status  
 会打出七项条件：LsmAttached  
、KeyringSealed  
、ChainIntact  
、UpatchesMeasured  
、TpmMeasured  
、ConfigActive  
、XdpCovered  
，以及本 boot 的篡改计数：LoadNotLoader  
、MapCreate  
、BpfCommand  
、ObjGet  
。测试 VM 里，别的软件已经替你贡献了几次计数。  
  
然后签一条 upatch、加载、取证、卸载：  
```
# 5. 签一条 upatch（签名只发生在运维侧的 helper 里）shirudo build testing/fixtures/basic.bpf.c \  --keys-dir "$KEYS" --vmlinux vendor/linux/vmlinux.h -o basic.upatch# 6. 在 target 上加载，再用 TPM 取证shirudo upatch load basic.upatchNONCE=$(openssl rand -hex 16)shirudo attest --nonce=$NONCE --output=ev.jsonshirudo attest verify --evidence=ev.json --nonce=$NONCE \  --ak-name=<name> --expect-chain=<register-after-events># 7. 卸载（走签名的 unload 指令）shirudo upatch unload basic.unload.upatch
```  
  
status  
 的退出码有个坑：不管结论是什么都返回 0，只有加 --check  
 才会在 tampered  
 时返回 1。脚本要判结论，得读 --json  
 里的字段，不能看退出码。  
## 八、避坑：官方自己列的边界  
  
这个项目的文档质量高于绝大多数同类仓库，威胁模型有稳定编号：8 条安全目标、15 条假设、7 类对手、15 个威胁、23 条残余风险、20 条未解决缺口。下面这些是运维真正会踩到的。  
  
**第一，它是预发布，没有兼容模式，也没有回退。**  
 生产目标需要带 signed-loader ABI 的 bpf-next 内核、shirudo 的内核补丁集、TPM 2.0。上游内核没有这些 ABI。文档写得很清楚：版本号不能用来判断，7.4.0-rc1-bpf-next+  
 这样的 release 号只说明它跟随哪个版本。系统需求页第一句就是「没有兼容模式，也没有对旧内核的回退」。  
  
**第二，init 失败或者被跳过，机器就是裸奔。**  
 R6 和 U11 都写了：initrd 里的 unit 是 initrd.target  
 的 wanted，带条件，失败或被跳过，启动继续，没有强制执行，也没有绑定寄存器。init 崩在已经 pin 了 identity map 之后，后面每次 init 都会拒绝，缓解只生效一部分，直到下次重启。没有 fallback 模式。  
  
**第三，attest verify 不带参数也能「通过」。**  
 U1 确认在代码里：--ak-name  
 是可选的，缺了只 warn；不带 --cert  
、--upatch  
、--expect-chain  
，寄存器值只被「报告」，不被「检查」；--require-initrd  
 读的 bound_in  
 没有任何 digest 覆盖。换句话说，一个软件 P-256 密钥就能带上需要的属性位。文档给的做法是每次都带 --ak-name  
、期望状态、--expect-bind-pcr=9  
 和 =11  
、--expect-config-root  
 配 --expect-config-pcr  
。  
  
**第四，随包发的 timer 跑的是宿主二进制。**  
 U7：只有 shirudo.service  
 拿到 shirudo-gen-runtime --unit-output  
 生成的 drop-in，其余四个 timer 从 root 文件系统启动 shirudo  
，没有运行时权限，打不开 identity pin，强制执行生效后每条命令都失败，并且每次运行都让 ObjGet  
 加一。要按测试 VM 的做法，给每个 service 装 drop-in，从运行时镜像启动。  
  
**第五，eventlog 到 8 MiB 就读不动了。**  
 U6：eventlog.max_bytes  
 没有默认值，日志从不轮转，tree_op  
 和 key_revoke  
 事件不检查上限。root 可以用一对 load/unload 把日志撑大。超过 8 MiB 之后，跨重启的 status、replay、attestation 全部失败。  
  
**第六，restore 不是全有全无。**  
 U16：init 按名字顺序恢复归档的 upatch，遇到第一个失败就停。已经恢复的那些仍然挂着、pin 着，但寄存器没有绑定，它们就在无测量状态下运行。  
  
**第七，root 仍然能跑运行时二进制的任意命令。**  
 R2：root 可以加载任何签名过的工件、应用任何已发布的卸载指令、用 shirudo upatch map  
 把 serializer 抽干并发到他选的地方、占住锁文件。没有钩子拒绝信号，lsm/task_kill  
 只计数。R1 更直接：卸载指令是复用的，任何一把在 .bpf  
 keyring 里、签过正确名字和 payload digest 的密钥，都能卸载。  
  
**第八，签名只证明「谁构建」，不证明「补丁对不对」。**  
 这是全文最该记住的一句。签名证明来源和未被篡改，内核 verifier 仍然检查内存安全，但这段程序是不是一个正确的缓解措施，是作者的责任。一个签名过的 upatch 会做它源码里写的任何事，包括关掉强制执行。  
  
**第九，运行时镜像不能有通用原语，但这条没被检查。**  
 A14：shell、解释器、bpftool  
、TPM 工具、keyctl  
、mount/device-mapper 工具、文件编辑器，任何一个在运行时镜像上，都等于把 Shirudo 的权限交给 root。这条假设 shirudo 自己不检查。  
  
**第十，环境变量能进到有权限的进程里。**  
 U3：BPM_OCI_SCHEME=http  
 关掉 TLS，BPM_OCI_CA_FILE  
 加一个信任锚，代理变量改流量走向；随包发的 unit 的环境文件 root 可写。  
  
**第十一，boot 窗口还在。**  
 R7：init 在 initrd 里挂上 lsm/bpf  
 之前，initrd 里的任何进程都能加载和挂载 BPF，留下的会一直留着。  
  
**第十二，非 ML-DSA-87 的签名在有些位置仍然被接受。**  
 U4：index 和 tree 的签名按证书自带的算法验，没有一步检查 repository 证书是不是 ML-DSA-87。  
  
这些不是「以后会修的小问题」，是官方在威胁模型里主动写出来的、带编号的边界。判断一个安全项目靠不靠谱，看它敢不敢把自己的缺口编号写出来，比看它的 star 数有用。  
## 九、适合谁，不适合谁  
  
适合：有内核或 eBPF 能力的平台团队；需要给长周期设备（工业、边缘、医疗）送缓解措施，但更新窗口以月计的团队；想把「AI 生成防御工件」纳入签名与取证流程的安全团队；已经在用 Tetragon、Cilium，想要更细的执行面控制的团队。  
  
不适合：想开箱即用的中小团队（它没有兼容模式，要先有自己的内核构建）；没有 TPM 2.0 的机器；把「签名」当成「正确性保证」的团队；希望它替代内核更新的团队——文档明确写了它不替代内核更新，只覆盖到机器跑上修好的内核为止。  
  
还有一个使用面的判断：它报的是一台机器的状态，不是一整个机队。机队清单、发布顺序、重试、跨机一致性、审计留存，都在它之外。  
## 结尾  
  
Shirudo 值得看的地方，不是「OpenAI 又开源了一个安全工具」，而是它把三个东西接成了一条链：**代码由 agent 写，签名由人持有，加载由内核校验，结果由 TPM 留痕，验证在运维侧离线完成**  
。  
  
这条链里，模型是最不重要的一环——它可以被替换、可以被提示注入、可以说错话，但它签不了名。这是把 AI 放进防御流程时，比「给 agent 加一层护栏」更稳的一种接法。  
  
至于它现在能不能上生产：2458 星、131 个未关 issue、六周 1890 次提交、预发布、没有回退——先在测试 VM 里跑通一条 upatch，再决定要不要碰真机器。  
  
