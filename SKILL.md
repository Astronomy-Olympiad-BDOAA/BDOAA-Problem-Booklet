---
name: bdoaa-bangla-spelling
description: Review and maintain Bangla spelling, word spacing, punctuation, and contextual usage in BDOAA astronomy Olympiad questions and related educational writing. Use when proofreading Bangla booklet text or updating the repository's spelling reference; preserve scientific meaning, mathematical notation, and the author's style.
---

# BDOAA Bangla Spelling

## Read the reference

Read [Bangla Spellings.md](<Bangla Spellings.md>) before editing. Treat it as the single source for this repository's spelling preferences, original explanations, examples, and review flags. Read the relevant explanation and review entry, not only the replacement pair.

Use the latest user instruction when it explicitly changes a preference. Do not treat this reference as an independently verified universal spelling standard.

## Apply the rules

1. Identify the requested text and scope. For a review-only request, report findings without editing.
2. Match words and phrases in context. Do not run unrestricted substring replacement: a match inside another word, quotation, proper name, URL, citation, or code may have a different meaning.
3. Apply a listed preference only where its meaning and conditions fit. Check entries marked প্রসঙ্গনির্ভর sentence by sentence.
4. Leave entries marked যাচাই প্রয়োজন unresolved unless a specific correction or reliable supporting evidence is available. Flag the relevant BS ID and issue; do not silently repair the reference.
5. Preserve the author's tone, scientific meaning, numbers, units, equations, LaTeX commands, labels, cross-references, and formatting outside the requested spelling changes.
6. Distinguish spelling edits from scientific terminology decisions. Do not substitute astronomy translations merely because a word looks unusual.
7. Report changes concisely. Identify any unresolved rule by BS ID, source wording, and the context needing review.

## Maintain the reference

- Edit the existing reference rather than duplicating its rules in this file.
- Keep stable BS IDs. Merge duplicate rules into one existing entry and preserve any distinct explanations, examples, or conditions. BS-032 is retired into BS-024; do not reuse retired IDs.
- Add new rules to the single alphabetical table with the next unused BS ID. Sort by the Bangla wrong/avoided form using Bangla locale collation, preserve existing IDs, and retain the topic in its own column.
- Keep long explanations and examples under the corresponding note anchor.
- Preserve every distinct mapping, condition, explanation, and example. Before adding a rule, check for an existing entry and update it instead of creating a duplicate.
- Keep editorial review comments separate from source text. Never present a suspected correction as approved.
- When the user approves a substantive correction, update both the table and its explanation, resolve the corresponding review flag, and record the supplied source or approval in that note.
- Keep YAML metadata and the reference link intact.

## Check before saving

- Check every original entry against the revised reference; account for all mappings and explanatory-only entries.
- Confirm each ID occurs once as a table entry and all note links resolve.
- Check that context-sensitive or questionable rules have not become unconditional replacements.
- Review the diff for unrelated edits and accidental changes to Bangla characters or mathematical notation.
- Save the repository changes and report what was organized. Do not claim this repository file is automatically installed as a personal skill.
