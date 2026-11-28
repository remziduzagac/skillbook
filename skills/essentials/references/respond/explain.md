# respond-explain

## Purpose

Clears up something the agent itself said that did not land.

## When to use

Use when the user did not follow something you said, such as “I don’t follow” or “what do you mean?”.

## When not

- Explaining a new topic, such as a function or concept: answer it by the main skill's steps 1 and 6. This guide revisits something you already said.
- A document for readers: use a skill in the harness’s list for writing that kind of document, if one fits. Otherwise use your judgment under the main skill's step 5. It needs writing for that audience.
- A request may need this explanation and one of those other results. Use both for their own parts.

## Gives back

The earlier point, explained again to the user from the main idea to its details, with every reference in words.

## Instructions

Make an earlier point clear where the user did not follow it. Start from the main idea and add only the detail needed for that point. **Explain the missed point in plain words, resolve its references, then stop once it is clear.**

1. **Explain with the point first, by the main skill's step 6, in one plain sentence.** Repeating the same wording can leave the user with the same gap.
   - Give context and basis as needed. Use an example for a general idea the user has not seen applied; omit one for a concrete file or failed step already in front of them.
2. **Name things in words the reader can resolve.** A bare decision number or unfamiliar term sends the user to another lookup before they can follow the explanation. Keep paths, commands and names the reader knows. Give anything else, such as an ID, a code or a new abbreviation, its meaning first: "the bug where logins time out (ticket 4512)", never "4512" alone. When unsure whether the user knows a word, judge from what they have shown, and explain it.
   - Keep references they can resolve now. Put an unfamiliar term or reference into words where it is used.
3. **Stop when the point is made.** Extra explanation can bury the answer the user needed.
   - Add no closing offer to explain more. Let the user's next message show whether it landed.
4. **Go one level deeper on the requested piece if asked again.** Expanding the whole topic can miss the specific gap the user identified.
   - Follow the piece they name or quote. A bare “explain more” means the point just made.
5. **Check the explanation and “Gives back” before returning.** Always do this last. The user should not need another reference explained just to understand this explanation.
   - Check every term and reference is already known or explained, and every part serves the missed point. Fix unclear terms and remove extras before returning.
