---
id: "2027-01-02_assessment-page-front-matter"
title: "Assessment page prints its front matter"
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
- site
- vibecourse
---

# Task: Assessment page prints its front matter

## Description

The assessment page shows "layout: page title: Assessment" as text, and a local build leaves the page out. The comment that marks the file as generated is above the front matter, so Jekyll does not read the front matter.

The page has also lost the course layout that b0d16ee gave it. 353208a put `layout: page` back.

## Acceptance Criteria

- [x] The page has its title and no visible front matter
- [x] The page uses the same layout as About and Questions
- [x] A local build includes the page

## Implementation Notes

Put the comment below the front matter and use `layout: lecture-home`.

If `./vc generate-site` writes this file, it may undo both changes. The generator then needs the same fix in `vibecourse`. This has not been checked.

## Progress Updates

### 2027-01-02

Fixed on the branch `fix/lecture6-equations-assessment-page`, not yet merged. Task written after the fix.
