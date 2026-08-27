# Topic Pool & the /blog-topics command

A holding area for raw material and candidate post angles, so "what should I
write about?" starts from a curated pool instead of a blank page. Filled and read
by the `/blog-topics` slash command.

## Why it exists

Good post ideas arrive at random — a podcast, an article, a thing that broke at
work — usually when you're not sitting down to write. The pool is where those
land, get captured faithfully, and get turned into concrete post angles that fit
the blog's voice, ready for when you *are* writing.

## Layout

```
topic-pool/
  README.md      — how the pool works
  resources/     — one Markdown file per ingested resource
  IDEAS.md       — running list of candidate post angles
```

- **`resources/`** — one file per ingested resource (transcript, article, note,
  link), named `<YYYY-MM-DD>-<slug>.md`. Each carries frontmatter
  (`title`, `source`, `type`, `ingested`) plus a short summary and a faithful
  capture of the material (filler like ad reads and music cues trimmed).
- **`IDEAS.md`** — the candidate post angles. Each item links back to the
  resource it came from and carries a checkbox status: `[ ]` open, `[x]` drafted
  or used.

## The `/blog-topics` command

One command, three modes, picked from what you pass it:

| Invocation | Mode | What it does |
|---|---|---|
| `/blog-topics <paste \| URL \| file>` — or "log this" | **Ingest** | Fetches the URL / reads the file / takes the pasted text, writes a resource file with a summary, and appends candidate angles to `IDEAS.md`. Drafts nothing. |
| `/blog-topics` (no args) — or "suggest" / "new topics" | **Suggest** | Reads the whole pool and proposes a shortlist of the strongest angles, shaped to `STYLE.md`, de-duped against `IDEAS.md`, then asks which to draft. |
| `/blog-topics list` | **List** | Prints the pool — resources on file and open angles — as a compact overview. |

The command definition lives at `.claude/commands/blog-topics.md`. New command
files register at session start, so a freshly added one shows as unknown until
the next session or a `/clear`.

## What makes a good candidate angle

Angles seed posts *in this blog's voice*, so they aren't generic hot-takes about
a resource. They:

- **Tie back to Sree's own engineering/AI work** — the resource is a lens on a
  real project (the oracle optimizers, the zero-API agents, the RAG/data
  platform work), not the subject itself.
- **Center on a concrete mechanism with a payoff** — per `STYLE.md`, name the
  actual technique (MILP, POMDP, CFR, LLM-as-judge, a control plane) and what it
  buys, stated in engineering terms.
- **Aren't already in the pool** — the command skims `IDEAS.md` first.

## Safety

Third-party and personal material is governed by `SAFETY.md`. The gate before
publishing anything drawn from someone else's material is: **flag it in chat and
get an explicit go-ahead, every time** — ingesting into the pool is fine, but a
draft that quotes or leans on it is not a solo call. Angles are written to point
at Sree's own work precisely so the resource stays a reference, not the content.

## Example: the first resource

`resources/2026-08-27-token-factory-inference-economics.md` captures a public
podcast interview with an inference-infra founder (throughput-vs-latency,
long-horizon background agents, the "jagged frontier," verifiable-task RL gyms,
the scavenger hardware strategy). It seeded six angles in `IDEAS.md`, all about
Sree's own systems — e.g. "keeping the LLM off the critical path" (the
compute-first / narrate-last split) and "a deterministic self-grader is the whole
trick" (the oracle verifiers as RL-gym-shaped environments).
