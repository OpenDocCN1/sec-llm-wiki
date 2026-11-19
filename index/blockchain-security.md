# blockchain-security

8 个页面。本分类标签：`2016年黑客攻击` `360安全` `360安全科普` `BitGo` `Bitcoin Satellite` `Bitfinex` `BlockStream` `Bug 注入` `CVE-2019-9690` `DEF CON 2018` `Dbank` `EOS` `EVM` `HackerOne` `ISSTA 2020` `SIM token` `SolidiFI` `Telstar 18V` `Vulcan团队` `交易所安全` `以太坊` `传销币` `假钱包` `冷钱包` `加密货币安全` `区块链3.0` `区块链安全竞赛` `区块链诈骗` `卫星通信安全` `反编译工具` `多重签名` `字节码分析` `应急响应` `攻击复现` `智能合约` `智能合约安全` `智能合约虚拟机` `比特币交易伪造` `比特币盗窃` `漏洞挖掘` `漏洞检测评估` `漏洞赏金` `热钱包` `矿机骗局` `离线节点攻击` `空口数据加密` `空投漏洞` `红蓝对抗` `网络钓鱼` `自动化薅羊毛` `负责任披露` `超级节点` `远程代码执行` `逆向工程` `钱包安全` `零日漏洞` `静态分析`

- [[bitfinex-2016-hack-exchange-security]] `Bitfinex` `2016年黑客攻击` `多重签名` `热钱包` `冷钱包` `交易所安全` `BitGo` `比特币盗窃` — 深度复盘2016年Bitfinex交易所遭黑客攻击损失119,756枚比特币事件，剖析多重签名机制失效原因、热钱包架构风险、冷热钱包对比及交易所安全历史教训。
- [[blockchain-cryptocurrency-scams-prevention]] `区块链诈骗` `加密货币安全` `传销币` `矿机骗局` `假钱包` `网络钓鱼` `应急响应` `360安全科普` — 系统梳理区块链与加密货币领域常见的四大诈骗类型（传销、矿机、假钱包/软件、网络钓鱼）及其识别特征，提供被骗后的紧急止付报警流程与证据保全要点，助力用户建立风险免疫力。
- [[blockchain-smart-contract-reverse-engineering-intro]] `智能合约` `逆向工程` `字节码分析` `反编译工具` `漏洞挖掘` `EVM` — 基于 2019.12.19 每日安全看点归档整理，系统梳理智能合约字节码结构、主流反编译工具链及漏洞挖掘基础分析流程，为合约安全审计与逆向分析提供入门参考。
- [[blockstream-bitcoin-satellite-vulnerability-cve-2019-9690]] `BlockStream` `Bitcoin Satellite` `CVE-2019-9690` `卫星通信安全` `比特币交易伪造` `Telstar 18V` `空口数据加密` `离线节点攻击` — 深度复现 BlockStream 比特币卫星项目空口数据未加密导致的伪造交易注入漏洞（CVE-2019-9690），含 Telstar 18V 接收解码实测、上行信号计算、大功率伪造发射攻击链及无网络区域节点无法验证的放大危害
- [[dbank-wallet-security-challenge-2018]] `Dbank` `钱包安全` `红蓝对抗` `漏洞赏金` `DEF CON 2018` `360安全` `HackerOne` `区块链安全竞赛` — 记录 2018 年 Dbank 数字钱包安全挑战赛全流程：百万美元奖金池、红蓝对抗赛制（360 安全团队蓝方、全球白帽红方）、三阶段赛程（线上两轮 + DEF CON 2018 线下决赛）、目标范围、漏洞评级标准、报告流程及合作伙伴 HackerOne / Packet Hacking Village。
- [[eos-vulcan-vulnerability-disclosure]] `EOS` `Vulcan团队` `360安全` `远程代码执行` `超级节点` `智能合约虚拟机` `区块链3.0` `零日漏洞` `负责任披露` — 360 Vulcan团队在EOS区块链平台智能合约虚拟机中发现系列高危漏洞，攻击者可通过恶意合约实现超级节点远程代码执行，进而控制全网节点、窃取私钥、篡改交易。EOS官方确认暂缓主网上线修复漏洞。
- [[sim-token-airdrop-vulnerability-analysis]] `SIM token` `空投漏洞` `自动化薅羊毛` `智能合约安全` `以太坊` `攻击复现` — 深度复现 SIM 代币合约 initialize() 逻辑漏洞，分析攻击者通过部署恶意合约批量创建临时合约触发空投、转移代币并自毁销毁痕迹的完整攻击链，附带 Remix 复现代码与交易流程解析。
- [[solidifi-smart-contract-static-analysis-evaluation]] `智能合约安全` `静态分析` `漏洞检测评估` `Bug 注入` `SolidiFI` `ISSTA 2020` — ISSTA 2020 论文解读：SolidiFI 通过向智能合约所有语法合法位置注入 7 类典型漏洞代码片段，系统评估 Oyente、Securify、Mythril、SmartCheck、Manticore、Slither 六大静态分析工具的漏报与误报表现，揭示现有工具在检测能力与实用性上的显著鸿沟。
