# Learn discovery on calculator landing page

**Date:** 2026-11-09  
**Status:** Approved (Approach 1 — Pathway strip)  
**Goal:** Increase discovery of Rotaract Club Invoice Basics (`/learn/`) on `/` without diluting the calculator as the primary job.

## Priority audiences

1. New visitors who do not yet understand January billing  
2. Calculator users who get stuck or want to understand the numbers  
3. Workshop hosts (served mainly once they reach `/learn/`)

## Placement

| Surface | Change |
|---------|--------|
| App bar | Same-tab `Learn` link before Help |
| Page intro | Pathway line under lead; badges gain an 8-step Learn cue |
| Empty roster | Tertiary text link under primary actions |
| Basics card | New section above “Understanding RI Dues” with stage list + CTA |
| Understanding RI Dues | Remove duplicate Learn primary button; keep How this works + FAQ |
| Help modal | Quick tip + link |
| Footer | Same-tab; keep existing Learn link |
| Out of scope | No Similar Tools card, no first-visit modal, no host CTA on `/` |

## Copy

- App bar: `Learn` (title: Rotaract Club Invoice Basics)
- Intro pathway: `New to January invoices? Practice with the free 8-step Rotaract Club Invoice Basics worksheet.`
- Badge: `Free 8-step Learn worksheet` (linked)
- Empty state: `New to dues? Practice the 8 steps first`
- Card title: `Rotaract Club Invoice Basics`
- Card lead: self-paced or live; same $8/$5 and January 1 model; no sign-in for self-paced
- Stages: Setup · Invoice year · Months · USD rates · Local currency · Roster · Member dues · Tax & total
- Card CTA: `Start the 8-step worksheet`
- Help tip: point to Invoice Basics as the free 8-step worksheet before calculating

## Rules

- Same-tab for primary Learn CTAs (no `target="_blank"`)
- No long em dashes; local currency / local tax wording
- Match existing app-bar / button styles
- Files: `index.html`, `styles.css` (+ minify for production)
