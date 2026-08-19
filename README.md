# Web Growth Playbook

**A complete, vendor-neutral operating manual for building and running organic growth: site architecture, technical SEO, AEO and GEO, GA4 and Search Console setup, content operations, newsletters, publishing QA, automation, and reporting.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Manual: 26k words](https://img.shields.io/badge/manual-26%2C000%20words-0d7a5f)](WEB-GROWTH-PLAYBOOK.md)
[![Parts: 15](https://img.shields.io/badge/parts-15-3d4ee0)](WEB-GROWTH-PLAYBOOK.md)
[![Traps documented: 48](https://img.shields.io/badge/traps%20documented-48-a4520a)](TRAP-INDEX.md)
[![Works with: any CMS](https://img.shields.io/badge/works%20with-any%20CMS-555)](WEB-GROWTH-PLAYBOOK.md)

Most SEO and growth advice tells you what to aim for. This tells you what to configure, in what order, with which exact field names, and which of those settings will silently lie to you.

Everything here came out of real production work: real migrations, real analytics audits, real editorial feedback, real bugs that shipped. Then every company name, domain, key, and client number was stripped out, so what remains is the method.

**Read it online:** [the full manual as a single browsable page](https://virajsutar-marketer.github.io/web-growth-playbook/)

---

## Who this is for

| You are | You will use it for |
|---|---|
| **An in-house SEO or growth lead** | Inheriting a site and needing to know what is actually configured versus what someone said was configured |
| **A technical SEO or SEO engineer** | Sitemap, indexing, redirect, and crawl-control configuration with the exact option keys to audit |
| **A marketing engineer or analytics owner** | The full GA4 specification: key events, event create rules, redaction, retention, filters, custom dimensions, and the Admin API paths to verify them |
| **A content lead or editor** | A production standard that survives editorial review, plus the five notes editors always give and how to pre-empt them |
| **An agency or consultant** | A repeatable onboarding: ten days from access to instrumented, with a verification block per stage |
| **A founder doing growth yourself** | One document instead of forty browser tabs of conflicting blog posts |
| **Someone building an AI agent for marketing work** | A judgment layer an agent can follow directly, installable as a skill (see below) |

## When to use it

- **Bootstrap.** A brand-new domain, or a site you just inherited. Work through Part 0, then Parts 2 to 5 in order. Nothing after Part 6 is worth doing before the measurement layer exists, because you cannot tell whether it worked.
- **Reference.** You have one specific job: a redirect migration, a GA4 conversion, a blog, a newsletter, a 404 investigation. Go straight to the section. Each is self-contained.
- **Audit.** You want to know whether an existing setup is correct. Every part ends with a **Verification** block. Run them all and you have an audit.
- **Debugging.** Something inexplicable is happening. Start at the [trap index](TRAP-INDEX.md).

## When not to use it

- You want a tool that crawls your site or calls an API for you. This is a methodology, not software. See [scope](#scope-and-limitations).
- You want tactics for a single channel in isolation. Paid, social, and lifecycle live in separate repos.
- You want guaranteed rankings. Nobody has those, and anyone selling them is guessing.

---

## What is inside

| Part | Covers |
|---|---|
| **0. Bootstrap** | Zero to instrumented in ten working days, in the order that avoids rework |
| **1. Operating principles** | The seven principles, the three documents every engagement needs, working discipline |
| **2. Site architecture** | The 24-type page catalog with URL pattern, template, and schema per type; URL and slug rules; hub-and-spoke link equity; content modeling; theme-hardening rules |
| **3. Platform and automation** | The functional stack, API access patterns, an automation-bridge endpoint blueprint, and nine write traps that return success while doing nothing |
| **4. Search engines** | Property setup, the service-account pattern, permission levels the APIs actually need, sitemap configuration, indexing directives, robots.txt, instant indexing, indexing-state diagnostics, second-engine tooling, 404 monitoring |
| **5. Analytics** | The full GA4 specification: property and stream structure, a 21-step configuration checklist, key events and counting methods, event create rules, custom dimensions, data redaction and its limits, consent verification, programmatic access, five ways analytics lies, and a **50-point configuration audit** written as pass criteria with severity ratings |
| **6. Content operations** | Keyword research and demand gating, the topic cluster model, the twelve-step blog production standard, the on-page scoring gate, CTA rules, audience targeting, the five recurring editorial notes, E-E-A-T, spam-policy guardrails, internal linking as a tracked program |
| **7. AEO and GEO** | The four citation gatekeepers from a 252,000-trial study, the secondary differentiators, why formatting is not the lever, how answer engines actually source content, snippable answer format, machine-readable site files, and how to measure AI visibility |
| **8. Publishing and QA** | The pipeline, pre-delivery validation, render-verification done correctly (including why a narrow browser window lies to you), the test harness, accessibility and adversarial passes, live verification |
| **9. Email and newsletters** | Program structure, the build pipeline, the medium rules that contradict the web rules, copy rules, design, deliverability, and a pre-send gate |
| **10. Reporting and RCA** | Cadence and windows, report structure, the root-cause method, and nine metric traps that make standard reports mislead |
| **11. Migrations** | The URL migration playbook, triage for a retired content family, 404 leakage investigation, cannibalization and consolidation |
| **12. Automation** | The tool stack by function, ten scripts worth writing once, a scheduled-job table, content production pipelines, and agent operating rules |
| **13. Governance** | Credentials, backups and rollback, change control, continuity, and a full new-site onboarding checklist |
| **14. Specialized surfaces** | Local presence, international and multi-language, ecommerce and catalogs, app and documentation surfaces, video and audio, paid and organic interaction, accessibility and security headers |
| **Appendices** | Structured-data templates, configuration reference tables, the redirect map format, the 48-entry trap index, quick-reference sheets, and a glossary |

**Three files:**

- **[WEB-GROWTH-PLAYBOOK.md](WEB-GROWTH-PLAYBOOK.md)** is the manual itself.
- **[CHECKLISTS.md](CHECKLISTS.md)** is the condensed, copy-paste version: onboarding, GA4 configuration, the 50-point analytics audit, pre-delivery validation, blog pre-publish, weekly operations, monthly reporting inputs.
- **[TRAP-INDEX.md](TRAP-INDEX.md)** is the debugging list: 48 documented cases where a tool reported success and did nothing.

---

## Quick start

```bash
git clone https://github.com/virajsutar-marketer/web-growth-playbook.git
cd web-growth-playbook
```

Then pick your mode:

```
New site        -> WEB-GROWTH-PLAYBOOK.md, Part 0, then Parts 2 to 5
Specific job    -> WEB-GROWTH-PLAYBOOK.md, jump to the section
Auditing        -> every "Verification for Part N" block, plus Part 5.10 for analytics
Something broke -> TRAP-INDEX.md
In a hurry      -> CHECKLISTS.md
```

## Install as an AI agent skill

The repository is structured as an installable skill, so an AI coding agent can load the methodology and follow it directly.

```bash
git clone https://github.com/virajsutar-marketer/web-growth-playbook.git ~/.claude/skills/web-growth-playbook
```

Then ask your agent for the work in plain language: "audit this site's GA4 setup", "plan the redirect map for this migration", "review this draft against the blog standard". It will read `SKILL.md`, pull the relevant part of the manual, and apply it. The same files work as plain reference documents for a human, so nothing is lost if you never use an agent at all.

---

## A sample of what is in here

Things that are stated plainly in the manual and rarely stated anywhere else:

- The indexing submission API needs **owner** permission on the property, not the full-user level everyone grants first.
- Analytics query-parameter redaction replaces the parameter's **value**, it does not remove the session. It consolidates bot URLs without fixing your inflated session count.
- A fixed-width frame used for mobile testing **hides** horizontal overflow, and page-level overflow checks miss a child that is clipped by its parent.
- Analytics key events are the single most commonly broken thing on an inherited property: the only key event is often a default ecommerce event that has never fired once, so the conversion column is structurally empty and nobody notices.
- An answer-engine study across 252,000 trials found that reformatting a wall of text into tidy sections had roughly no effect. Closing the keyword gap was worth a six to forty times swing.
- Sitelink impressions manufacture fake "recoverable clicks" in every standard CTR-opportunity report.
- A JSON object used as a lookup map without a null prototype produces silent false negatives, because inherited property names are already truthy.
- An external citation can return HTTP 200 and still be an empty script-rendered shell with no content in it.

## Scope and limitations

Be clear about what this is:

- **It is** a methodology and configuration reference: judgment, sequence, exact settings, verification steps, and documented failure modes.
- **It is not** software. It does not crawl your site, call an API, submit a URL, send an email, or generate a report. Every command shown is one you run.
- **It is not** tied to any vendor. Field names are given wherever they are stable across installs so you can search for them in a user interface or an API payload, but no product is required.
- **It is opinionated.** Where two respectable approaches exist, it names one and says why. Disagree in an issue and bring the evidence.

## Methodology

Every rule in here is falsifiable, and the manual says what would disprove it. Findings from published research are labeled as such, including the caveats on who funded the study. Findings from production work are labeled as production observations with the effect size where it was measured. Where a question was not resolved, it says "unresolved" rather than inventing a cause, because a confident wrong diagnosis costs more than an honest gap.

The maintenance rule is written into the last line of the manual: when a new pattern, trap, or discipline is discovered in real work, generalize it and add it to the relevant part. A manual that stops growing is a manual that has stopped being used.

## Contributing

Issues and pull requests welcome, especially:

- A trap you hit that is not in the index, with the observed symptom and the actual cause.
- A configuration field name that differs on your platform.
- A claim you can falsify, with the evidence.

## Related playbooks

Companion repositories, same author, same generic and reusable format: [seo](https://github.com/virajsutar-marketer/seo), [content-writing-agent](https://github.com/virajsutar-marketer/content-writing-agent), [email-newsletter-agent](https://github.com/virajsutar-marketer/email-newsletter-agent), [reporting-agent](https://github.com/virajsutar-marketer/reporting-agent), [research-agent](https://github.com/virajsutar-marketer/research-agent), [social-media-agent](https://github.com/virajsutar-marketer/social-media-agent), [paid-ads-agent](https://github.com/virajsutar-marketer/paid-ads-agent), [presentation-design-agent](https://github.com/virajsutar-marketer/presentation-design-agent).

## License

MIT. Use it commercially, fork it, adapt it, ship it inside your own process documentation. Attribution appreciated, not required.

---

<sub>**Topics covered:** SEO playbook, technical SEO checklist, answer engine optimization (AEO), generative engine optimization (GEO), GA4 setup guide, Google Analytics 4 configuration, Google Search Console API, Search Console service account, Indexing API, IndexNow, Bing Webmaster Tools, XML sitemap configuration, robots.txt, structured data and schema markup, JSON-LD, site architecture, topic clusters, programmatic SEO, internal linking, 301 redirect migration, 404 audit, keyword cannibalization, Core Web Vitals, content operations SOP, editorial standards, blog production checklist, E-E-A-T, Google spam policies, llms.txt, AI crawler configuration, AI visibility measurement, consent mode, cookie consent verification, marketing analytics QA, MJML email build, newsletter deliverability, SPF DKIM DMARC, Playwright page testing, accessibility testing, render verification, growth operations, marketing automation, AI agent skill.</sub>
