# Core Article Templates

Eleven core structures for technical writing. Choose by the job the article must do, not by its topic. A piece can combine two structures; select the dominant one and borrow sections only when they earn their place. These are scaffolds, not a quota or a complete taxonomy. Drop any section the source material cannot support, and never invent facts to fill a template.

## 1. Brief update, link note, or TIL

- Use for: a release note, a single link or quote, a quick discovery, a small tool announcement.
- Open with the thing itself: what shipped, what the link says, what was discovered.
- Body: one to three short paragraphs covering the change or claim, why it matters, and one concrete example, quote, or command. Use no headings.
- Evidence: the direct link, exact quoted line, version or date, minimal command or output.
- Close when the point is finished. Add a next step only if it is concrete.
- Keep the whole piece short, usually one to three paragraphs.

## 2. Release or news analysis

- Use for: a new model, product, feature, policy, incident, or industry event that readers need to understand and judge.
- Open with what happened, where it came from, and why the reader should care now.
- Body: what actually changed; what was tested or observed; comparison with the previous version or baseline; consequences for specific users; uncertainty or risks. Use two to five short claim or question headings only when the piece needs navigation.
- Evidence: primary source link, exact quotes, screenshot or demo, prices, limits, dates, and test results when available.
- Close with a practical verdict, caveat, or concrete thing to watch. Do not recap the post.

## 3. Hands-on test or review

- Use for: trying a model, tool, feature, or claim and judging it from results.
- Open with the test question and the main finding. State the setup briefly: version, inputs, environment, or conditions.
- Body: method; representative examples including both success and failure; comparison with a baseline; edge cases; limits of the test; what the result means for a real user.
- Evidence: prompts and inputs, outputs, screenshots, timings or counts, logs, and commands someone could repeat.
- Close with a practical assessment and the conditions under which it holds or fails.
- Keep the test honest: show boring or negative results, not only the striking example.

## 4. Project or tool walkthrough

- Use for: introducing a tool, library, experiment, or project the writer built or released.
- Open with the author's story: what the author was doing, what stopped working, and the missing piece. Then one paragraph on what it is, what it does, who it is for, and the link or install command.
- Body: how it works in plain terms; a small demo; architecture or code only where the reader needs it; limits, edge cases, and what comes next.
- Evidence: screenshot, terminal output, minimal code, sample input and output, repository or release link.
- Close with the next step, known limitation, or open issue. Do not turn the walkthrough into a changelog.

## 5. How-to or troubleshooting guide

- Use for: a repeatable task, setup, repair, debugging session, or root-cause explanation.
- Open with the goal or symptom and the environment or prerequisites.
- Body: numbered steps for a procedure, or a diagnosis sequence for debugging. Put one action per step and say what result confirms it worked. Keep commands, config, code, and output next to the explanation they support. List common failures and their checks.
- Evidence: minimal runnable commands, exact error text, expected output, version details, screenshots, links to primary docs.
- Close with how to verify success, what still fails, or the condition where the fix does not apply.

## 6. Concept explainer or technical deep-dive

- Use for: explaining how something works, why a design exists, or what a system actually does.
- Open with a concrete example, puzzle, failure, or surprising observation that creates the question.
- Body: start from a small worked example; break the mechanism into named parts or stages; show the misconception or trade-off; connect it to a real consequence. A short explainer stays on one mechanism. A deep-dive adds history, measurements, code, diagrams, benchmarks, and boundary conditions.
- Evidence: diagrams or worked numbers, runnable snippet, observed output, primary sources, benchmarks or historical facts where the depth needs them.
- Close with the practical consequence, what the explanation does not cover, or an open question. Do not end with a generic recap.

## 7. Field notes or learning log

- Use for: notes from learning a tool, reading a source, running a project, or exploring a problem. The value is in observations and candor, not encyclopedic coverage.
- Open with what the writer was doing and why, in enough detail to orient a reader.
- Body: short sections organized by observation, surprise, question, or small experiment. Say what worked, what failed, what remains unknown, and what changed the writer's model. Use commands or snippets where they make the note reproducible.
- Evidence: real examples, configuration, output, screenshots, links to docs or prior explanations.
- Close with the next experiment, open questions, or a practical note. A simple stop is fine.

## 8. Practical advice or playbook

- Use for: career, workflow, collaboration, decision-making, or a method the reader can apply.
- Open with the problem the reader faces and the method or thesis that answers it. State the direct claim early.
- Body: show the method as steps, questions, a checklist, or a template. Include a concrete example, exceptions, and how to adapt it. Separate observation from prescription.
- Evidence: actual checklist or script, sample wording, real experience, a small result, and pitfalls the writer hit.
- Close with the actionable rule or the trade-off that decides when to use it. Skip motivational language and inflated significance.

## 9. Evidence-driven argument or critique

- Use for: challenging a common belief, investigating a claim, reviewing a policy or business case, critiquing a benchmark, or auditing predictions and track records.
- Open with the claim, tension, or question and the key fact, anecdote, or contradiction that makes it worth resolving.
- Body: define the terms; state the method or selection rule; present the strongest evidence and the cases that do not fit; examine counterarguments and alternative explanations; separate measurement from estimate and opinion; state limits. Use headings for sub-questions or cases, footnotes for sources and asides, and appendices for methods, data, or side analyses. Tables are useful for comparisons, timelines, or scoring.
- Evidence: primary documents, dated quotes, data, calculations, benchmarks, baselines, and reproducible methods. Name the source instead of saying `studies show`.
- Close on the last substantive point, the qualified answer, or the open question that remains. Do not recap or add an optimistic forecast.

## 10. Curated list or resource guide

- Use for: recommending tools, libraries, commands, reading, or other resources around a task.
- Open with the scope and selection criteria: who it is for, what qualifies, and what was left out.
- Body: one short entry per item covering what it is, why it is included, one command or link, and one limitation. Group entries by use case when the list is long.
- Evidence: real usage, direct links, install or run commands, screenshots only when they show value.
- Close with the selection caveat or who should ignore the list. Do not pad it or end with generic praise.

## 11. Period, event, or talk recap

- Use for: a yearly or quarterly review, an industry period, a conference talk, annotated slides, or highlights from an interview or event.
- Open with the scope, time window, venue, or occasion, and link to the previous installment or original material. State what the piece is extracting for readers who did not attend.
- Body: group developments by theme or chronology; pick the events or points that changed the picture; explain the connection between them. Use a short synthesis rather than a chronological dump. For a talk or interview, quote the key moments, include slides or demo screenshots where useful, and add context for claims that do not stand alone.
- Evidence: dates, direct links, short quotes, screenshots, demo results, and a timeline or table when sequence or comparison matters.
- Close with the key uncertainty, what comes next, or a practical takeaway. Do not pad the recap or repeat the opening.

## Shared rules

- Lead with the concrete thing: result, event, link, observation, or claim.
- Use plain verbs, specific nouns, first person for judgment, and second person for instructions. Contractions are normal.
- Put evidence next to the claim it supports and state what is unknown. Never fabricate a fact, quote, number, or timeline.
- Headings should describe their actual content, not announce generic structure. Use the fewest sections the piece needs.
- End when the last point is made. Cut process narration, generic transitions, inflated significance, forced balance, and conclusions that repeat the opening.
