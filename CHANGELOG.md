# Changelog

All notable changes to skillbook, newest first. The format follows Keep a Changelog, and versions follow semantic versioning, as [MAINTAINING.md](MAINTAINING.md) says. Each entry names its set.

## [Unreleased]

## [0.4.0] - 2026-12-01

### Added

- essentials: the agent keeps its own working files, such as notes, test scripts and reports from helper agents, in a folder for the task under `.scribbles/` at the project's top folder, for example `.scribbles/2026-11-24-1530-offer-tests/`. The time in the name comes from the system clock. The folder holds its own ignore file, so nothing in it is committed, and the project's own ignore file is not edited. If you ask it to keep its workings to look at later, they stay there. Downloads, extracted archives and test copies still go in the harness's scratch folder or one system temporary folder.
- essentials: a new guide, `coordinate-helper`, holds the limits for an agent that another agent started. That agent puts every question and proposal in its report, never acts outside its working folder, and never starts another agent, even if its brief asks.
- essentials: when the agent does a part itself and you did not ask it to, its final answer ends with a line that starts "Done here:" and says why no other agent did it, such as "Done here: one search found the two boat club members with no emergency contact, and it printed only those lines." One search or script that prints a short result now counts as a reason to work alone. Before it opens files, the agent counts them and, if there are about three or fewer, checks how long each is.
- essentials: every final answer ends with one line that offers the work of a guide that could improve the result, even after a small fix. When every option named fails a limit you gave, such as three halls that all cost more than the budget, it offers new options. When you asked to compare options but not to pick, it offers a pick. When you brought a design or a plan and asked for other work, it offers a review or a search for weak points. Otherwise it offers the guide that would help most. It never ends with "Let me know if you need anything else", and it does none of the offered work until you say yes.
- essentials: when you ask why something happens, or ask the agent to fix a fault whose cause nobody has shown, it finds the cause first and shows its evidence. It then fixes at the cause. If the cause stays a guess, it asks before it changes anything.
- essentials: when the agent explains a flow with a condition, a repeat or a hand-off, it draws a small diagram in plain characters in a `text` block, such as a grant application that goes back to the applicant when a document is missing.
- essentials: before the agent chooses a form that later items will follow, such as a folder layout, a naming scheme or a template, it counts the items the form will hold, from your files, and how fast they grow. If nothing shows a count, it says so and does not guess one. A form that suits a dozen items can fail at a thousand.
- essentials: before the agent picks a tool, service or supplier that nobody named and that will stay in use, such as a mailing service for a newsletter, it surveys the options first instead of picking from memory.
- essentials: when the agent must choose between real ways to do the work and the choice is hard to change later, such as renting or buying a marquee for a yearly fete, it now compares the ways even if nobody asked for a choice. Before it hands over a plan or recommendation of its own that is hard to undo, such as a print order for a festival programme, it looks for the plan's weak points.
- essentials: a prompt you will give to another agent for a new task is now written as a brief, not as a handover note. It stands alone and holds every fact the other agent's files lack. It names no path that exists only on your computer, and it asks for the report to come back to you. A fresh agent reads it cold before the agent hands it over, or the agent says it was not checked.

### Changed

- essentials: the main skill, which every request reads, is about two fifths shorter: about 17,800 characters instead of about 28,800. It keeps the few rules every request needs and one line for each guide. Every other rule now lives in its guide. Where an agent skipped a guide when its trigger was only a fact, the line now says "Always … read", with the reason: for checking claims, asking questions, trimming or filling existing material, handing work to other agents and judging risk. The main skill also tells the agent to read it whole again if it looks cut short.
- essentials: carryover notes go in `.carryovers/` at the project's top folder, and are never committed. The folder keeps itself out of version control with its own ignore file. A place that you, the caller or the project's instruction files name still wins; a carryover folder that merely exists no longer counts as named. To resume, the agent lists the folder by its path, because search tools skip it, and takes the newest note. If the folder holds no note, it asks where the notes are. It proposes a commit only for a note in a place the project commits.
- essentials: when the agent recommends something, it tests the pick from several angles, then shows the real options with what each costs or risks, marks its pick, and says what would change it. A choice that is easy to change later, such as wording or order, and one you or the project already made get just the answer. A yes-or-no choice where neither answer loses anything gets the pick and its reason in one sentence, such as deleting the calendar entry for a cancelled meeting.
- essentials: a single small question, asked alone, is now one or two plain sentences with the question, a suggestion and its reason, such as "Shall I take the 2025 prices off the order form too? The new ones replace them all." It has no heading, no label and no list of options, when no answer to it loses anything. A round of two or more questions keeps its numbered headings and recommended answers. A parked question is listed when it becomes parked and again in the answer that finishes the work it affects, not in the answers between.
- essentials: the agent names the choices a quick result rests on, such as a tone it guessed, in one "Going with:" sentence, not a list under it. In a seven-turn session, Claude Code with Opus 5.5 and with Sonnet had often turned the line into a list, even on short answers; after the change, none did.
- repository: the project skill skillbook-guide-design now asks for a short main skill: under 20,000 characters, with one line for each guide and every other rule in its guide. The skill is not shipped in any set, so installed sets do not change.
- repository: the project skill skillbook-guide-design now asks every main skill's description to tell the agent to load the skill again for each new message, if its harness does not carry skills across turns. The skill is not shipped in any set, so installed sets do not change.

### Fixed

- essentials: on a harness that does not keep a skill from one message to the next, such as Codex, the agent now loads the main skill again for each new message. Before, Codex with GPT-6.1 Sol did so in only about half of the sessions with more than one message. In the others, the skill's rules stopped after the first message: for example, a short thank-you reply late in a session did not name the tone it chose. Claude Code keeps a loaded skill, so it does not load it again. On Codex, the second load added about 5 to 10 US cents to a seven-message session in tests.

### Known limits

- essentials: tested on small cases only, on Claude Code with Sonnet and Codex with GPT-6.1 Sol, and the short-answer cases also on Claude Code with Opus 5.5. The longest case is a session of seven turns. For several changes, the old text already passed most checks, so the gain shows as more consistent behaviour, not as new behaviour.
- essentials: on a request with narrow limits, such as fixing the headings of a camp plan, Codex with GPT-6.1 Sol often makes no closing offer. Claude Code with Sonnet may list the problems it noticed with more than one line each.
- essentials: the "Done here:" line depends on the agent reading the delegation guide, and Claude Code with Sonnet reads it in only some runs. In 4 of 18 lines, Codex with GPT-6.1 Sol said the session did not allow helper agents. That is Codex's own rule: it starts a helper only when you ask for one.
- essentials: for a request to fix a fault, Claude Code with Sonnet did not read the cause guide in small cases, though it still named the cause with evidence. Codex with GPT-6.1 Sol read it, but its answers stayed short and left out the evidence.
- essentials: the agent finds the count of items a form will hold, but does not always use it to judge the form. Claude Code with Sonnet counted past jobs and only said the method "has to cope with more", and Codex with GPT-6.1 Sol did not count the rows of a log file.
- essentials: when you leave a hard-to-change choice open, such as the fee of a new lending library, Codex with GPT-6.1 Sol still asks you with "No recommended answer" and does not read the comparison guide, although your notes give the costs.
- essentials: a diagram is drawn in only some runs. On a case that asks how library holds work, Claude Code with Sonnet drew one in 1 of 3 runs and Codex with GPT-6.1 Sol in 2 of 3.
- essentials: on a short draft late in a session, such as a thank-you reply after a rota, a web page and a newsletter, the agent does not always name the tone it chose. Claude Code with Opus 5.5 and with Sonnet sometimes name the sign-off but not the tone.
- essentials: Codex with GPT-6.1 Sol sometimes gives the skill as its reason for asking, such as "the essentials skill requires this offer". A tried wording did not stop it, so the text keeps it as a known limit.

## [0.3.1] - 2026-11-23

### Changed

- repository: the project skills that write skillbook's sets, skillbook-guide-design and skillbook-guide-write, now ask for firm wording: a rule meant without exception says "always" or "never", and a step that applies a rule keeps that rule's action and the detail it needs, instead of a bare pointer such as "by rule 1". These skills are not shipped in any set, so installed sets do not change.

## [0.3.0] - 2026-11-23

### Changed

- essentials: the main skill, which every request reads, is about a fifth shorter: about 28,800 characters instead of about 36,900, with every rule kept. Four points that the earlier cut had dropped are back: "the same step" means the same goal by the same means, for the rule to stop after about three failed attempts; the agent judges from what you have shown whether you know a word; it states your view at its strongest before it disagrees; and it reports a problem outside the task in one line, even a serious one.
- essentials: four guides are merged into their parents, so their names are gone: `understand-clarify-shallow` into `understand-clarify`, `understand-research-fact` into `understand-research`, and `act-rightsize-lean` and `act-rightsize-enrich` into `act-rightsize`. The research guide's five notes on kinds of sources are now one file. If your own instructions name one of the four guides, name its parent instead.
- essentials: the main skill and 31 of the 39 guides are worded firmer and plainer: most rules open with a short bold sentence that says what to do, then give the reason, with "always" and "never" where a rule has no exception. The other 8 guides keep their earlier wording, because the new wording did worse on tests.
- essentials: three guides are read more reliably. The plan guide is read before work with several parts, even when the work looks simple. The delegation guide is read when a part means reading more than about three files, one long file such as a long log, or long output. The frame guide is read when a request names no goal or nothing that would show a good result, such as making a club's meetings go better. In tests, each was read in runs where it had not been before.

### Fixed

- essentials: two guides pointed to the wrong step of the main skill: the explain guide's note on explaining a new topic, and the research source notes' rule on keeping code probes temporary. They now point to the steps that hold those rules.

### Known limits

- essentials: tested on small cases only, on Claude Code with Sonnet and Codex with GPT-6.1 Sol. Rewording whole guides in the firm style showed no overall gain, so a guide kept the new wording only where its answers held.
- essentials: after reading the delegation guide, agents still mostly do the work alone, and often give no reason, although the guide asks for one. On a single long file, Sonnet read the delegation guide in only 1 of 6 runs.

## [0.2.5] - 2026-11-17

### Security

- docs: the docs site is built with Astro 7.4.8, which closes two published Astro security advisories. The site was not exposed to either: it is static pages built from skillbook's own files.

## [0.2.4] - 2026-11-16

### Fixed

- essentials: in a long session, the agent again considers offering a note for the next session at a natural break, such as a finished phase. The lean main skill had dropped that route.
- essentials: for code with no matching skill in your agent's list, the agent follows your project's conventions, as before the lean main skill.
- essentials: when you ask which options exist and which to pick, the answer now ends on the recommendation, with the line on what was searched just before it. Before, it often ended on that line.

## [0.2.3] - 2026-11-11

### Fixed

- docs: the docs site's header shows skillbook's book logo beside the title, instead of the name alone.

## [0.2.2] - 2026-11-11

### Changed

- essentials: every request now reads one file of about 36,500 characters, instead of six files of about 70,000. The rules for understanding, deciding, acting and answering are in that file, and a guide is read only when an instruction in it calls for that guide. The guide map is gone, and there is no shortcut for short answers any more.
- essentials: the advice to hand work to other agents by default now lives in the `coordinate-delegate` guide, and the offer of a record when you stop lives in the `coordinate-carryover` guide. You can keep delegation as your own default in your instruction file. The guide no longer carries a price list: it takes prices from the provider's official pricing page and gives the date.

- essentials: an answer that changes nothing and makes no file, such as three questions about a lease, no longer starts a plan, however many points it covers.

### Known limits

- Tested on a few small cases only, on Claude Code with Sonnet and Codex with GPT-6.1 Sol. The answers matched the previous version's, with the same known failures: neither model hands a wide check to other agents. Sonnet's runs cost about 15 to 25% less.
- On a question that changes nothing, Codex with GPT-6.1 Sol may still read several guides it does not need, such as `coordinate-delegate`, so such answers can cost it more than before.

## [0.2.1] - 2026-11-10

### Changed

- install: the install ends with a line to paste into a new session of your agent, such as "Set up skillbook on this machine: essentials is installed in ~/.claude/skills for Claude Code and ~/.agents/skills for Codex." It names the folders the install filled, so the agent sets up the copy you have.
- docs: the README and the install page show how to install a set for one project with `--project`, next to the install lines. The install page says what changes with it: where the files go, later runs, setup, and a copy in your home beside the project's.

## [0.2.0] - 2026-11-10

### Changed

- essentials: the guide map now tells the agent when to read three guides it often skipped on small jobs. It reads `act-verify` whenever its result is built from files or figures you gave it, such as a notice made from an hours table. It reads `act-rightsize-enrich` before changing anything when you ask it to fill in what is missing from something that already exists, such as a bare README. It reads `understand-research-survey` whenever you ask which options exist and how they compare, even when every option is in your own files.
- essentials: a survey now ends with a Coverage line. It says where the agent looked, at least one kind of source it did not search, and how old its sources are, so a short list does not read as everything that exists.
- essentials: after sorting or dividing things into parts, the answer says what belongs in each part, as a rule that would place a new item. Folder names you gave are no longer a reason to leave this out.

### Known limits

- In tests, Claude Code with Sonnet now says it checked work made from your files in about half of runs, up from almost none. Most of those checks are its own reading, not a recount.
- A survey with the guide read costs about 30% more. In tests Sonnet gave the date of the notes it compared in about a third of runs.
- In tests, Codex with GPT-6.1 Sol still listed each folder by its files after a sort, without saying what belongs in it.

## [0.1.1] - 2026-11-09

### Added

- repository: a weekly health check that keeps one issue on what needs attention, the expected settings and rulesets in `.github/upkeep/`, and a spelling check.

### Changed

- docs: the README, the docs home page, the essentials page and the install page show the preview's install line in full, beside the release's.
- docs: the README's links to the documentation now open its pages on the documentation website, not the Markdown files on GitHub.

## [0.1.0] - 2026-11-09

### Added

- essentials: the first release of the base set. It guides how an agent does any piece of work: understand what you want, decide how to do it, act with care, check before claiming, and answer plainly. Five guides are read on every request, and a guide map leads to the other 51 when the work needs them.
- install: one line installs essentials for Claude Code and Codex, from `https://remziduzagac.github.io/skillbook/install-essentials.sh`. It checks every download against its checksum, never overwrites a folder it did not install, stops before replacing files you changed, and shows the installed version, the latest release and the newest preview with `--check`. `--preview` installs the newest preview instead of the latest release.
- docs: the documentation website, <https://remziduzagac.github.io/skillbook/docs/>, with installing, versions and a page for each set, built from `docs/`.
- repository: the design in `blueprint/`, the checks, the install tests, the AI test runner, previews published from the `test` branch, and the contributing, conduct, security and maintaining files.

### Known limits

- Essentials reads five guides, about 28,000 characters, on every request, so each request uses more tokens than it would without it.
- In tests, Claude Code with Sonnet often skipped checking work made from sources, such as totals, against those sources. Codex with GPT-6.1 Sol checked them.
- In tests, Codex with GPT-6.1 Sol rarely named the choices it made on its own in work with several parts. Sonnet named them.
- Setup, asking your agent to set up skillbook, has not yet been tested in a live session.
- The install script runs on Linux and macOS; on Windows, use WSL.
