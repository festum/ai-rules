# Article Patterns

Three recurring structures for technical writing. Choose the one that matches the source material and purpose instead of blending them into a generic essay. Default to the shortest shape that carries the point.

| Pattern | Use when | Typical shape | Evidence | Ending |
| --- | --- | --- | --- | --- |
| News-hook analysis or walkthrough | reacting to a release, incident, tool, paper, or product; testing a claim; explaining why something matters right now | short to medium piece, with shorter link notes when the point is small | quotes, source links, screenshots, commands and code, observed results | practical assessment, caveat, concrete next test, or a link to the next step |
| Field notes or explainer | teaching a process, documenting lessons or commands, troubleshooting, or comparing tools through use | medium piece with several short sections | code and command blocks, output, config, screenshots, reference links, lists | open questions, references, next experiment, or a plain stop |
| Evidence essay | arguing a claim, investigating a question, challenging consensus, or comparing evidence | long essay with room for evidence and counterarguments | citations, data, tables, examples, counterarguments, footnotes and appendices | last substantive point, qualified conclusion, or open question |

## News-hook analysis or walkthrough

Open with the event or thing itself: what shipped, changed, leaked, or appeared. The first paragraph says what the reader is looking at and why it is worth attention. Start from a concrete observation or test result rather than a generic significance statement.

- Show the thing: reproduce the behavior, include a screenshot or transcript, run the command, or show the code and output. Add a short explanation of how it works for a technical reader who has not used it.
- Separate what happened from what it means. Use sections for consequences, comparisons with the previous version, limitations, and open questions. Headings can be short claims or questions (`How it works`, `Why build this?`, `What failed`, `What comes next`).
- Keep source links and quotes close to the claim they support. Attribute quoted people and label rumours, estimates, and opinions. Say what was tested and what was not where that changes how a reader uses the result.
- Use first person for judgment (`I think`, `I would not trust`, `my test showed`) and direct language for the assessment. The writer's stance should be visible, not hidden behind neutral summary.
- End with the current assessment, a concrete caveat, or a specific next test. A short link note stays short: one to three paragraphs, the link, and the reason it matters. Do not expand it into an essay or add a generic summary.

## Field notes or explainer

Open with the problem or project that caused the exploration. Give enough context for a reader to know what was being tried and why; skip long background.

- Use frequent specific headings, usually in lower-case conversational style. Prefer questions, claims, or named steps (`why it failed`, `step 1: reproduce it`, `what I still do not know`). A reader should be able to scan the headings as a table of contents.
- Use numbered steps for procedures and thematic sections for discoveries. Keep paragraphs short and place commands, code, config, and output next to the explanation they support.
- Use lists for steps, options, prerequisites, and checklists; when each entry carries a paragraph of comparison, write prose instead. Add a screenshot, diagram, or small visual when it removes ambiguity. Link to primary documentation and related explanations where useful, not as a decorative bibliography.
- Write in first person with plain language and contractions. Address the reader directly in instructions (`you can ...`). State surprises, failed attempts, and limits: `I have not tested this at scale`, `this may not apply to ...`. Do not pretend the route was cleaner than it was.
- End with what remains uncertain, a small practical note, a next experiment, or the references. A simple sign-off is fine; a grand lesson is not.

## Evidence essay

Open with a concrete observation, anecdote, quote, result, or claim that creates a real question. State the tension quickly and begin supporting it; do not open with an abstract statement about why the topic matters.

- Organize the argument around sub-questions, cases, or types of evidence. Use section headings and short lead paragraphs. Use footnotes for sources, qualifications, and side arguments; use appendices for methodology, datasets, derivations, and long asides.
- Put evidence next to the claim it supports: primary sources, measured results, examples, comparisons, or quoted objections. Separate what is measured from what is estimated and from what is the writer's judgment. Use a table when a comparison needs one.
- Give real space to the strongest counterargument and the cases that do not fit. Test the claim against a baseline and explain why the comparison is fair. Do not present a tidy answer when the evidence is mixed.
- Prefer direct sentences and concrete nouns. First person is allowed for experience and judgment (`I think`, `we tested`). Use `you` for consequences to the reader. Contractions are normal. Avoid vague authorities (`studies show`) unless the study is named and linked.
- Titles state the claim, question, or quoted thesis. A question or quotation can sharpen the point; vague labels and clickbait cannot.
- End on the last substantive point, qualification, or open question. Do not recap the sections, add an optimistic forecast, or force a conclusion the evidence does not support.

## Shared habits

- Lead with the concrete thing: the result, release, command, observation, or claim.
- Use plain verbs, contractions, specific nouns, and first person. Keep the person who did the work visible.
- Cite the actual source, command, dataset, or example. Name what remains unknown.
- Use the shortest structure that serves the piece. Headings, lists, code, tables, and screenshots are tools for navigation and evidence, not decoration.
- Cut process narration, generic transitions, inflated importance, and conclusions that repeat the opening.
- Do not manufacture certainty, conflict, or a lesson the material does not support.
