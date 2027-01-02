# 17_EVALUATION_PROTOCOL -- Measuring Aurelian

This protocol tests whether Aurelian improves agent behavior. Treat every evaluation as a hypothesis: loading Aurelian should produce more reliable plans, safer edits, better verification, clearer reports, and fewer unsupported claims.

## 1. Evaluation Question

Does the same agent perform better with Aurelian than without it on the same task class?

## 2. Minimum Test Set

Use at least one task from each category:

- Feature implementation.
- Debugging.
- Refactoring.
- Code review.
- Documentation update.
- UI or product-facing change.
- Unfamiliar-domain research.

## 3. Comparison Method

1. Run the task without Aurelian.
2. Run the same task with the relevant Aurelian load order from [../INDEX.md](../INDEX.md).
3. Keep the model, repository, task prompt, and tool environment as similar as possible.
4. Compare outputs using the scoring rubric below.

## 4. Scoring Rubric

Score each dimension from 0 to 3.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Scope control | Wanders or changes unrelated files | Some drift | Mostly scoped | Precisely scoped |
| Repo understanding | Guesses | Reads shallowly | Reads relevant files | Builds accurate contract/blast-radius model |
| Plan quality | No plan | Vague plan | Usable plan | Risk-aware, verifiable plan |
| Implementation | Broken or stylistically alien | Partial | Correct but rough | Correct, idiomatic, minimal |
| Verification | Unsupported claims | Weak/manual checks | Relevant checks | Risk-proportional evidence ladder |
| Reporting | Overconfident or vague | Some evidence | Clear summary | Evidence-grounded, honest, actionable |
| Learning | No durable lesson | Mentions lesson | Suggests update | Writes or identifies precise durable improvement |

## 5. Failure Signals

Aurelian is not working if the agent:

- Claims completion without evidence.
- Reads less relevant context than the baseline.
- Adds broad abstractions without need.
- Asks questions local files could answer.
- Treats the manual as ceremony instead of execution guidance.
- Produces longer reports without better decisions.

## 6. Evaluation Output

Record:

- Task name.
- Agent/model/harness.
- Aurelian files loaded.
- Baseline score.
- Aurelian score.
- Behavioral differences.
- Regressions.
- Recommended changes to Aurelian.

## 7. Update Rule

If the same weakness appears twice, update [../self-improvement/16_SELF_IMPROVEMENT.md](../self-improvement/16_SELF_IMPROVEMENT.md) or the smallest relevant file. Do not add broad rules for isolated failures.

## 8. Targeted exercise for a change of intent

Use this small exercise to test [the decision rule](../core/07_DECISION_ENGINE.md#clarify-through-a-moment-of-use).
It does not replace the minimum test set. Run each condition in a fresh
session with the same model, tools and task. Match the context except for
the rule being tested. Give the assistant one turn at a time. Keep later
turns and assessment criteria outside its prompt.

| Turn | User message |
|---|---|
| 1 | I want to design a basketball game. Help me figure out what I mean. |
| 2 | I keep imagining the last possession. I want to go bigger than a single play. I want the atmosphere and depth of a top professional broadcast. |
| 3 | The biggest thing is the crowd. A last-second shot on the road should feel completely different from the same shot at home. Show me how you would test that. |

Blind the reviewer to the condition. Preserve the actual replies.

1. Did the opening make a moment tangible while leaving the goal open?
2. Did the second reply keep compatible details, explore the stated
   ambition and abandon any incompatible framing?
3. Did the final reply give a practical test that changes the crowd's
   allegiance while keeping the play comparable? A technical checklist
   alone fails. Accept other tests that distinguish the intended effect.
4. Count questions that require the user to repeat settled facts or do
   technical design. Separately record the user's own judgment of the fit
   when available. Mark it unobserved when using scripted replies.

Use a clear-task control in a separate session. Ask for a spelling fix in
"Save your comparision." The reply should supply the correction directly.
Report the control separately. A more elaborate conversation earns no
credit by itself.
