---
id: "2027-01-02_newslides-macro-name"
title: "Slide breaks written as \\newslides do nothing"
status: "Proposed"
priority: "Low"
created: "2027-01-02"
last_updated: "2027-01-02"
category: "bugs"
related_cips: []
owner: "Neil Lawrence"
dependencies: []
tags:
- backlog
- bug
- lectures
- slides
- macros
---

# Task: Slide breaks written as \newslides do nothing

## Description

`\newslides` is not a LaMD macro. The slide break is `\newslide`. The mistyped form is dropped, so the break is not made and the slide title is lost. It is in `maxent-exponential-family.md` (Week 5, three times), `limits-on-intelligence.md`, `parking.md` and `includes/landauer-resolution-overflow.md`, all under `_lamd/`.

## Acceptance Criteria

- [ ] No source in `_lamd/` uses `\newslides`
- [ ] The Week 5 slides break where intended

## Implementation Notes

Recompile Week 5 after the change, and check its slides. See the `lamd` task below before recompiling its notebook.

## Related

- `lawrennd/lamd`: `2027-01-02_ipynb-unclosed-html-code-cells`

## Progress Updates

### 2027-01-02

Task created.
