# The advisor

**A second opinion for your coding agent, before the expensive mistake and not after it.**

A coding agent agrees too easily: with you, and with itself. This plugin for [Claude Code](https://code.claude.com)
gives it somebody to answer to. The advisor asks hard questions, checks the claims, weighs the options and rules. The
agent may argue back, and only facts win.

You get fewer questions, and each one comes with a tested recommendation.

## How it works

```mermaid
flowchart LR
    A[Agent has a hard choice] --> B[Advisor asks questions]
    B --> C[Agent answers with evidence]
    C --> B
    C --> D[Advisor checks the claims]
    D --> E[Advisor rules]
    E -->|new fact| B
    E -->|the agent may decide| F[Agent goes on]
    E -->|only you may decide| G[You get a recommendation]
```

1. **It grills.** It sends open questions until no guess is left that could change the decision.
2. **It checks.** "The tests pass" needs the output. A number needs a measurement. Each claim is marked checked, wrong or
   unknown.
3. **It weighs.** It compares at least two real options, and always "do nothing, or delete something".
4. **It rules.** In about 200 words: the decision, why, what the losing option did better, what to leave out, and what would
   change it.

An invented example:

> **Agent:** Search is slow. Should I add a search server?
>
> **Advisor:** How slow, measured how, and with how many rows? Which query? Is there an index on that column?
>
> **Agent:** 1.8 seconds, one run, 40,000 rows. There is no index.
>
> **Advisor:** Do not add a server. Add the index and measure ten runs. A server is one more thing to run and to pay for.
> What would change this: still above 300 ms after the index.

It advises. **You decide** about money, promises to customers, personal data that leaves the system, and going live. An
answer of the advisor is never your approval.

## Install

In a terminal:

```
claude plugin marketplace add mahmoudmoe84/the-advisor
claude plugin install the-advisor@mahmoud
```

Then open your project in Claude Code and run this once:

```
/the-advisor:setup-advisory
```

It writes the project's facts for the advisor, a list for lessons, and the rule that tells your agent when to ask. It shows
you each file first. Run it again after an update that adds rules.

**You need:** Claude Code, and `python3` for two of the checks. The advisor runs on the model that
[`agents/advisor.md`](agents/advisor.md) names. Change that line if your account does not have it.

**On the web or a phone:** add this repository at claude.ai, *Customize > Plugins > Add marketplace*. An uploaded copy
works too, and does not update by itself.

## The skills

| Skill | What it does | Who starts it |
|---|---|---|
| `/the-advisor:ask` | Questions the caller, checks each claim, weighs the options and rules | Your agent, or you |
| `/the-advisor:learn` | Turns a mistake into a test, a coding standard or a corrected document, so that it does not happen again | Your agent, or you |
| `/the-advisor:prune` | Takes old and bloated text out of `AGENTS.md`, `LEARNING.md` and the decision records | You say yes first |
| `/the-advisor:setup-advisory` | Prepares a project | You, once |

A second agent, the `business-consultant`, helps when a choice touches the buyer, the price or the cost to serve.

## When your agent asks

It works alone by default. It asks before it acts when:

- the choice is expensive to undo: where data lives, a vendor, a promise to a customer
- it adds something to run or to learn: a service, a dependency, a new screen
- two good options are left, and your documents do not choose
- it is stuck after a second failed fix
- the request contradicts the spec
- it is about to bring you a decision

It does not ask about what your documents answer, or what it can undo in an afternoon.

## What the plugin checks by itself

The first three checks run only in a project that `setup-advisory` prepared.

| Check | When | Limit |
|---|---|---|
| A decision question that the advisor has not seen goes back once | At the end of a reply, and before a question dialog | It reads the wording, so it can miss one or stop for nothing. It does not see if the advice was used |
| A reply that admits a mistake goes back once when no lesson was recorded | At the end of a reply | It misses a mistake that the agent does not admit |
| A folder with older rules than `origin/develop` or the default branch is reported | At the start of a session | It compares with the last fetch |
| It asks if you want to prune when `AGENTS.md`, `CLAUDE.md` or `LEARNING.md` is over 50 lines, or `CODING_STANDARDS.md` over 1,000 | At the start of a session | It is silent in a project without `LEARNING.md` |

The first two checks read English and Arabic. The rules in `AGENTS.md` work in every language. For another language, open an
issue with the words that your agent uses.

## Your lessons stay yours

Facts and lessons stay in the project where they happened, in its own files. The plugin holds only the method, so nothing
from one project reaches another.

## Beside other skills

It works alone or beside any other set of skills. It decides if a thing should exist, where its data lives, what can fail and
what it costs. The design of code stays with the skill that you have for it.

## From `mahmoud-advisor` (version 1)

Version 2 has a new name, so an update does not bring it. Run:

```
claude plugin uninstall mahmoud-advisor@mahmoud
claude plugin marketplace remove mahmoud
```

Then install as above. In each project, replace `mahmoud-advisor:mahmoud-advisor` with `the-advisor:ask`, and
`mahmoud-advisor:` with `the-advisor:`.

## Change it

```
python3 tests/test_hooks.py
claude plugin validate .
```

## Licence

[MIT](LICENSE)
