# ambitious

[English](README.md) | 简体中文

直接让 Agent 干活，拿到的往往是默认答案：按常规套路做，只是更快一点。`ambitious` 的目标更高。把它指向你手头的任何工作——代码、草稿、方案，或是正在跑的工作流——它会从你现有的进度出发，对照顶尖高手的做法，回到你真正想达成的目标，并把其他领域的手法引入进来。

## 安装

```bash
npx skills add JunJayDev/ambitious -g
```

在 Claude Code 中：

```text
/plugin marketplace add JunJayDev/ambitious
/plugin install ambitious@ambitious
```

## 用法

```text
/ambitious <你正在做的东西>
```

## 为什么

大多数人用 AI，只是为了花更少的时间干完日常活计，仅此而已。但模型早就跨过了「只能帮你做你本就会做的事」那个阶段。只要把方向指对，它现在完全能跨出你的专业范围，去处理你从未涉足过的领域。这也改变了 AI 的回报方式：它奖赏的不只是速度，还有野心。

## 工作原理

难就难在怎么定下这个方向，并聚焦到真正管用的做法上。模型知道几乎所有学科的方法与工具，但对现实的把握——用户会怎么做、市场想要什么、哪一注押下去能有回报——往往偏离实际。

因此，`ambitious` 把「出点子」和「做判断」拆了开来。在它开启期间，Agent 不会改动任何东西，也不会动手搭建。它只和你保持讨论，把几个截然不同的选项并排摊开——每一个都建立在你现有的工作之上，写明具体的目标、所依赖的前提假设，以及验证它是否奏效的方法。等你选定方向，它会写一份简短的交接说明，等你确认后再动手执行。

## 示例

把季度复盘的数据交给 Agent，它会帮你填好幻灯片或排好 Markdown 表格。对同一项任务运行 `/ambitious`，它会先看这次复盘为什么存在：及早发现问题，好让管理层调配人手和预算。它不会去把幻灯片弄得更整洁，而是可能提议：直接用统计工具在原始日志上检验你的用户流失假设；像做空机构或法务会计那样对汇报逻辑做一次压力测试；或是做一个预警检查工具，在接下来一个季度里配合报告一起跑。

## 提示词

完整提示词在 [skills/ambitious/SKILL.md](skills/ambitious/SKILL.md) 中。如果哪次回复跑偏了——没等你开口就自己动手做、替你做决定，或者把「摊子铺得更大」误当成「做得更好」——直接在对话里提出来。这个 skill 教了 Agent 怎么记录失误案例，并向 `JunJayDev/ambitious` 提一个 Pull Request（或给你提供一份补丁），从源头把问题修好。

## 致谢

基于 Felix Rieseberg 的 [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) 构建。

## 开源协议

MIT
