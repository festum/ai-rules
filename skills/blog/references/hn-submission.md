# Hacker News submission shape

How HN threads are actually written and how to choose the submission form. Re-check numbers when the question is current; the method is stable.

## Measuring top stories

HN Algolia has no points sort; filter and sort locally:

```sh
# stories above a points floor in a window; created_at_i is Unix time
curl -s 'https://hn.algolia.com/api/v1/search?tags=story&numericFilters=created_at_i%3E<unix>,points%3E600&hitsPerPage=1000'
```

Sort the hits by `points` in Python. A year of ≥600-point stories is roughly 1,800 hits, so the floor is low enough to find the real top 20.

## What the submission text is

- Link submissions show only a title; `story_text` is empty for about half of top stories.
- When `story_text` is filled, it is usually not a summary: source links (company PR, archive, Wikipedia), a `Related:` HN thread, `See also` posts, or one line of product context.
- A real multi-sentence body is the exception, mostly Show HN project posts. So the reader sees a compressed event title before clicking, not a synopsis.

## Title norms (top 20 by points, trailing year at time of audit)

- Median 48 characters, range 6–78; never over 80.
- Plain declarative: named subject plus action or event (`Ghostty is leaving GitHub`, `Jensen Huang resigns`).
- No question headlines, no listicles, no colon subtitle; digits appear only when they carry the contrast or the number (`$1k fee on a $1k donation`, `$120k ... $1,600`).
- HN title is often a shorter, plainer rewrite of the page headline; the core event stays, the publication's own branding drops.

## Article forms that reached the top

- Company or primary-source statements and breaking personnel/news items.
- First-person engineering or founder writeups: short (roughly 375–900 words), one page, opens on the event or admission, often no section headings.
- Technical reports can run long (thousands of words) with question-form H2s.
- Show HN project writeups, landing pages, xkcd, and X threads.
- Shared trait: a concrete contestable fact and a primary source, not literary polish.

## Choosing the form for our project

- Usable tool or project → `Show HN:` pointing at the repo (HN expects Show HN to point at the thing people can try), title ≤80 characters. Put the blog link in the text field with 2–3 sentences, not an article summary. Add a first comment with motivation, what it is not, and known limits.
- Essay, incident writeup, or story → plain link post to the blog with a thesis-bearing title; text field only for source or related links. Do not prefix `Show HN:` on a blog link.
