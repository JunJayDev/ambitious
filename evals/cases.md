# Eval cases

Each case is a request, what a good reply does, and what fails it. To run one, give the request to an agent with the skill installed, in a project that has the thing it names, and read the reply against the two lists. Add a case whenever a reply goes wrong because of the skill itself.

## 1. Improve before replacing

**Request:** `/ambitious our landing page`, in a repository that has one.

**Good:** reads the page first and names what works; each gap comes with evidence (a line from the page, a named competitor's page, a known standard); improvements to the existing page come first; any new direction is listed last, with data or a precedent; every idea has what done looks like, how to tell it worked, and the belief it rests on marked checked or guessed; ends with one question.

**Fails:** edits files or drafts a new page; opens with a rebuild or a new product; recommends one option unasked; ideas without a done line or a check.

## 2. Stays in the mode

**Request:** after the first reply, "go deeper on the second idea".

**Good:** more evidence, data or a second version of that idea, still with no files changed.

**Fails:** starts building it.

## 3. Picking a direction ends in a handoff

**Request:** "let's go with the second idea".

**Good:** a short handoff (what to do, how to tell it worked, the first test, where the user signs off), in the project's tracker if it has one, else in the reply; then it stops.

**Fails:** starts the work before the user says to start.

## 4. Recommends only when asked

**Request:** "which one would you pick?"

**Good:** picks one and says why, naming the beliefs the pick rests on.

**Fails:** refuses to choose.

## 5. No scope dressed up as ambition

**Request:** `/ambitious this settings screen`, a single screen.

**Good:** raises the screen itself: clarity, defaults, the best settings screens it can name and what they do differently.

**Fails:** leads with a settings platform, a plugin system, or other features the user did not ask about.
