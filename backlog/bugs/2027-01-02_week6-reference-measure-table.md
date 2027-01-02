---
id: "2027-01-02_week6-reference-measure-table"
title: "Week 6 reference measure table is missing"
status: "Proposed"
priority: "Medium"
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
- tables
---

# Task: Week 6 reference measure table is missing

## Description

The table that compares counting measure, Lebesgue measure and a probability $Q$ as reference measures is in the Week 6 source, but not on the lecture page or in the notebook. It is written as a LaTeX `tabular`, which pandoc drops from both.

## Acceptance Criteria

- [ ] The table appears on the lecture page and in the notebook
- [ ] Its contents are unchanged

## Implementation Notes

Rewrite it as a markdown pipe table in `_lamd/exponential-family-fisher-overviews.md`. The maths contains `\|`, so check that it does not split a cell.

## Progress Updates

### 2027-01-02

Task created.
