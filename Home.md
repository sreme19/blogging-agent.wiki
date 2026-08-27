# blogging-agent

The editorial layer for **[sree.riteangle.dating](https://sree.riteangle.dating)**,
Sree's personal engineering blog. This repo holds no code and deploys nowhere —
it exists so that "write a blog post about X" works from a durable, checked set
of rules instead of re-deriving the house style from whatever posts happen to be
live at the time.

The blog itself is a subdomain of the `pocket-dating-coach` repo (posts live in
`pocket-dating-coach/src/lib/blog/posts/*.md`). This repo is the editorial layer
on top of that build.

## Wiki pages

- **[Editorial Workflow](Editorial-Workflow)** — how the four house-style docs
  (`STYLE`, `SAFETY`, `PUBLISHING`, `CHECKLIST`) and the topic pool fit together,
  from idea to published post.
- **[Topic Pool & /blog-topics](Topic-Pool)** — the idea-capture subsystem: the
  `/blog-topics` command, the pool layout, and how resources become post angles.

## The four house-style docs

Read them in this order before writing any post (they live in the repo root):

1. **STYLE.md** — editorial rules: titles, summaries, openings, examples,
   numbers, register, generalization, references, diagrams.
2. **SAFETY.md** — what never gets published, and how to handle other people's
   material. Check this *before* drafting, not after.
3. **PUBLISHING.md** — the mechanics: where files live, the frontmatter schema,
   the draft workflow, tag naming, the OG-card generator, known traps.
4. **CHECKLIST.md** — a pass/fail list to run against a finished draft before
   proposing it as ready.

## Authority

When this repo and the blog's own `README.md` disagree on a **mechanical** detail
(frontmatter fields, build behavior), the blog's README wins — update
`PUBLISHING.md` to match it. When they disagree on **voice or structure**, this
repo wins; that's what it's for. When Sree corrects something about a new post,
the correction belongs in the relevant doc here, not just in the one post — so
the next post starts from the corrected rule.
