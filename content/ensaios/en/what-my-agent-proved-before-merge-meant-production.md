---
ptSlug: o-que-o-agente-provou-antes-do-merge-virar-producao
n: 22
title: "What my agent proved before merge meant production"
excerpt: "A fuzz with 9,325 comparisons found zero differences. It only counted because the agent showed the comparison can fail. Then merge became a production deploy, and some things stayed unproven."
tags:
  - ai
  - agents
  - tools
date: Dec 10, 2026
read: 6 min
cover: /images/ensaios/prova-antes-do-merge-capa-en.png
---

9,325 comparisons between the old code and the new one. Zero differences. Then the agent shifted one score threshold by 1 and got 24.

That second number is what gives the first one any value. This issue covers what my agent proved before two merges on Saturday, December 5, 2026, and what stayed unproven.

## The risk: changing what already works

I asked an agent to add branching to the qualification quiz in one of my SaaS products. The quiz now branches by answer and by score, with up to 5 rules. The question limit went from 20 to 30. It also added a paths panel and a quiz report.

The risk was simple. Every quiz that already exists has to behave the same, and every saved run has to move to the same next step as before.

## The proof: a differential fuzz

The PR claims that every existing definition and every existing run state gives the same result in the function that computes the next step of the quiz. To prove it, the agent ran a script. It called the old function, the one on main, and the new one with the same inputs, including states with no step history, and compared the results.

That made 9,325 comparisons and 0 mismatches.

The script did not go into the repository. Only its result is in the PR body. You cannot reproduce that run.

## The negative control and the 24

A zero only counts if the comparison can see a difference. A broken comparison would also report zero. So the agent ran a control: it shifted the score threshold of the score rules by +1 and ran again. It got 24 mismatches.

That +1 was on the score threshold of the score rules. It was not the question limit, which is the one that went from 20 to 30.

Now the zero means something. The same comparison that reports 24 when the code changes reported nothing on the real code.

> An agent saying "all good" is worth nothing if nobody has seen the check fail.
>
> — this issue's thesis

## The cross review and the recorded decisions

Then Codex, from a different provider, reviewed the code. It found 7 fixes, and the agent accepted all 7. Three examples.

A new question id reused the id of a deleted question and inherited its old count. The "stopped here" count ignored runs that failed after an answer. And question ids such as constructor and __proto__ landed on the object prototype. The fix used Map and Object.hasOwn.

On the final commit, the gates ran again: 420 core tests, 1,266 server tests, 159 e2e and the full evidence check. The PR landed on main at 09:19.

The agent also recorded 10 decisions, R1 to R10. Each one comes with its cost if it is wrong.

## The turn: merge to main means production

At 10:32 I merged the next PR. Since then, every push to main runs a workflow in 3 steps.

![The flow: differential fuzz, control with score threshold +1, merge, checks, deploy and smoke test](/images/ensaios/prova-antes-do-merge-fluxo-en.png)

First the checks: frozen install, check and test, no secrets. Then the deploy: build, production database migration and both apps. Last, the smoke test. The health check returns 200, a development route returns 404, an unsigned webhook returns 401 and the links domain returns 404. Deploys queue, and none cancels one that is already running.

There is no deploy button. A merge to main, agent PRs included, becomes production, and the migration runs before the new code. That is why migrations have to stay additive. The PR listed that risk. It also listed that one workflow step would only be proven on the first real run, and that the manual release-notes steps stay manual.

The proof the agent owes me before a merge changes in kind. Before, the question was whether behavior changed. Now it is also what happens when this runs on its own in production.

## The migration worry

In CI nobody is there to answer "apply these migrations?". If the deploy tool waited for an answer, the workflow would hang.

The agent read the deploy tool's source. In a non-interactive environment or in CI, the confirmation assumes "yes". Then it ran the migrations locally with CI=true, on an empty database. All 17 migrations applied without a single question.

That shows the confirmation does not block CI. It does not show the migrations work on the production database. The run was local, on an empty database, and the PR says it was not tested against the remote database. After the merge, the workflow ran and passed, smoke test included.

At 13:01 the first product PR went through that pipeline. Its body warns: merging is a production deploy. It carried an additive migration only, with a new table and a nullable column.

For that PR the agent produced a blast radius proof. The check comes from pstack, by Lauren (poteto). A temporary script imported the send adapter from the new version and the one from main, and compared the HTTP request, the parsed result and the route. In 5 of 5 cases without the new feature, the result was identical. A control showed the new body only when the new feature is in use. That merge's deploy also finished green.

## What stayed unproven

The fuzz script is not in the PR, only its result. I say the agent ran a script, not that the proof is in the repository.

On the quiz PR, the blast radius and verification sections were written before the cross-review fix commits. Nobody redid them afterwards. The gates ran again, the sections did not. The in-app verification step was skipped on that PR, at my request.

On the deploy PR, the Codex review did not run, because its sandbox could not create user namespaces. I opened the PR without it, by my own decision. The e2e suite does not run in CI, only check and test. The in-app verification was marked not applicable, because the diff was only CI and docs. And the 17 migrations ran only locally, on an empty database. None was tested against the production database, and I am not claiming the migration was proven in production.

On the product PR, the Codex review ran by an alternative path: the diff was sent in the prompt, in read-only mode, with no commands executed. It took 2 rounds and 9 fixes, and 1 minor finding is still open. The blast radius was not re-run after those fixes. The in-app verification was skipped by the agent's call, in a session with no interaction, not mine. The new feature's real flow with the external provider is still untested. I am not saying it works in production.

## In short

The zero in 9,325 comparisons only counts because of the 24 from the control, and the +1 was on the score threshold, not the question limit. The same day, a merge to main started running checks, deploy and smoke test on its own. The 17 migrations ran only on an empty local database, and none was tested against the production database. Also unproven are the new feature's real flow with the external provider and the fuzz script, which is not in the repository.
