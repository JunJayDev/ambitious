# ambitious

[![License](https://img.shields.io/github/license/JunJayDev/ambitious?style=flat)](LICENSE)

English · [简体中文](README.zh-CN.md)

Left to itself, an agent gives the answer most people would give. Ask for something the plain way and you get the status quo back, just faster.

`ambitious` (v0.1.0) is a skill for Claude Code and Codex that pushes your agent past the default answer before it touches your project. The whole skill is one prompt in [`skills/ambitious/SKILL.md`](skills/ambitious/SKILL.md).

## Where it comes from

The skill is built on Felix Rieseberg's essay ["How to be more ambitious: A tutorial for humans with models"](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (2026-10-13). Rieseberg is an engineering manager at Anthropic who has led engineering for Claude.ai, Cowork, and Claude Code Desktop. In the essay, he breaks ambition with AI into four parts: speed, altitude, depth, and range.

`ambitious` turns two of those into a working mode for your agent: **depth** (doing the job the way the best people in the field actually do it) and **range** (pulling in methods from other disciplines).

In Rieseberg's examples, that means asking Claude to keep your apps crash-free rather than patching crashes one by one. A quarterly business review stops being "a deck" and becomes thirty minutes to get busy people to buy a story about cause and effect and make a call under uncertainty. When the model reaches for a Markdown table, you push it to use the databases and statistical models top analysts actually run, or point it at the raw data and ask it to reproduce the team's belief that churn is an onboarding problem. Instead of asking the model to imitate how a short seller writes, you ask it to do what a short seller does to research a position.

## Before and after

Ask a plain agent for your quarterly review deck and it fills in the old template:

> Here is your Q3 deck with revenue, signups, and churn updated on the same slides from last quarter. Would you like me to add charts?

Run `/ambitious our Q3 review deck`:

> **What stays:** The one-page revenue summary that leadership already reads first.
>
> **The gap:** The deck shows churn climbing, but never explains why. Top analysts work from raw event logs, not last quarter's slides.
>
> **Improve first:** Check the belief that "churn is an onboarding problem" against the raw data before anyone builds a slide on it (marked *guessed* until then). Done means the deck names what drove churn and the three decisions it forces.
>
> **Rebuild (only if improving falls short):** The review exists so leadership spots trouble early. Put in a weekly check that would have caught this quarter's churn sooner.
>
> **One question:** Which decision does this meeting have to make?

## How it works

While `ambitious` is on, the agent does not edit your files. It reads what you already have first and points out what works and should stay. Next, it measures your current setup against the best in the field and names each gap with evidence.

It follows a strict order: improve what is already there first, propose a rebuild only when improving cannot reach the goal, and hold any brand-new direction for the end, bringing it up only when it is clearly better. When it is unclear which way will work, it suggests small side-by-side tries instead of guessing.

For every idea, it spells out what done looks like, how you will know it worked, and the belief the idea rests on, tagged as either *checked* or *guessed*. Every reply closes with a single question. Once you pick a direction, it writes a short handoff covering what to do, the first test to run, and where you sign off, then stops.

## Install

With the Skills CLI:

```bash
npx skills add JunJayDev/ambitious -g
```

In Claude Code:

```text
/plugin marketplace add JunJayDev/ambitious
/plugin install ambitious@ambitious
```

Or tell your agent:

```text
Install the ambitious skill from https://github.com/JunJayDev/ambitious
```

## Use

In Claude Code, pass what you are working on to `/ambitious`:

```text
/ambitious our pricing page
/ambitious the onboarding flow in this repo
/ambitious my plan for launching this next month
```

In Codex, ask for the skill by name.

## When it misses

If the skill leads your agent the wrong way, open an issue or pull request on [`JunJayDev/ambitious`](https://github.com/JunJayDev/ambitious) and add the case to [`evals/cases.md`](evals/cases.md).

## License

[MIT](LICENSE).

If it talks you out of shipping the default answer, leave a star so others can find it.
