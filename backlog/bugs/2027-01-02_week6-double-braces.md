---
id: "2027-01-02_week6-double-braces"
title: "Week 6 entropy and KL definitions lose their fractions"
status: "In Progress"
priority: "High"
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
- maths
- jekyll
---

# Task: Week 6 entropy and KL definitions lose their fractions

## Description

On the Week 6 page, the definitions of $H_\mu(P)$ and $\mathrm{KL}(P\|Q)$ lose part of their fractions. The source has `\frac{{\mathrm{d}}P}`, and Jekyll reads `{{` as the start of a Liquid tag. The build gives a Liquid warning but does not fail.

## Acceptance Criteria

- [x] Both definitions show in full on the lecture page
- [x] The site builds with no Liquid warnings

## Implementation Notes

Write `\frac{\mathrm{d}P}{\mathrm{d}\mu}`, with no double braces, in `_lamd/exponential-family-fisher-overviews.md`. No other lecture page has the fault.

## Progress Updates

### 2027-01-02

Fixed on the branch `fix/lecture6-equations-assessment-page`, not yet merged. Task written after the fix.
