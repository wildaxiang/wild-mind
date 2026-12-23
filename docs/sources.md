# 来源与复用边界

2026-12-23 核对。正文按问题重新编写，没有打包第三方 Skill、原书、译本、图片或代码。引用页面只为定位依据，不代表背书。外部项目许可不自动覆盖引用材料；若以后复制、改编或分发，须逐项复核许可、署名及版本。项目原创的 Skill 指令、示例和文档采用 [MIT 许可证](../LICENSE)；所链接或引用的原书、译本、文章、演讲及其他第三方资料不因本项目的许可获得授权，各自权利仍以其来源为准。

## 智慧条目

- [《周易·乾》](https://zh.wikisource.org/wiki/周易/乾)：按维基文库所示文本核对初九、九四、上九；保留原字形。经营类比为自拟。
- [《矛盾论》](https://www.marxists.org/reference/archive/mao/selected-works/volume-1/mswv1_17.htm)和[《实践论》](https://www.marxists.org/reference/archive/mao/selected-works/volume-1/mswv1_16.htm)：参考在线英译，未据此还原中文原话。
- [Jobs 斯坦福演讲](https://news.stanford.edu/stories/2005/06/youve-got-find-love-jobs-says)：大学发布的文字记录，书法与字体案例为当事人回顾。
- [Munger 演讲整理](https://fs.blog/great-talks/psychology-human-misjudgment/)：第三方转录，奖励与惩罚、夜班案例；不是独立企业研究。
- [Naval 访谈](https://nav.al/rich)：本人网站的产品和媒体杠杆讨论。实际应用举例不代表本人主张。

## 可选增强版本

以下版本于 2026-12-24 在隔离目录核对源码，再将原版或完整子包放到本机独立目录进行试验；**没有并入本仓库**。三者 GitHub 仓库元数据均标示 MIT，仍须逐项保留原许可并核对实际分发范围。

- [Agent Reach `1571cbd`](https://github.com/Panniantong/Agent-Reach/tree/1571cbd75eab08709e5ae3781d9e14a2b0ffd893)：多渠道读取，接入现状与失败场景见[验收](evaluation.md#跨平台读取实测)。
- [Scientific Agent Skills `e4e38c1`](https://github.com/K-Dense-AI/scientific-agent-skills/tree/e4e38c16181e688f379e7fbe287a9fae882b447d/skills/market-research-reports)：仅保留市场研究子包的原版参考、脚本、模板和许可；结构验证不等于事实核验。
- [Book to Skill `43ef077`](https://github.com/virgiliojr94/book-to-skill/tree/43ef077690882592d4065562a1410372484c17e7)：仅在获准的资料加工时使用，生成结果仍须人工核对原文。其[安全公告](https://github.com/virgiliojr94/book-to-skill/blob/master/SECURITY-NOTICE.md)提醒不要使用冒名重新上传的项目。

## 相关项目调研

下表为首版开发时核对的其他项目；其调研范围主要是仓库元数据、README，以及部分产品说明或 Skill 流程。Agent Reach、Scientific Agent Skills 和 Book to Skill 已在上节另列固定版本与本机实测结果，不能将这里的早期核对范围套用到它们。除最后一项外，下表所列 GitHub 仓库元数据均标示 MIT；不是逐文件的法律审查。

| 项目 | 核对重点 |
| --- | --- |
| [Think It Through](https://github.com/wildaxiang/think-it-through-skill/tree/dc59766997) | 另读产品说明与 Skill 流程，避免重复做目标访谈 |
| [Nuwa](https://github.com/alchaincyf/nuwa-skill/tree/c012a1adc6)、[Awesome Nuwa](https://github.com/nuwa-skills/awesome-nuwa/tree/ffa49b1f16)、[Persona Skills](https://github.com/momozi1996/awesome-ai-persona-skills/tree/729ff734f5) | 人物提炼和发现入口，不整库导入 |
| [Jobs](https://github.com/alchaincyf/steve-jobs-skill/tree/903e5d961d)、[Munger](https://github.com/alchaincyf/munger-skill/tree/c2b7b9c590)、[Naval](https://github.com/alchaincyf/naval-skill/tree/a139473009)、[Mao](https://github.com/wwwaapplleecu-source/mao-skill/tree/b6b3963478) | 候选参考；不将第三方人物归纳当作一手材料 |
| [LLM Council](https://github.com/karpathy/llm-council/tree/92e1fccb1b) | 比较独立回答与综合判断；未识别许可，未引入代码 |
