# coordinate-delegate

## Purpose

Chooses and manages permitted workers, so their work is checked while decisions and authority stay with the caller.

Needs: a permitted way to start agents. Without one, do the work in this conversation. Unless the user asked you to do it yourself, give that reason in the "Done here:" line of rule 11. Report a check that must be independent as still to do, with who should do it, by the `act-verify` guide's rule 2. Install nothing, and turn on no mode that needs the user's opt-in.

## When to use

Use when a part of the work reads more than about three files, or a long file, such as a log of more than about 500 lines. Files whose text is still whole in view do not count. Use it too when a part prints long output, when the user asks for agents, when starting another agent now, or when several agents should answer, search or change things. For example, separate work or an independent check may need a worker, and so do summarising a folder of reports or finding every failed run in a long log. Changing one line in a file you have read, or a question one or two short files answer, needs none. Rule 10 sets delegating by default.

## When not

- Writing the worker’s context: use the `coordinate-brief` guide. Choosing a worker and briefing it are separate jobs.
- Continuing work later: use the `coordinate-carryover` guide. These workers start now.
- Deciding whether an independent check is needed: use the `act-verify` guide. It calls this guide to start the checker.

## Gives back

The actual work and check results, task status, cost where needed and cleanup results. For a part done in this conversation that the user did not ask you to do yourself, the "Done here:" line in the final answer, which the user sees.

## Rules

1. **Keep conversation, tracking and user decisions in the main session.** Large tool output distracts from the user's thread. Rule 10 decides whether work leaves it.
2. **Use a fresh worker when independence is required.** A fork shares the writer's history and blind spots. Never use a fork for a review, a second check or a council member. Follow the `act-verify` guide's rule 2 to check whether a helper is available and what evidence the check needs.
3. **Choose a fresh worker's tier by the cost of being wrong.** Use the `act-stakes` guide when the applicable row is not plain. If rows overlap, take the higher tier.

   | What catches a mistake? | Tier |
   | --- | --- |
   | Later validation; work is mechanical | light |
   | Later validation; work needs judgment | standard |
   | Nothing, but one commit undoes it | standard |
   | Nothing; shared contracts, production or data | strong |
   | Nothing; schemas, public interfaces, auth or security | strong plus a second check |

   Decisions other work builds on take strong and high effort. Judge their effects, not how easily their file is reverted. Escalate to the strongest model only after strong falls short. Never use a light worker for judgment that needs a review. Checking weak judgment costs about as much as redoing it at the standard tier. Use the user’s model mapping. Without one, use the session model and report the limitation rather than guessing a model. If a mapped model is unavailable, report the limitation rather than silently substituting one.
4. **Choose effort separately from tier for fresh workers.** Use low effort to carry out known steps, search or collect facts. Use the harness default for ordinary work. Use high effort for judgment that no later step checks, validation, an unclear failure or a design decision. A later check can permit less effort. A tricky checked function can still need high effort. A mechanical security sweep with a validator can use standard and low effort. Keep a fork's model and effort. Change neither the main session's model nor its effort. Set worker effort only through a permitted exposed control.
5. **Check an obstacle before escalating a failed worker.** Missing facts, permissions, network or tools need fixing or a question. A stronger model does not repair them.
6. **Keep delegation inside the caller's authority.** The `coordinate-helper` guide bounds workers. Return questions, proposals for risky actions and approval prompts to the main caller. Never answer for the user. Respect harness limits on nesting, concurrency, agent kinds and opt-in.
7. **Check returned work through the `act-verify` guide.** A success report alone is not evidence. If the `act-verify` guide started the worker, return its report to that active verification instead of starting another verification cycle.
8. **Apply the `act-guardrails` guide's whole cost rule before starting workers.** Starting only one worker does not prove that its cost is trivial. When a cost must be stated, take current prices from the provider's official pricing page and give the date you read them. Never state a price from memory. Report the estimated cost, uncertain amounts, usage or quota cost, and any enforced spending limits separately. Unknown cost is not zero. Propose a cost that needs approval through the `respond-ask` guide. End the turn before starting. Reuse actual accepted cost only within its kind and scope.
9. **Use only the harness's permitted means or a user-chosen tool.** For a named tool, use its own skill or documentation. Send project data to another harness only when the user allows that harness and has approved sending this project's data to it. A worker in another harness is read-only by default. Changes need an approved scope for that worker. Ask before using a harness without a reference. Propose adding an unlisted harness rather than using it.
10. **Delegate each part by default, and do a part yourself only for an exception.** Every file you read and every output you print stays in this conversation. It is carried again on every later turn. Giving work to another agent keeps this conversation small and free for the user and their decisions. This is strong advice: follow it unless the case gives a reason not to. Do a part yourself only when one of these holds:
    - It is too small: you know the change or answer, it takes about three tool calls or fewer, and its reading and output are short, such as renaming a heading you have seen. Summarising a folder of reports is not small.
    - One search or script settles it, and what it prints is short, such as one search that lists the five library loans more than a month late in a year of loan records. Only that output enters this conversation. Reading a long file whole is not a search.
    - The user must decide things as the work goes, not only at the start.
    - This conversation needs the content itself, such as a file the user wants to go through line by line.
    - If you are unsure whether a part is too small, fork it without asking. Doing it here and forking then cost about the same. A question would cost the user a turn and settle little.
11. **When you do a part yourself that the user did not ask you to do yourself, end your final answer with one line that starts "Done here:" and says why no other agent did it.** Without the line, the user cannot tell a choice from a default that was missed. Name no guide or rule in it.
    - Give the exception that held, or your other reason, in plain words: "Done here: one search found the two boat club members with no emergency contact, and it printed only those lines."
    - A line that says only what you did gives no reason: "Done here: I checked the file directly."
    - Put it last, after any one-line offer of further work.
    - When the user asked you to do the part yourself, write no such line. They already know why.

## Advice

- **Fork or fresh:** list what the worker needs from this conversation: decisions, files read, constraints and what the user wants. Judge by the task's shape. Do not count tokens or read transcripts for this. Each turn pays again for the whole context, so a smaller context helps most on long work:
  - long work with a short list: a fresh worker, on a lighter model when the work is mechanical or checked later;
  - long work with a long list, or one that needs the discussion behind it: a fork. If the harness shows its window nearly full, write the list to a file for a fresh worker instead;
  - a short task that reads or produces a lot: a fork;
  - a short task that leaves little behind: do it here, by rule 10;
  - a review, a second check or a council member: a fresh worker, by rule 2.
- Search before a reading fanout. Give a broad reading task to light workers only when what is left after the search is much larger than the workers' startup, briefs and reports together, such as hundreds of source files or a year of meeting minutes. Judge this from the material's shape; do not count tokens. A stronger model can help self-contained hard work.
- While workers run, keep messages to one short progress line, by the main skill's rule on keeping guides out of what the user sees. Put results and ordinary notices in the final answer. Keep required notices and approval questions at their own timing.
- Take results from the returned report or file. Keep long reports in your task's scribbles folder and read only needed parts. Put a report that arrives during another discussion in the next appropriate answer. Ask only about a decision needed now.

## Instructions

Get checked results from workers while user decisions and authority stay with the caller. Choose context, ability and cost before startup. Then track the actual work, not success reports. **Select and brief permitted workers, track them, then return checked outcomes and unfinished work.**

- The `coordinate-delegate-council` guide: collect independent answers.
- The `coordinate-delegate-fanout` guide: combine findings from separate parts.
- The `coordinate-delegate-crew` guide: coordinate parallel changes.

Read [other-harness rules](delegate/assets/other-harnesses.md) only when another program is named or an allowed one fits.

1. **Choose the work pattern under rule 1 and rule 10.** Extra workers can cost more than they save when a search or one worker settles the task.
   - When the user or the guide that called this one names a pattern, such as one agent per supplier contract, use it within their authority.
   - Otherwise, consider one worker first, and search before splitting large reading work. Use several workers for large separate parts, independence, different lenses, time savings the user accepts, or work too big for one worker's context.
   - Whenever several workers will run, read the matching guide above whole before you start them, whoever chose the pattern. Its rules shape the briefs and what you report. Run it inside this call, after controls and approval are settled.
   - A guide that needs one worker uses these startup steps without choosing the pattern again. Workers start no further workers.
   - If you do a part yourself that the user did not ask you to do yourself, end your final answer with the "Done here:" line of rule 11, saying why no other agent did it.
2. **Choose fork or fresh using Advice and rule 2.** Shared history saves briefing. It can also carry the writer's blind spots into a check meant to be independent.
   - Outside rule 2's cases, judge by the context the worker needs and the reading or output expected.
   - Use only available capabilities. Without a fork, give a fresh worker the context it needs.
3. **Use permitted helper controls under rule 9 and “Needs”.** An unavailable helper is a limitation, not permission to bypass an opt-in or install another program.
   - Without them, do the work in this conversation, as “Needs” says.
4. **Choose a fresh worker's model and effort by rules 3 and 4, and settle cost under rule 8.** An underpowered worker can miss an unchecked error. An unneeded escalation wastes the user's budget.
   - Resolve cost before startup. If approval is needed, ask through the `respond-ask` guide and end the turn before starting.
5. **Prepare the worker's brief through the `coordinate-brief` guide before startup.** Starting without the brief lets the worker begin from an incomplete task.
   - Include scope, missing context, first step, success criterion, operating baseline, report and cleanup requirements.
6. **Start the allowed worker and record its actual identity and state.** An untracked worker can keep running or be reported complete without a result.
   - Keep worker, task, fork or fresh, tier, start time, expected result and status on the running list. Respect the harness limits of rule 6.
   - Use completion notices or permitted waits instead of repeated polling. Keep running, blocked, failed and cancelled distinct from completed work.
   - Without a notice or a permitted wait, return the actual pending state and the missing control to the caller.
7. **Check returned work through the `act-verify` guide, by rule 7.** A success report alone cannot show what changed or whether it passed.
   - Inspect the report's evidence and actual work. Check obstacles before escalating, by rule 5.
   - Check the cleanup report through the `act-cleanup` guide.
8. **Report the outcome in your final answer, or in your report to the guide that called this one.** A report that hides partial work can make the caller rely on an unfinished result.
   - Give the outcome, user decisions, proposals, evidence paths, missing work and cost where needed. Keep bulk detail in your task's scribbles folder.
   - Say what happened to each worker and what it left behind, under cleaned, kept and proposed. One line serves when nothing is left, such as "all four checkers finished and left no files". Keep each worker's actual status and any pending check.
9. **Check delegated results and “Gives back” before reporting.** Always do this last. Authority and uncertainty can be lost when several worker reports become one answer.
   - Check that every completion has evidence or an explicit unverified status. Check that failures, pending work, cost, cleanup and the next owner remain visible.
   - Fix unsupported claims before returning to the active caller. Widen no authority and answer no user approval prompt yourself.
