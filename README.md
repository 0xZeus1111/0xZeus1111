# 0xZeus1111

> **模型定上限，harness 定下限。**
> *Models set the ceiling. The harness sets the floor.*

我做的是 coding agent 的**可靠性工程**：不指望提示词让 agent 诚实，而是让"诚实"变成机器判定。

你可能是从 pi 生态某个仓库的 issue / PR 过来的——👋 欢迎。

---

## ⚒️ pi-coding-harness

给 AI 编码 agent 装质量闸门：**"任务完成" = `verify.sh` 退出码 0，不是 agent 说"测试已通过"。**

![真实会话实录：闸门拦截 → 强制补验 → 全绿](https://raw.githubusercontent.com/0xZeus1111/pi-coding-harness/main/assets/demo.gif)

- **虚报完成** → 收口一条命令过六道闸门；想跳过验证直接收工，停下前被钩子强制补跑全量验证
- **规则遗忘 / 约束规避** → 人工确认清单没逐条得到你的答复，源码文件根本不让编辑（HC-GATE 工具钩子拦截）
- **自审放水** → qa / code-reviewer 只读子代理交叉验证"自述 vs 证据"，产出者不等于验收者
- **坑反复踩** → 说一声"记坑"，检测命令自动注册进验证矩阵，同类问题复发 = 构建失败

零第三方依赖 · MIT · 一行装进任意 git 仓库：

```bash
npx -y pi-coding-harness /path/to/你的项目
```

📦 [pi-coding-harness](https://github.com/0xZeus1111/pi-coding-harness) ·
🧪 [pi-harness-example：一个真实工单的全程留痕](https://github.com/0xZeus1111/pi-harness-example) ·
📖 [机制设计文档](https://github.com/0xZeus1111/pi-coding-harness/blob/main/docs/harness-design.md)

本仓库自己就跑在这套闸门上：每次提交过两道人工审批 + 全量验证，CI 只有三行。文档承诺的行为，就是这个仓库每天执行的行为。

## 📚 pi-llmwiki-harness

同一个立场换一块阵地：知识库不该"提问时从碎片里现场拼"，该"入库时编译一次、之后持续维护"。agent 把新资料加工成互相链接、经过程序质检的 wiki 页面，之后提问直接查成品页——用 pi 做唯一运行时，模板 fork 即用。

- **编译而非堆摘要** → 一份资料入库，同步更新 5-15 个相关概念/实体页：补交叉链接、标注与已有内容的矛盾
- **质量是程序判的** → 断链 / 孤岛页 / 矛盾声明 / 未编译源 / 格式违规，收尾一条命令全量扫描落盘报告；写页面的 compiler 和判合格的 qa 是两个子代理
- **提问产生复利** → 有价值的问答建议存回综合分析页，库随使用变厚，下次提问站在上次结论上
- **结论必须可溯源** → 关键断言挂出处链接 + 当场标置信度；外部观点与自己的实践分区存放，投研/尽调场景的硬需求

作者个人环境长期运行实证：1407 页知识库，金融科技 / 后端架构 / AI 工程三个方向。

📦 [pi-llmwiki-harness](https://github.com/0xZeus1111/pi-llmwiki-harness)（中英双语 README · CI 全绿）·
🧭 补的是 RAG 路线的三个缺口：检索只给片段、问答不留存、入库不质检

## 🧭 在做的方向

- **两个 harness，一条主张**：coding agent 交付的可信度（pi-coding-harness）和知识库的可持续度（pi-llmwiki-harness），都不交给模型自觉，交给机器判定
- **语言无关的验证引擎**：只认"命令 + 退出码"，Shell / Go / JS 项目跑同一套机制
- **收集 agent 翻车案例** → 变成机器判定的防线。你的 agent 谎报完成的最有创意的姿势，欢迎来 [issue](https://github.com/0xZeus1111/pi-coding-harness/issues) 讲——已有 11 个事故变成了闸门

## 🪪 其他

PFPAsia · ERC-1111 / ERC-7629 统一代币标准
