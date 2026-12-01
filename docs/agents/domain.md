<!-- repo-setup: schema=1 -->
# Domain docs

Before exploring the code, read what exists of these:

- `GLOSSARY.md` at the repo root. If `GLOSSARY-MAP.md` exists, read the per-context `GLOSSARY.md` files relevant to the topic.
- ADRs in `docs/adr/` that touch the area you will work in.

A missing file needs no mention: `domain-modeling` creates them when a term or decision is settled.

Name domain concepts as the glossary does, in issue titles, proposals, hypotheses and test names. A concept the glossary lacks means you are inventing language or found a gap; note a real gap for `domain-modeling`.

When your output contradicts an ADR, say so explicitly: _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
