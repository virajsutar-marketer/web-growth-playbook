---
name: web-growth-playbook
description: Vendor-neutral operating manual for organic growth work. Use when setting up or auditing a website's SEO, analytics (GA4), search console, indexing, or consent configuration; when planning site architecture or a URL migration; when writing, reviewing, or publishing content to a production standard; when building or reviewing newsletters; when investigating a ranking, traffic, indexing, or 404 problem; or when a tool reports success but nothing changed.
---

# Web Growth Playbook

A complete methodology for building and running organic growth on any domain and any CMS. Use it as the source of process, sequence, exact configuration, and known failure modes.

## Files in this skill

| File | Load it when |
|---|---|
| `WEB-GROWTH-PLAYBOOK.md` | The full manual. 15 parts plus appendices. Load the specific part, not the whole file |
| `CHECKLISTS.md` | You need a copy-paste checklist: onboarding, GA4 configuration, pre-delivery validation, blog pre-publish, weekly operations, monthly reporting |
| `TRAP-INDEX.md` | Something reported success and did nothing, or reported failure and did something. Read this before debugging further |

## Routing table

Match the request to the part, then read that part before acting.

| Request | Part |
|---|---|
| New site, inherited site, "where do we start" | Part 0, then 2 to 5 |
| Principles, engagement setup, state document | Part 1 |
| Site structure, URL patterns, page templates, internal linking, design tokens, theme conflicts | Part 2 |
| CMS APIs, plugin stack, automation endpoints, write failures, cache problems | Part 3 |
| Search console, sitemaps, robots, indexing directives, instant indexing, indexing diagnostics, 404 monitoring | Part 4 |
| GA4 setup, key events, custom dimensions, redaction, consent, tag audit, analytics data hygiene | Part 5 |
| Keyword research, clusters, blog production, scoring gate, CTAs, editorial feedback, E-E-A-T, spam policy | Part 6 |
| AI citations, answer engines, snippable answers, machine-readable files, AI visibility measurement | Part 7 |
| Validation, render verification, mobile testing, test harness, accessibility, publishing, live checks | Part 8 |
| Newsletters, email build, deliverability, pre-send QA | Part 9 |
| Reports, RCA, metric traps, audit inventory | Part 10 |
| Migrations, redirects, retired content, 404 leakage, cannibalization | Part 11 |
| Tooling, scripts, scheduled jobs, production pipelines, agent operating rules | Part 12 |
| Credentials, backups, change control, onboarding checklist | Part 13 |
| Local, international, ecommerce, app, documentation, video and audio, paid interaction, security headers | Part 14 |
| Schema payloads, configuration key reference, redirect format, glossary | Appendices A, B, D, E |

## Non-negotiable rules

Apply these in every task, whether or not the relevant part has been loaded.

1. Never trust a write response. Read the record back and assert the specific change is present.
2. Never ship a visual without rendering it and looking at it, at desktop and mobile width.
3. Never state a number that has not been verified, and never invent a statistic, a quote, a review score, or a search volume.
4. Never build a page, or split an article, without a demand figure attached.
5. Never redirect to something that is not a genuine equivalent.
6. Never change a publish or modified date without a real content change.
7. Never put a credential on a command line, in a script, in a log, or in a report.
8. Never delete an asset before the replacement is confirmed live.
9. Confirm before anything outward-facing: publishing, sending, redirecting, deleting.
10. When a new failure mode is found, write it into the manual in generalized form.

## Style rules for anything written

No em dashes and no en dashes. No hype vocabulary (game changer, leverage, robust, seamless, unlock, delve, cutting-edge, next-gen). Measurable facts instead of vague adjectives. Direct, confident sentences instead of hedged ones. Question-phrased headings. Self-contained answers of 40 to 60 words where a snippet is the target.

## What this skill does not do

It does not crawl, call APIs, submit URLs, or send anything by itself. It supplies the method, the exact settings, the verification steps, and the failure modes. Every command in it is one the operator runs.
