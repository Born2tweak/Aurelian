# Where Aurelian is going

[Back to the overview](../README.md)

*December 2026. A direction, not a description of finished features.*

## The problem

AI models often know far more than you get out of them. Ask a coding agent to "add login" and you may get something that runs. Ask as a senior engineer, spelling out session handling, rate limits, error states, migrations, and tests, and the same model can do much better work.

The knowledge was in the model both times. The difference was that someone knew what to ask for.

## The goal

**An ordinary request should get the work an expert's request would have gotten.** You bring what you want. Aurelian brings out the expertise the model already has.

It's for software engineers first, then for anyone who uses AI tools.

## How it should work

1. **Understand the request.** Work out what you're after and how ambitious it is. If different readings lead to very different results, show them and recommend one. Ask only what you alone can answer.
2. **Fill in what an expert would expect.** Work out the unstated requirements from the codebase, the domain, and the kind of task.
3. **Push back when there's a better idea**, and give the reason.
4. **Build it, then inspect the real result.** Run it, look at it, and compare it with the goal. Working is not the same as good.
5. **Keep improving until it meets the bar**, or say plainly what falls short.
6. **Remember what matters next time**, including decisions and corrections.

Aurelian should be a layer on the AI tools you already use, not another app. It should get more useful as models improve, so it shouldn't depend on working around one model's current weaknesses.

## How we'll know it works

Run the same real engineering task three ways, with the same model, tools, and limits:

| Version | What the agent gets |
|---|---|
| Plain | A short, ordinary request |
| Expert | The same request with a senior engineer's detailed requirements |
| Aurelian | The short request, with Aurelian |

Write the expert requirements and checks before any run, and keep them away from the plain and Aurelian versions. Judge the finished code: which requirements it met, what review caught, and how much human correction it needed. Reviewers shouldn't know which version they're reading.

The main measure is **how much of the gap between plain and expert Aurelian closes**. If Aurelian doesn't clearly beat the plain request, it isn't working. Report cost and time with every result, and repeat runs, because model output varies.

## Where it stands

- The framework in this repository is a set of written instructions. It predates this direction, and parts of it will change or go.
- The first comparison has started and has no results yet. **There is no evidence yet that Aurelian improves results.**
- The separate Runtime, built for long-running agents, is paused.

This builds on the project's earlier question, [what evidence supports "done"?](RELIABILITY.md) That still matters, but work can pass every check and still not be good enough.
