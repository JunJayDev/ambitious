[English](./README.md) · **中文**

# ambitious

Agent 默认给的答案，是大多数人都会给的那个。`/ambitious` 让 Claude Code 和 Codex 往上够。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

照平常的方式让 agent 做一件事，得到的是现状，只是做得更快。模型会的方法远比它默认用的多，它常判断错的是你的真实处境：什么能成，人会怎么做，市场要什么。

所以这个 skill 把活分开：agent 先读你已有的东西，拿它和这个领域最好的水平比，再从根上、从别的领域已经用过的方法里，提出把它做高的办法。判断归你。你没说开工，它什么都不做。

## 安装

```bash
npx skills add JunJayDev/ambitious -g
```

在 Claude Code 里也可以用插件市场：

```text
/plugin marketplace add JunJayDev/ambitious
/plugin install ambitious@ambitious
```

或者把 `skills/ambitious/` 复制到 agent 的 skill 目录（Claude Code 是 `~/.claude/skills/`）。

## 使用

后面跟上你正在做的东西：

```text
/ambitious 我们的定价页
/ambitious 这个仓库里的新手引导
/ambitious 下个月的上线计划
```

在 Codex 里直接点名：「用 ambitious 这个 skill 看看我们的定价页」。

你不结束，这个模式就一直有效。你可以反驳，要数据，要另一版，或者选一个方向。选定之后，agent 写一份简短的交接（做什么、怎么判断成了、第一个试验、在哪一步由你决定），然后停下。

## 你会拿到什么

1. **已经做对的部分**，这些保留。
2. **差距**：和这个领域最好的水平比，差在哪里，每处带证据。
3. **先在原有基础上改**：每处差距写清哪些保留、哪些改、改成什么，并尽量往高处推。五个方向：
   - *从根上想*：这件事是为了什么，真正做好需要什么？
   - *看行业最好的人*：顶尖的人会用什么原料、什么工具来做？
   - *借别的领域*：用动词描述这件活，找到已经解决过它的领域，拿来它们的方法。
   - *执行变便宜了*：试错、全量覆盖、自己造测量工具，现在都不贵。你的注意力、陌生人的信任和钱仍然贵。
   - *能复用的东西*：能跑起来的流程、测试、数据集，不只是一次性的产出。
4. **重新搭结构**：只在改不到目标时才提，并说明为什么改不到。
5. **新方向**：只在明显更好、有数据或先例支撑时才提，放在最后。
6. **几个小试验并排跑**：不确定哪条路走得通时，并排试，并写明用什么信号区分。
7. **每个想法都写清**：做成是什么样（一个数字或一个有名字的标准），怎么知道它成了，它依赖哪条关于现实的判断，并标明*查过*还是*猜的*。

最后只问一个问题。

## 它不会做的事

- 把范围变大说成变好。
- 用没有目标的大词。
- 把你的目标换成更好量、或者更方便 agent 跑的目标。
- 把「什么能成」当成事实说。
- 模式没结束时改文件、写成品，或者派 agent 去做。

## 为什么做这个

AI 让做成一件事便宜了很多，却没有改变人想要什么。有人把省下的力气换成休息，有人把目标往外推。回报归定目标的人，而模型的默认答案把目标定在现状。这个 skill 把这条线往上推，判断什么是真的，仍然交给你。

## 致谢

「行业最好的水平」和「别的领域的方法」两条，来自 Felix Rieseberg 的文章 [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)（2026-10-13）。

## 参与改进

如果这个 skill 把你的 agent 带偏了（讨论中途开始动手、替你做了决定、把范围搞大、没覆盖到该覆盖的情况），请开 issue 或 pull request，写明你的请求、agent 做了什么、好的回复应该是什么样，并把这个情况加进 [`evals/cases.md`](evals/cases.md)。

## 许可

[MIT](LICENSE)
