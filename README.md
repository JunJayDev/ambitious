# ambitious

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

English · [简体中文](README.zh-CN.md)

Ask a coding agent how to improve something in plain words and it gives you the answer most people would give. You get the usual approach, typed faster.

A model knows far more methods from far more fields than it uses on a first pass. What it often gets wrong is your real situation: what will actually work, how people behave, what a market wants. `ambitious` is a skill for Claude Code and Codex that splits the job in two. The agent brings the ideas and the evidence from your repo; you judge what fits reality.

## What changes

The comparison below is an illustration written by the author to show the difference in approach, not a transcript from a recorded run.

Ask a plain agent to improve a pricing page:

> Here are some ways to improve your pricing page:
> 1. Highlight the most popular plan.
> 2. Add a comparison table.
> 3. Add customer testimonials.
> 4. Add an FAQ.
> 5. A/B test the CTA button.
>
> Want me to implement these?

Run `/ambitious our pricing page` in a repo that also holds an export of the support inbox:

> **Keep:** the free tier with no card. It's the only thing on the page a stranger can try in a minute.
>
> **Gap:** the page sells features, but people pay to skip one chore. **Evidence:** most tickets in `support/export.csv` are about exports.
>
> **Improve the base:** name the paid plan after the chore it removes and put the export demo above the plans. **Done looks like:** more new users reach their first export in their first session. **How you'd know:** compare that rate for two weeks before and after. **Rests on:** "people upgrade for exports" (guessed); the ticket count (checked).
>
> **New direction, last:** usage-based pricing for teams, only if exports turn out to be the whole story.
>
> **One question:** what do people do right before they upgrade today?

When the repo does not have data like that ticket export, the agent marks more of its beliefs as guessed and asks for what it needs.

## Install

For Claude Code, Codex, and other skill-compatible agents:

```bash
npx skills add JunJayDev/ambitious -g
```

Or through the Claude Code plugin marketplace:

```text
/plugin marketplace add JunJayDev/ambitious
/plugin install ambitious@ambitious
```

You can also copy `skills/ambitious/` into your agent's skills folder (`~/.claude/skills/` for Claude Code), or tell your agent directly:

```text
Install the ambitious skill from https://github.com/JunJayDev/ambitious
```

## Usage

Point it at something that already exists in your project or plans:

```text
/ambitious our pricing page
```

```text
/ambitious the onboarding flow in this repo
```

```text
/ambitious my plan for launching this next month
```

In Codex, invoke it by name in your prompt:

```text
use the ambitious skill on our pricing page
```

## How it works

The entire skill is one prompt in [`skills/ambitious/SKILL.md`](skills/ambitious/SKILL.md), with no code behind it. When you run it, the agent starts by reading what you already have and stating what works and should stay. It then measures the work against the best in the field and names each gap along with the evidence for it.

Rather than throwing out what exists, it pushes the current setup as far as it can go first. For every gap, it states what stays, what changes, and what it becomes, looking for ways up from five angles: the root purpose of the work and what doing it well would really take; what a top professional in the field would do with the same raw material and tools; how other fields have already solved the problem once you describe the work in plain verbs; where execution has become cheap (trying things, full coverage, and building a custom instrument cost very little now, while your attention, money, and strangers' trust are still expensive); and what can leave behind a reusable process, test, or dataset instead of a single output. It proposes a restructure only when improving the base cannot reach the goal, and explains why. Brand-new directions come last, and only when data or a clear precedent shows they beat what is there.

Every idea has to state what done looks like as a number or a named standard, how you would verify it worked, and the belief about reality it rests on, marked as checked or guessed. Where it is not clear which path will work, the agent sets up small side-by-side tries and names the signal that will tell them apart. Requiring evidence for every gap and a finish line, check, and marked belief for every idea is how the prompt keeps the model from sliding back into a generic checklist. It blocks the agent from passing off bigger scope as a better plan, hiding behind grand words with no target, swapping your goal for one that is easier to measure or easier for an agent to run, pitching ideas that do not touch what already exists, or stating guesses about what will work as facts.

While the mode is on, the agent changes nothing: no edited files, no drafts, and no sub-agents sent off to build. Replies are often long, because that space goes to laying out several options side by side rather than working out one favorite direction before you have chosen it. Every reply ends with a single question. The mode stays on until you end it. Once you pick a direction, the agent writes a short handoff with what to do, how to tell it worked, the first test to run, and where you sign off, then stops.

## Limits

By design, replies take longer and run longer than a normal chat turn. The skill works best when it has existing material to push against, such as a codebase, a live page, or a written plan, and has much less to go on with a blank page. It can still misread your situation, which is why every underlying belief is marked checked or guessed for you to judge. This is version 0.1.0.

## Where it came from

`ambitious` grew out of a few long arguments with Claude, followed by Felix Rieseberg's essay ["How to be more ambitious: A tutorial for humans with models"](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (October 13, 2026; Felix works on Claude at Anthropic). The push for depth (measuring against the best in the field) and range (borrowing methods from other fields) comes from the essay. Because the essay focuses on getting bigger ideas out of a model and says little about judging the result or finishing the work, this skill adds those two parts: surfacing the checked or guessed belief behind every idea and how to test it, and ending a decision in a handoff with a first test.

## Contributing

If the skill let your agent go wrong—for example, if it started building during the discussion, made the decision for you, padded the scope, or missed an obvious case—open an issue or pull request with your request, what the agent did, and what a good reply would have done, and add the case to [`evals/cases.md`](evals/cases.md).

## License

[MIT](LICENSE). If `ambitious` gives you a better angle on what you are building, star the repo so others can find it.
