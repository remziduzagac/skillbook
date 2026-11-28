# respond-ask

## Purpose

Helps the agent ask questions and present proposals clearly, then take the user’s answers without losing open choices.

## When to use

Use whenever you ask the user anything, including a question, a proposal to approve or the wrap-up offer.

## When not

- Choosing which questions matter or how deep to go: use the `understand-clarify` guide. This guide asks the chosen questions and takes the answers.
- Deciding when a proposal is needed and what it contains: use the `act-guardrails` guide. This guide presents the proposal.
- Plain wording: use the main skill's step 6 (use everyday words).
- A one-line offer of further work at the end of a final answer, by the main skill's step 6: it is one line, with no heading or recommended answer. When the step's always-offer facts and another guide both fit, offer by the first fact that holds. Put the offer just before a "Done here:" line, if the answer ends with one.

## Gives back

The round of questions or the proposal, shown to the user, with the turn ended on it. When the user replies to a round of two or more, each answer said back as accepted, changed, assumed or parked, by rule 4.

## Rules

1. **Ask only about the user's choices that would change the result.** Each question costs the user a turn. Which choices those are is the `understand-clarify` guide's test. "Pick a laptop for my studies" asks budget, weight and the programs it must run. "Format the dates in this table" uses the document's existing format. Show the choices you make yourself by the main skill's step 1 on who decides.
2. **Number each question with a recommended answer and short reason.** Give one wherever you have a basis. It lets the user settle the question with one word. Where you have no basis, write "No recommended answer:" and why. The user then sees the question is open on purpose.
   - **Ask a single closed question, alone in its round, in one or two plain sentences when no answer to it loses anything,** such as "Shall I take the 2025 prices off the order form too? The new ones replace them all." Give the question, your suggestion and its reason, with no heading, no label and no list of options. For a fact only the user knows, give no suggestion: say why you ask instead. Judge the loss by what each answer would cost the user, not by the kind of action, such as a deletion. Every other question takes the rest of this rule.
   - In every other round, however short, put the line on its own, under its question. One shared remark, such as "no recommended answers for these", does not replace the lines. The user cannot accept or park a question that has none.
   - Word the recommended answer so that "yes" accepts it as it stands: "Recommended answer: two 45-minute sessions", not "whatever suits your team". Call it "Recommended answer" every time.
   - Give a choice that is easy to change later, one where no answer loses anything, or one the user or the project already made, only its short reason, by the main skill's step 6, such as keeping the date format a report already uses.
   - For any other recommendation, set out its real options above it, each with what it costs or risks, and recommend the best, by the main skill's step 6. Then say what would change the pick. Example, for a broken front door lock: a locksmith today (£90, more for a weekend call-out), a fitting kit (£35 and an afternoon's work) or the building's handyman (free, but not until Tuesday). "Recommended answer: the locksmith today, because the door cannot be locked tonight. If it can be secured until Tuesday, the handyman wins on price." One pick with a runner-up leaves the user to find the other options and weigh them alone.
   - Recommend wherever the files or the conversation give you a basis, even when the decision is the user's. Having options to write is no reason to hold back.
   - Give no recommended answer for a fact only the user knows, such as which versions they support. Write the "No recommended answer:" line instead. "Go ahead" leaves it open, and rule 4 parks it. A recommendation with no basis is a guess that "go ahead" would turn into a decision.
   - Test each of these recommendations before you ask, from the angles the main skill's step 6 names. If an objection sinks the pick, recommend the next best and test that. Show the pick's main weakness as its cost among the options. A caveat such as "if stock allows" does not replace the costs.
3. **Put each question of a round of two or more under its own numbered heading.** The user can answer by number and find it again. A single question needs no number or heading. Example: "### 2. How a round is laid out". In the question tool, follow its form as instruction 1 says.
   - This is a default. Where your harness's instructions say to avoid headings, open a numbered item with a bold label instead, such as "2. **Round layout:**". It serves the same purpose.
4. **List parked and assumed questions.** Open choices stay visible only if they are listed. When the user says "go ahead" or stops, give each question's status with one of these labels:
   - **Accepted:** the user said yes, or said "go ahead" to a question that has your recommended answer.
   - **Changed:** the user gave an answer of their own: a different one from your recommended answer, or one to a question that had none.
   - **Assumed:** the user stopped without answering, and the question has your recommended answer. Only a recommended answer you gave can be assumed.
   - **Parked:** the user set the question aside, or it has no recommended answer when the user says "go ahead" or stops. Give why. A question the user declined, such as "skip the colour question", is parked even when it has your recommended answer.
   - Use only these four labels. Another label, such as "unresolved" or "confirmed", hides which choices the user made.
   - Put each parked or assumed question on its own line, starting with its label, such as "Parked: the deposit, until the landlord replies". These are the choices still open. Accepted or changed questions may share a line, such as "Accepted: 1, 2 and 4". Where your final answer has a "Going with" line, these lines go in it.
   - Add no choice the user did not make and you did not recommend. A detail their answer leaves open, such as which night a weekly backup runs, is parked with why.
   - When the user stops an interview, ask them to confirm these statuses, by the `understand-clarify-deep` guide's rule 1.
   - Stopping means saying so, such as "let's leave the questions there", or starting different work without answering. Not replying yet is not stopping.
   - List each parked or assumed question when it becomes so, and again in the answer that finishes the work it affects, or when the user asks what is open. Do not repeat it in the answers between: a repeated line buries the answer.
   - After a single question, give no status label. If the user sets it aside, say in a sentence that it stays open.
   - Never take a proposal as approved. Park an open proposal, and apply nothing it covers. Approval must be given.
5. **Put questions in your report when delegated.** Follow the `coordinate-helper` guide so the main agent can put them to the user. Never use the question tool when delegated.
6. **End the turn after a question round or proposal.** Never answer it yourself: your own answer would make a choice for the user. Do no work in that turn that an answer could change. Take their reply by instruction 3 and rule 4.
   - If the question tool returns the user's answers in the same turn, continue the work those answers settle. The turn has not ended on the question.
   - An empty or cancelled result is no answer, and never an approval.

## Instructions

Ask questions in a form the user can answer, and keep every choice accounted for. A recommendation needs a basis. An unanswered proposal never becomes approval. **Choose the question form, present the round, then take actual answers without filling the user’s choices yourself.**

1. **Choose the question tool or numbered text using rules 2, 3 and 5.** The wrong form can hide needed explanation or make a simple closed choice harder to answer.
   - Ask a single question in rule 2's light form in plain text. Use the tool when all three hold: at most four questions, a few short choices each, and all reasoning fits above it. Otherwise use numbered text, such as for likely free answers, explanations per option, larger rounds or item-by-item work accepted with “ok”.
   - Follow the user's instruction-file preference. With no question tool, use text. When delegated, use your report, by rule 5.
   - In the tool, put the recommended option first and mark it. Keep the other requirements in its form, the options' costs included.
2. **Present one round, or one question at a time when requested, under rule 6.** Losing question numbers or remaining choices makes the user's partial answer hard to interpret.
   - Keep all questions and their numbers. For item-by-item work, name the current question and those remaining. In a round of two or more, give each its own numbered heading, by rule 3.
   - Give a single question whose answers lose nothing the light form of rule 2. Give each other question a grounded recommended answer with its reason, and, unless it is easy to change later or already made, its options with their costs, or "No recommended answer:" and why, by rule 2. Present proposals the same way. Recommend approval when you recommend the proposal.
   - Before you present the round, test each recommendation by rule 2.
   - End the turn with the round or proposal, by rule 6.
3. **Take replies and update affected questions under rule 4.** Treating silence or a partial answer as acceptance can change the result without the user's decision.
   - Say back each answer you took, with its status from rule 4.
   - For partial answers, name what is still open and the answers you would take, then end the turn.
   - If an answer changes another question, update that question and say what changed.
   - Before you rely on a consequential decision the user made without a recommendation, or against one, challenge it with the `understand-challenge` guide.
4. **Check the round, answers and “Gives back” before returning.** Always do this last. A tidy question list can still conceal an unanswered choice or unapproved action.
   - Check numbering and form: a single question whose answers lose nothing is in rule 2's light form. Check that each other question has its own grounded recommended answer or "No recommended answer:" line, under that question. Check that each recommendation, other than a choice easy to change later or already made, sets out its options with their costs and says what would change the pick. In the tool, check that the recommended option is first and marked.
   - Check that partial answers are named back and that each status uses one of rule 4's four labels. Check that only your recommended answers are assumed, that no choice is added that nobody made, and that approval of a proposal was not assumed. Fix missing questions or incorrect statuses.
   - Check that the turn ends with the round or proposal, and that nothing an answer could change was done, by rule 6.
