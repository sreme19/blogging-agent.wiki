# Editorial Workflow

How a post gets from an idea to a published piece on
[sree.riteangle.dating](https://sree.riteangle.dating), and where each doc in
this repo plugs in.

## The path

```
resource ──/blog-topics──▶ topic pool ──/blog-topics──▶ angle picked
                                                            │
                                                            ▼
              STYLE.md ──▶ draft ◀── SAFETY.md (checked before, not after)
                                                            │
                                                            ▼
                       CHECKLIST.md ──▶ PUBLISHING.md ──▶ live
```

1. **Capture** — an interesting resource gets ingested into the
   [topic pool](Topic-Pool) with `/blog-topics`. Nothing is drafted yet.
2. **Choose** — `/blog-topics` (suggest mode) proposes angles from the pool; you
   pick one. This is the point drafting is authorized — not before.
3. **Draft against STYLE.md** — the house voice: two-clause titles carrying both
   mechanism and payoff, the opening rules, examples on both sides, register
   (no code identifiers in prose), the generalization table, references,
   diagrams. Applied to every post without being asked.
4. **Gate on SAFETY.md** — checked *before* drafting, not after. "Publish the
   shape, never the coordinates": mechanisms and patterns are the post; specific
   people, companies, and numbers usually are not. Third-party material needs an
   explicit chat go-ahead every time; personal material (health, family,
   relationships, money) is out even when it's Sree's own.
5. **Check with CHECKLIST.md** — a pass/fail list run against the finished draft
   before it's proposed as ready.
6. **Publish per PUBLISHING.md** — the mechanics: where files live in the
   `pocket-dating-coach` repo, the frontmatter schema, the draft workflow, tag
   naming, the OG-card generator, and known traps.

## Which doc is authoritative

- **Mechanical details** (frontmatter, build behavior): the blog's own
  `README.md` in `pocket-dating-coach` wins. Update `PUBLISHING.md` here to
  match it — not the other way around.
- **Voice and structure**: this repo wins. That's its whole reason to exist.

## Keeping the rules honest

When Sree corrects something about a new post — a title rejected, a section that
reads as confession, a missing example — the correction goes into the relevant
doc here (usually `STYLE.md`), not just into the one post in front of you. The
value of the repo is that the next post starts from the corrected rule instead of
repeating the mistake. The style was established this way in the first place, over
a long session of repeated correction.
