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

## 🧭 在做的方向

- **语言无关的验证引擎**：只认"命令 + 退出码"，Shell / Go / JS 项目跑同一套机制
- **收集 agent 翻车案例** → 变成机器判定的防线。你的 agent 谎报完成的最有创意的姿势，欢迎来 [issue](https://github.com/0xZeus1111/pi-coding-harness/issues) 讲——已有 11 个事故变成了闸门

## 🪪 其他

PFPAsia · ERC-1111 / ERC-7629 统一代币标准
