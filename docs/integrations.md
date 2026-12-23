# 可选增强与复测

Wild Mind 单独可用。默认不扫描本机工具、不隐式安装、不读取其他项目。需要增强时，先确认宿主可用的能力与权限。下表是 2026-12-24 的一次本机验收，不是每台设备都有的能力。

| 能力 | 何时值得用 | 当次验证与边界 |
| --- | --- | --- |
| 原生检索、浏览器、GitHub | 能直接到原始材料时优先用 | 能读到的原文优于二手摘要。搜索结果、公开评价和实测是不同证据 |
| `market-research-reports` 1.5 | 比较多个产品、核数字、查引用关系或情景假设 | 原版子包单独保留，7 个脚本实跑。脚本验证格式与声明的一致性，不能代替原文核实 |
| `agent-reach` 1.6.3 | 缺少特定平台读取能力时 | 独立环境实测，只有 GitHub 小样取得所求资料；其他渠道见[记录](evaluation.md)。不当作默认后端 |
| `book-to-skill` 2.2.0 | 维护者处理获准使用的长资料 | 纯文本提取与校验可用。未验证整本长书、OCR、远程书源或自动安装；不是回答问题的依赖 |

## 复用，不复制

从[固定版本](sources.md#可选增强版本)取得原版，放在仓库外独立目录，保持许可。市场包只需要 `skills/market-research-reports/` 及仓库许可。上游 `compatibility` 字段在本次格式检查器中不被接受；如遇此限制，在本机副本把该行移到正文，保留其余内容和目录，不改上游。按宿主支持的方式添加项目级入口或明确让助手读取，不能假设自动发现。缺少增强时跳过专项步骤，保留证据局限。

本地示例：设置 `M` 为核实过的市场包绝对路径，使用 Python 3.11+，从独立工作目录运行。输入是上游合成样例，不是真实客户资料。

```sh
python3 "$M/scripts/validate_evidence_ledger.py" "$M/assets/source_ledger_template.csv"
python3 "$M/scripts/audit_claim_citations.py" "$M/assets/claims_ledger_template.csv" "$M/assets/source_ledger_template.csv"
python3 "$M/scripts/validate_competitor_matrix.py" "$M/assets/competitor_feature_matrix_template.csv" --source-ledger "$M/assets/source_ledger_template.csv"
```

真实研究按原模板在用户授权的私有目录填入来源、主张和竞品记录；不提交私人样本。先验证结构，再逐项核对影响结论的原始段落、数字和条件。不需要正式报告时不生成整套文件。

Agent Reach 和 Book to Skill 使用独立虚拟环境，不把命令存在当作渠道或格式已验证。公开网页检索也可能把查询发送给第三方。只传适合公开的检索词，不继承个人凭据，不自动安装渠道或复用浏览器会话。限流即停。书籍处理见[智慧库维护](wisdom-maintenance.md)。
