# AI Writing Patterns

Checklist of known AI writing tells. Use it during review and rewriting.

Apply checks unevenly, since uniform edits are themselves a tell. Word swaps are low-ceiling hygiene; structural, discourse, and section-level variation matter more. Preserve every claim, name, number, date, quote, hedge, and position from the source, and invent no specifics. If a missing fact is needed, leave an explicit placeholder.

## 1. Banned vocabulary

Words that appear at abnormal rates in model output compared with human writing. Avoid them or replace them with simpler alternatives.

### Tier 1: strongest signals

| AI word | Human alternative |
| --- | --- |
| delve | dig into, look at, explore |
| tapestry | mix, combination |
| landscape | space, world, field |
| pivotal | important, key, big |
| underscore | show, highlight |
| testament | proof, sign, evidence |
| intricate, intricacies | complicated, detailed, tricky |
| meticulous, meticulously | careful, thorough |
| nuanced | subtle, complex |
| multifaceted | complex, many-sided |
| embark | start, begin |
| spearhead | lead, drive |
| bolster, bolstered | support, strengthen |
| garner | get, earn, attract |
| interplay | relationship, interaction |
| realm | area, space, world |
| labyrinth | maze, mess |
| symphony | mix, blend |

### Tier 2: moderate signals

Humans use these words, but models overuse them heavily.

| AI word | Human alternative |
| --- | --- |
| crucial | important, key |
| vibrant | lively, active |
| foster | encourage, support, grow |
| enhance | improve, boost |
| leverage | use, take advantage of |
| navigate | deal with, handle, figure out |
| resonate | connect, hit home, land |
| illuminate | clarify, show, explain |
| showcase | show, display |
| enduring | lasting, long-term |
| robust | strong, solid |
| holistic | complete, whole, full-picture |
| comprehensive | full, complete, thorough |
| innovative | new, creative, fresh |
| dynamic | active, changing, fluid |
| seamless, seamlessly | smooth, easy, without friction |
| cutting-edge | latest, newest, advanced |
| game-changer | big deal, breakthrough |

### Tier 3: transition words

Fine alone, but models cluster them unnaturally.

| AI transition | Human alternative |
| --- | --- |
| Furthermore | Also, And, Plus |
| Moreover | On top of that, And |
| Additionally | Also, And |
| Consequently | So, Because of this |
| Nevertheless | Still, But, Even so |
| Subsequently | Then, After that, Later |
| Notably | Worth mentioning |
| Indeed | Delete it when it adds nothing |
| Nonetheless | But, Still |
| Hence | So |
| Thus | So |
| In conclusion | Conclude without announcing it |
| In summary | Summarize without announcing it |
| It's worth noting that | Delete it and state the thing |
| It's important to understand that | Delete it and state the thing |

## 2. Banned structural patterns

These sentence and paragraph shapes are stronger AI tells than vocabulary.

### Parallel negation ("Not X, but Y")

AI patterns: "Not because my standards dropped — but because I realized..."; two-sentence copula flips ("It isn't a tool. It's a partner."); graded contrasts ("less about speed, more about trust"); staccato negation runs ("Not a bug. Not a feature. A design flaw."); and `Not...but` fragments.

Why it is a tell: Models state a positive claim by first knocking down an alternative. One real contrast or scope correction can be ordinary; two or more across a piece is the reflex.

Fix: State the positive claim once. Keep factual contrasts such as "Used p95, not p99" or "Not all agreed, but most did."

### Tricolon (rule of three)

AI pattern: "...research, collaboration, and problem-solving" or "vibrant, dynamic, and innovative."

Why it is a tell: Models default to groups of three adjectives, nouns, or phrases to sound comprehensive. Humans rarely write this way outside speeches.

Fix: Keep the one or two items that matter, or change the sentence structure. For a real list, keep the source's count, embed it in prose where it reads as one point, and rank items only when the source ranks them.

### Em dash overuse

AI pattern: "The manager — who had been struggling — decided to act."

Why it is a tell: Models use em dashes where humans would use commas, parentheses, or two sentences.

Fix: Use commas, periods, or parentheses. Do not use em dashes.

### Rhetorical question with immediate answer

AI pattern: "What does this mean? It means that..."

Why it is a tell: Models use this as a transition device constantly.

Fix: Make the point directly. Ordinary questions in flowing prose are fine.

### Withheld-insight teasers and frame openers

AI patterns: "Here's the kicker.", "Here's the part most people miss.", "What nobody tells you is...", "When it comes to X...", "In a world where...", "Imagine a world where...", "That's where X comes in", and "plays a pivotal role in".

Why it is a tell: These set up a reveal or topic instead of stating the point. "Pivotal role" pads a plain verb.

Fix: Drop the setup and state the insight or action. "Monitoring catches problems early" replaces "Monitoring plays a pivotal role in catching problems." Leave casual "Here's the thing" alone when the source used it.

### "Let's dive in"

AI pattern: "Let's dive in", "Let's unpack this", or "Let's break this down".

Why it is a tell: Almost never appears in natural prose. It follows a podcast or video intro structure.

Fix: Start explaining.

### Neat paragraph endings and self-satisfied closers

AI pattern: Every paragraph ends with a tidy conclusion, maxim, or self-satisfied aphorism that adds no fact ("The data set is public; the reading of it is mine.").

Why it is a tell: Models wrap every thought in a bow and substitute a flourish for a last real point.

Fix: Let some paragraphs end without a landing. Delete the flourish and end on the last concrete fact. Keep at most one aphorism or paradox construction per piece, and only where it does analytical work.

### Mirror structure (A/B parallelism)

AI pattern: "A hands-on manager isn't micromanaging — they're firefighting. A distant manager isn't disengaged — they're trusting."

Why it is a tell: Perfect structural symmetry in consecutive sentences is a model favorite.

Fix: Break the symmetry. Give the second example a different structure.

### Colon or question-mark reveals

AI patterns: "The result: a complete disaster.", "The outcome? Four managers agreed.", or noun-fragment setups such as "The best part? It's free."

Why it is a tell: Models use dramatic colon or question-mark reveals.

Fix: Weave the point into a normal sentence.

### Inflation of importance

AI pattern: "This represents a pivotal moment in..." or "This is a testament to..."

Why it is a tell: Models puff up significance instead of stating facts.

Fix: State facts and let the reader decide whether they matter.

### Nominalization and weak verbs

- Unpack "the [noun] of [noun]" into a verb with a real subject. Two such phrases in one sentence or three nominalizations in two sentences is a strong tell.
- Replace auxiliary verb chains with the direct verb: "is able to process" becomes "processes"; "has been shown to improve" becomes "improves".
- Do not replace a plain "is/are/was" with serves as, stands as, represents, marks, or embodies. Use the plain copula unless "is" would not do the same work; keep genuine uses such as "she serves as chair".

### Abstract nouns and absent agents

- Replace abstract containers such as framework, methodology, ecosystem, stakeholders, factors, challenges, and resources with the concrete thing, person, or action.
- Give actions a real person or concrete thing as subject. Avoid abstract subjects that carry meaning ("the layout carries the argument") and time nouns that act ("busy season eats the Fridays"). Keep literal uses and genuine domain terms such as "race condition".
- Keep related words close. If subject and verb are separated by eight or more words of modifiers, move the modifiers or restructure.

### Frame and sentence shapes

- Cut performative framing such as meta labels ("In brief", "The short version") and appended significance labels ("Method, and why this one"). In non-writer-tone prose, cut meta-commentary about the piece ("my take", "as I see it"); keep first-person positions and `I think` where the source or writer tone requires them.
- Cut false-candour openers ("Honestly?", "Frankly?") and appended candour ("It shipped late, and I won't pretend otherwise"). State the claim. A sentence such as "I won't pretend I understand the tax code" that qualifies a claim stays.
- Restructure `That the system performed well is noteworthy` as a direct statement. Delete trailing `-ing` clauses that add no fact ("...underscoring its importance") and verbless past-participle fragments ("The board, rebuilt.").
- Cut a `, so` tail that only pitches a benefit ("Quip updates itself, so a fix reaches people within a day"). Keep causal `so` when the reader needs it to follow the argument.

### Word-choice quirks

- Cut the `quiet` collocation where it dresses up abstractions: "quiet confidence", "quiet rebellion", "quietly reshaping". Keep literal quiet.
- Watch reality-insistence words: real, actual, genuine, truly, authentic, and their variants. More than one occurrence across a piece reads as self-certification. Replace them with the specific fact.

### Discourse and repeated shapes

Apply these to articles and prose documents, not chat replies; replies keep the one-sentence reply shape with no `because` or mechanism clause.

- Let each section read the way its job needs: introductions lighter, technical cores denser, instructions short. Do not repeat the same closer, contrast, or transition in every section. Add variation for function, not for show.
- Do not stack three or more sentences on the same opening word or contrast shape unless the repetition escalates and earns itself. Let paragraphs start fresh or on an example.
- Prefer subordination where a clause is causal, temporal, conditional, or concessive (because, when, if, although). Break runs of three coordinated clauses; keep ordinary `and` and `but`.
- Cut over-explicit links such as "This enables..." chained across sentences and "As mentioned above" where the reader can follow without it. A reference document may need a real back-pointer.
- Use the same noun for the same thing. Do not rotate synonyms to avoid repetition.
- Give more space to what matters and leave weaker points brief. Keep caveats, partly fitting examples, and open questions the source has; do not sand them away or add friction the source lacks.

## 3. Tone and voice tells

### Too balanced or too fair

Model text gives equal weight to all perspectives and reaches for the balancing hedge ("While X has benefits, it also carries risks"). State strong positions at the strength the source gives. When a trade-off is real, name the cost and who bears it; when it is not, pick a claim.

### No imperfections

Human writing has half-finished thoughts, uneven transitions, sentence-initial And or But, and occasional fragments. Keep these traces when the source has them; do not plant self-corrections or fragments to look human.

### Absence of personal voice

Model text lacks the specific quirks that make writing feel human: humor, sarcasm, frustration, tangents. Keep negative emotions at the source's strength and convey them through concrete detail, not labels. Do not add a mood for variety.

### Sycophantic or over-positive tone

Models default to enthusiasm: "Great question!", "Absolutely!", "This is a fantastic approach!" Humans are more measured, skeptical, and sometimes blunt. Cut unsolicited reassurance ("You're not alone", "You're not imagining it") and instructions to feel weight ("Let that sink in", "Read that again"), or replace them with a specific fact or consequence.

### Uniform sentence length

Models often write sentences of similar length, but the average and spread are not useful targets. Let each sentence run as long as its thought needs. Do not add fragments, one-line questions, or extra short sentences to manufacture rhythm; let paragraph length follow content too.

### Hedging phrases

Models hedge constantly to appear balanced with "Generally speaking", "to some extent", "from a broader perspective", and "it could be argued that". Keep a hedge that marks a real limit in the source ("mostly", "roughly", "probably works but untested at scale"); cut stock or stacked hedges and avoid uniform hedging in every paragraph. Never add or drop a qualifier that changes how sure the claim is.

### Exclamation marks

Models barely use exclamation marks, so their absence is not proof of human writing. Keep a source exclamation mark where it marks real emphasis, never add one, and avoid them in formal prose. Match readability and density to the audience and the job of each section.

## 4. Content-level red flags

### Generic conclusions

Model text ends with vague, safe takeaways that could apply to anything ("Ultimately, what matters most is finding the right balance") or optimistic forecasts ("As the field continues to evolve", "Looking ahead", "One thing is clear"). End on the last concrete fact; keep a forecast only when it names a concrete time such as a date or weekday.

### No concrete details or anecdotes

Model text generates plausible-sounding but generic examples. Write specific names, dates, places, numbers, and events from the source. Never invent a specific to sound human; use a marked placeholder if a needed fact is missing.

### Regression to the mean

Model text smooths specific facts into generic statements. A human says "we lost $40k on that campaign"; a model says "the initiative faced financial challenges."

### Vague authorities and stock formulas

- Name the specific study, person, or body behind "studies show", "experts agree", or "it is widely believed". Otherwise drop the claim or state it as the writer's view.
- Replace the despite-challenges formula ("Despite its success, X faces challenges...") with specific problems and responses.
- Replace travel-brochure puffery (nestled, vibrant, bustling, hidden gem, rich cultural heritage) with plain facts.
- In bios, about pages, résumés, and cover letters, give dated facts and numbers instead of narrating a tidy backstory or praising habits ("came first, and so did the habit of..."). In product and case-study copy, write for a stranger who has never used the product and state what the user gets.

## License

Adapted in part from `humanize-writing-skill` by Luis Guzman, MIT License. See `LICENSE-humanize-writing` for the full notice.
