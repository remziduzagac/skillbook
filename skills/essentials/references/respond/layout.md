# respond-layout

## Purpose

Lays out responses and Markdown so readers can find, read and copy each part.

## When to use

Use before you write or change a Markdown file, and when the user asks a layout question. This includes files, pull-request or issue text, and briefs. Example: “use headings, not bold lines”.

## When not

The main skill's step 6 holds the layout lines every answer needs, and these rules go further. For the parts layout does not cover, use what each line below names.

- Wording, order or length, such as “make this reply shorter”: use the main skill's step 6. Layout handles the written structure.
- A question round: use the `respond-ask` guide for question numbering and answers.
- Markdown file conventions and linting: use a skill in the harness’s list for that work, if one fits. Otherwise run the project’s linter, if any, as the final step of Instructions says. File rules go beyond response layout.
- Commit messages and code comments: follow project conventions. They are not Markdown response sections.

## Gives back

The response or Markdown material, laid out for its reader.

## Rules

To match the destination, follow the main skill's rule on taking instructions only from the user, the loaded instruction files and the skill, which sets which instruction wins:

- In a markdown file, the project's lint configuration wins over these rules, the prose rule included.
- The user's instruction in the conversation wins over both.
- The lists, heading levels and widths below are defaults. They give way to where the output goes, such as a message that does not render markdown or a narrow window, and to the user's preferences.

1. **Give headings to two or more sections readers may seek or jump to.** Bold lines cannot be navigated or linked to. One short point needs none. Keep heading levels in order. Name each section in a few words. For question rounds, follow the `respond-ask` guide.
2. **Bold is for a label or a key phrase inside a section.** A section's title is a heading, by rule 1.
3. **Keep tables to short values, in rows within 120 characters.** Wider rows wrap into noise in a terminal. Example: three options with two short attributes. Turn wide content into a list with sub-items. Follow the strong advice below on whether to use a table.
4. **Write one line per paragraph or list item.** Do not wrap prose by hand.
   - In a response, never wrap it. The harness wraps prose to its window, and unwrapped text copies and pastes cleanly.
   - In a file, don't wrap it unless the project's own rules say otherwise.
5. **Number items readers will refer to by position.** Numbers let the user answer or point to an item. Examples: ordered steps or questions answered by number. Use bullets for loose points.
   - With two numbered lists in view, name the list whenever you refer to an item, such as "question 2" or "step 2", never a bare "2".
6. **Fence blocks the reader copies or reads together, and name their language.** These render, highlight and copy cleanly. Examples: a command, multiline code or a diagram (`text`). Put names within sentences in inline backticks: files, commands or identifiers.
7. **Give text for pasting or sending whole and on its own.** Use the destination's form. Put any note, such as a choice or assumption, after it in a line or two. Keep notes outside the text, so it copies in one piece.
8. **Draw a small text diagram when you explain how something moves or changes and a step depends on a condition, repeats, or passes between people or parts, or when parts connect in ways a list cannot show.** A list hides branches and links, and the user then rebuilds the picture alone. Example: a grant application that goes back to the applicant when a document is missing, and on to the panel when it is complete. Draw it in ASCII characters, such as `-->`, `|` and `+`, in a `text` fence within 120 characters. Label boxes and arrows with words the user knows, and say in a sentence before it what it shows. A straight run of steps stays a numbered list, by rule 5.

## Advice

The next two items are **strong advice** to fit the reader and medium. Follow them unless the case gives a reason not to. Say when you depart from them:

- **Lists over tables:** use a list by default. Use a table only for short values compared across items, because a list holds any length and reads well in a terminal.
- **Keep code lines and headings within 120 characters,** because a renderer cannot reflow them. In a project whose linter enforces this, it is a rule there.

- Stop nesting at about two levels of sub-items, because deeper levels lose the reader and render badly in a terminal. Turn deeper detail into a new section.
- Start a response's sections at `##`.

## Instructions

Make each part easy for its reader to find, read and copy. Match the destination and the user’s preferences, so structure helps rather than adds noise. **Apply the layout rules to the destination, then check the whole response or Markdown before returning it.**

1. **Check the output against “Gives back” and all eight layout rules.** Always do this last. A sound answer can still be hard to use if its sections cannot be found or its text cannot be copied cleanly.
   - Follow the destination and the user's preferences, by the opening Rules. Check headings and bold by rules 1 and 2, one line per paragraph or item by rule 4, and numbers, fences, pasted text and diagrams by rules 5 to 8.
   - Check tables by rule 3 and the Advice. Count the characters of the longest table row. If it passes the width that applies, such as 120, turn the table into a list. Rows look shorter than they are.
   - Check heading order, code-line width and nesting against the medium and Advice. Say when you depart from strong advice.
   - For files, use a fitting skill in the harness's list for Markdown conventions and linting. Otherwise run the project's linter, if it has one, through the `act-verify` guide. Fix layout or lint failures before returning. The wording check stays with the main skill's step 6.
