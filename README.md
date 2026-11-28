# ambitious — An agent skill that makes your agent aim higher

English | [简体中文](README.zh-CN.md)

`ambitious` is an agent skill (`SKILL.md`) for Claude Code, Codex, and any other agent that supports skills. By default, an agent takes a request at face value and finishes routine work the standard way in less time. `ambitious` pushes it past the obvious answer—not just in coding, but whenever you are shaping a document, mapping out a plan, or running a workflow. Taking the work you already have in progress, it benchmarks your approach against top practitioners, focuses on the real outcome behind the task, and borrows methods from other disciplines.

## Install

```bash
npx skills add JunJayDev/ambitious -g
```

In Claude Code:

```text
/plugin marketplace add JunJayDev/ambitious
/plugin install ambitious@ambitious
```

## Use

```text
/ambitious <what you're working on>
```

## Why

Most people use AI to finish their routine work in less time and stop there. But models have passed the point where they only help with things you already know how to do. They can now do work beyond your own specialty and across fields you've never touched—if you point them in the right direction. That changes what AI rewards: not just speed, but ambition.

## How it works

The hard part is setting that direction and converging on what will actually work. Models know the methods and tools of almost every discipline, yet their grasp of reality—what users will do, what a market wants, which bet will pay off—is often off.

So `ambitious` keeps idea generation separate from judgment. While it is on, the agent touches nothing and builds nothing. It stays in discussion with you, putting several distinct options side by side—each grounded in your existing work, with a concrete target, the assumption it depends on, and a way to verify whether it worked. When you pick a direction, it writes a short handoff and waits for your go-ahead before executing.

## Example

Hand an agent data for a quarterly review and it will fill in slides or format markdown tables. Run `/ambitious` on the same task and it looks at why the review exists in the first place: catching problems early so leadership can move people and budget. Instead of tidier slides, it might propose testing your churn theory directly against raw logs with statistical tools, stress-testing the story the way a short seller or forensic accountant would, or building an early-warning check to run alongside the deck for a quarter.

## The prompt

The full prompt is in [skills/ambitious/SKILL.md](skills/ambitious/SKILL.md). If a reply ever breaks character—starts building unasked, decides for you, or mistakes bigger scope for better work—say so in the chat. The skill tells your agent how to log the failure case and open a pull request to `JunJayDev/ambitious` (or offer you a patch) to fix it at the source.

## Credits

Built on Felix Rieseberg's [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).

## License

MIT
