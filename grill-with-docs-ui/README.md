# grill-with-docs-ui

A relentless design interview on a local browser page that writes your repo's
`GLOSSARY.md` and ADRs as decisions settle.

- **Interview + docs:** Matt Pocock's `grill-with-docs` (`grilling` + `domain-modeling`).
  Whole-frontier rounds, facts found by sub-agents, glossary updated inline, ADRs offered only
  for decisions that are hard to reverse, surprising, and a real trade-off.
- **Surface:** Jason Ku's `grill-with-ui`. Question cards with ratings and levels, threads per
  question, Explore deeper, Visualize (prototype or diagram), Finish → design doc.

## Use

Requires Node 20+. No dependencies.

```
/grill-with-docs-ui <topic>
/grill-with-docs-ui resume
```

Outputs in your project: `GLOSSARY.md` (or the context's glossary under `GLOSSARY-MAP.md`),
`docs/adr/NNNN-*.md`, `docs/<topic>-design.md`, `docs/<topic>-visual.html`.
Session files: `~/.grill-with-docs-ui/sessions/` (kept separate from grill-with-ui's).

Tests: `node --test test/*.test.mjs`
