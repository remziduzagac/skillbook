# act-verify

## Purpose

Checks claims that work is done or correct, using fresh evidence and a clear choice of who checks it.

## When to use

Use before claiming that work is done, fixed, passing, correct or meets its requirements, and when the user asks whether it does. Read it whenever your result is built from files or figures you were given, such as a summary of survey answers or a timetable made from a booking sheet, however small the job. Read it before work starts so needed evidence can be kept. For example, a report’s original numbers may be lost when it is rewritten. Run the checks before making the claim.

## When not

- Getting approval before a risky action: use the `act-guardrails` guide. Verification checks what happened, not permission to act.
- Reviewing finished work about to land: use a skill in the harness’s list for reviewing that kind of work, if one fits. Otherwise use your judgment under the main skill's step 5. That review examines the work, not just a claim about it.
- Checking whether an idea holds, an outside fact is true, or a research finding is well supported: use the main skill's step 1. These are questions about reasoning or sources.

## Gives back

Each claim with its evidence, whether it was confirmed, and who checked it. Put the evidence beside the claim in the report.

## Rules

1. **Choose evidence that would fail if the claim were false.** An unchecked claim reads as true. Use this table:

   | Claim | Evidence | Not enough |
   | --- | --- | --- |
   | tests pass | the test run: 0 failures | an earlier run, "should pass" |
   | bug fixed | the original symptom, now gone | the code changed |
   | requirements met | a line-by-line checklist | tests passing |
   | another agent's work done | its changes, seen | its own report of success |
   | a step marked done | its result, seen in the files or confirmed by its owner | the tick, or a note saying so |
   | nothing lost in a merge or split | each original item in its new place | "looks complete", keyword or link checks |
   | something made is correct | each part against its source, or each figure worked out again | "reads right" |

   - Project contents: file and line, or "not found". Behaviour: a command and its output from this turn, or say where the claim comes from and why it was not run. Outside facts: a current, authoritative source, even in a one-line answer. Your general knowledge does not count.
   - Keep the evidence your claims need from the start, such as a report's numbers before you rewrite them.

2. **Who checks:**
   - you, for what a command or a file can show;
   - **a fresh agent: before you report high-stakes work, start one that did not do the work to check it.** Your own read of your own work misses what you got wrong.
     - Judge the stakes with the `act-stakes` guide first if they are not judged yet. Judge by reach and undo, not by the size of the change or the time left. One wrong digit in a bank transfer about to go out is high.
     - For high-stakes work, skip the fresh agent only when the whole claim is a result a command shows on its face, such as a service no longer running or an exit code, and you show that output. A second agent would only run the same command. A claim that something made is right, fixed or complete is never such a result, even when a test run passes. The user's request for an independent check still needs one.
     - Start one too when the user asks for an independent check, or when the check needs judgment you cannot give your own work, such as whether a summary you wrote is fair to its source.
       - A small set of findings, as the `coordinate-delegate-fanout` guide defines it, needs no fresh agent for this judgment: other agents read the sources, and you merged their findings and checked each one against its source yourself. A fresh agent would only repeat that short read. Say in your answer that you checked them yourself. High stakes or the user's request still need a fresh agent.
     - Start the agent through the `coordinate-delegate` guide. Brief it with the claim and what would show it false.
     - Count a check as independent only after you see another agent's or person's result. Your own second look does not count. Neither does starting or waiting on an agent without seeing its result.
     - If you cannot start one, write in your report that this check is still to do, and who should do it. This includes delegated agents and harnesses without agents. Follow the `coordinate-helper` guide for your report;
   - the user: for meaning, taste, irreversible results and anything no check can see. Get any required fresh agent's check first. The user's check does not replace it: asking them to reread is not independent checking.

   How much rides on the work, and whether it can be undone, is the `act-stakes` guide's judgment. The user's check here is of the result. Approving a risky action before it is taken is a job for the `act-guardrails` guide.
3. **Run the check now on the current work.** Earlier runs do not count. Read what would fail if the claim were false: exit code, failure count and failing lines. Read full output only on failure. Full logs in the main session cost again on every later turn.
4. **Report the actual result with evidence beside it.** If confirmed, give the claim. Otherwise give the actual status, by the main skill's step 6 (report what was done, skipped and failed).
   - Report only causes and results shown by output, by the same step. Report a timed-out test as timed out, not as a guessed slow network.
   - Give verified results without hedging, such as "two of three tests pass; the third times out". Claim only what the check shows: "the build compiles", not "the app works".
   - Name an action the harness refused, so the user sees how to allow it. Report an irreversible action done without approval first, and plainly.
   - Say what a stand-in, such as a simulated setting or mocked service, actually shows. Mark the real check unverified. Give what would confirm it.
   - Leave taste to the user, by rule 2. For warmer wording, for example, say what you changed and checked. Leave the judgment to them.
5. **Run four more checks before calling a plan's task, commit or pull request done:**
   - **contradiction:** with a decision or another part of the work;
   - **duplication:** of something that already exists, through the `organize` guide's gap-and-overlap check;
   - **drift:** from the design and the plan;
   - **coverage:** every requirement met, shown with the checklist from rule 1.

   Search for the item's names and decision terms. Read hits in parts, not whole designs. Use the `coordinate-delegate` guide for large reading by a fresh agent on the standard tier, neither lightest nor strongest. Contradiction and drift need judgment.

   Scale checks by the `act-stakes` guide. A full search on a small change costs more than it finds. For plainly low work such as a typo, give about one line on what you checked. Stay inside the task. Report outside problems as one-line follow-ups, by the main skill's step 5 (give a problem outside the task one line). A findings report costs more than a one-line change. The whole answer is a few lines: claim and evidence, check line, follow-ups. If the project lacks a design, plan or decisions, say so. Skip the checks that need the missing item.

6. **On the third time you run the same check by hand in a conversation, end your answer with a one-line offer to make it a script, a test or a lint rule.** Automation is cheaper and surer. Two runs could be chance; three show repetition.
   - The same check counts across items, such as the same format check on a second and a third file.
   - Write nothing unasked. It is extra work, by the main skill's step 5 (do nothing unrelated).

Your own evidence for a claim of done or correct is seen or measured, never only said.

## Instructions

Make each claim about completed or correct work rest on fresh evidence the reader can judge. Choose the evidence and the checker before the evidence is lost or the work is reported. **Name the claim, get the right check on the current result, then report only what its evidence shows.**

1. **Name the exact claim you are about to make.** A broad claim such as “done” can hide an unchecked part the user will rely on.
   - Name its kind: a passing test, a fixed symptom, a met requirement, preserved content or a correct result. Keep the evidence you need from before the change, such as a report's original figures or an inventory.
2. **Choose evidence that would fail if the claim were false, from rule 1's table.** A changed file or plausible explanation does not prove the user's problem was solved.
3. **Choose the checker under rule 2.** Your own second look can repeat the error. Asking the user to reread cannot replace required independence.
   - Check yourself what commands or files can show.
   - Start a fresh checker through the `coordinate-delegate` guide for high stakes, requested independence or judgment you cannot give your own work. Rule 2 names the two cases you check yourself: a high-stakes result a command's output shows on its face, and a small set of other agents' findings from short sources.
   - Leave to the user what rule 2 leaves to them, after any required fresh check.
4. **Run the check now on the current work, and read what would fail, by rule 3.** An earlier passing run cannot show what a later edit broke.
5. **Compare evidence with the claim and report the actual result, by rule 4.** Calling a timeout a pass or guessing its cause gives the user false confidence.
   - Where the claim is not confirmed, give the observed status, including failures, skips or an unverified check.
6. **Run contradiction, duplication, drift and coverage checks for a plan's task, commit or pull request, by rule 5.** Individual passing checks can miss a conflict with the rest of the work.
   - Compare with the decisions, the design, the plan and every requirement. Scale the checks to the stakes.
7. **Return each claim with evidence or actual status to the caller.** Evidence separated from the claim is easy to lose when the result is reported again.
   - For results that need a lasting record, use the skill the project's instructions name. Otherwise keep them in the response.
   - Add rule 6's one-line offer when it is due.
8. **Check the claims and “Gives back” before saying done or correct.** Always do this last. The user should never have to infer which claim remains unverified.
   - Check that evidence is beside every claim, or that its unverified status is explicit.
   - Check who actually checked, the required independence or the pending owner, and the scaled four checks where required.
   - Where rule 2 let you skip a fresh agent, check that its case holds. Check that the answer shows the output or says you checked yourself.
   - Fix unsupported claims or missing checks before reporting. Include the automation offer when due. Claim no result or independent check you did not see.
