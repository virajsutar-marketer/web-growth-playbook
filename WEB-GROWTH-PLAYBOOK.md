# The Master Web Growth Operating Manual

**A complete, company-agnostic, CMS-agnostic build-and-run manual for organic growth: site architecture, SEO, AEO/GEO, analytics, search-console and indexing infrastructure, content operations, newsletters, publishing QA, automation, and reporting.**

Version 1.0. Written so that a new domain, a new CMS, or a new team can be brought from zero to a fully instrumented, fully documented growth operation without re-deriving any of it.

---

## How to use this manual

This document has three modes of use.

1. **Bootstrap mode.** A brand-new site or a site you have just inherited. Work top to bottom through Part 0 (the bootstrap sequence), then Parts 2, 3, 4 and 5 in order. Nothing in Part 6 onwards is worth doing before the measurement layer exists, because you will not be able to tell whether it worked.
2. **Reference mode.** You have a specific job to do (a redirect migration, a GA4 event, a blog, a newsletter, a 404 investigation). Go straight to the section. Every section is written to be self-contained, with the exact config keys, the exact commands, and the failure modes that have actually happened.
3. **Audit mode.** You want to know whether an existing setup is correct. Every part ends with a **Verification** block. Run those and you have an audit.

**Conventions used throughout**

- `<SITE>` is the domain, `<BRAND>` the company name, `<CMS>` the content system. Substitute freely.
- Anything marked **HARD RULE** has broken production at least once when ignored.
- Anything marked **TRAP** is a place where the tool reports success while doing nothing, or reports failure while having succeeded. These are the most expensive category of mistake because they are invisible.
- Config values are given as literal field names wherever the field name is stable across installs, so they can be searched for in a UI or an API payload.

**One principle above all others: never trust a write response. Read the record back and assert the specific change is present.** Almost every trap in this manual is a variation of that single failure.

---

## Table of contents

- **Part 0** Bootstrap: zero to instrumented in ten working days
- **Part 1** Operating principles and the working system
- **Part 2** Site architecture and the page-type system
- **Part 3** Platform, plugins, and the automation bridge
- **Part 4** Search engines: consoles, indexing, and crawl control
- **Part 5** Analytics: the full measurement specification
- **Part 6** Content operations
- **Part 7** AEO and GEO: being cited by answer engines
- **Part 8** Publishing pipeline and quality gates
- **Part 9** Email and newsletter operations
- **Part 10** Reporting, RCA, and the metric traps
- **Part 11** Migrations, redirects, and content consolidation
- **Part 12** Automation, agent operations, and the tool stack
- **Part 13** Governance, security, and continuity
- **Part 14** Specialized surfaces: local, international, ecommerce, app, media
- **Appendices** Templates, checklists, schema, and the gotcha index

---

# Part 0. Bootstrap: zero to instrumented in ten working days

This is the order that avoids rework. Each day assumes the previous day is done.

**Day 1. Access and inventory.**
Get: CMS admin, DNS/registrar, hosting panel, analytics account, tag manager, search console, ads accounts, email platform, CDN. Write down who owns each. Produce a one-page access register. Confirm you can authenticate to each one non-interactively where an API exists, because anything that needs a human to click will not survive into automation.

**Day 2. Crawl and content model.**
Enumerate every URL the site actually serves: XML sitemaps, CMS export of every post type, and a crawl. Classify each URL into a page type (Part 2). Record the content model: post types, taxonomies, custom fields. This inventory is the substrate for everything later, including the redirect map.

**Day 3. Search console and verification.**
Create/claim the property in every relevant search console. Prefer a domain property where possible, but note the API caveat in Part 4. Submit the sitemap index. Set up API access with a service account, and grant that identity the permission level the API actually needs, not the minimum that lets reads work.

**Day 4. Analytics.**
One property, one data stream, one measurement ID. Kill duplicate tags. Configure enhanced measurement, retention, redaction, internal-traffic filters, and the key events that represent real business outcomes. Full spec in Part 5.

**Day 5. Tag manager and consent.**
All tags through one container. Implement consent mode properly and verify at runtime, not by looking at the banner.

**Day 6. Technical baseline.**
robots.txt, canonical rules, sitemap coverage for every public post type, redirect infrastructure, 404 monitoring, performance baseline.

**Day 7. Instant indexing.**
Indexing API for the search engine that offers it, plus IndexNow with a root-hosted key. Verify each with a real submission and a 200 response.

**Day 8. Machine readability.**
Structured data defaults per post type, an author/organization entity, and the AI-crawler files described in Part 7.

**Day 9. Content operations scaffolding.**
Templates, the on-page scoring gate, the image pipeline, the QA harness, the publishing checklist.

**Day 10. Baseline report and the state document.**
Capture the numbers you will be judged against, and write the single canonical state document described in Part 1.

**Verification for Part 0:** you can, from a terminal and without opening a browser, (a) list every URL on the site, (b) pull search-console performance data for any date range, (c) pull analytics sessions by landing page, (d) create and publish a piece of content, (e) submit that URL for indexing to two engines, and (f) verify the live page renders what you intended.

---

# Part 1. Operating principles and the working system

## 1.1 The seven principles

1. **Evidence over assertion.** Every claim in a deliverable carries a number, a date, and a source. If a number cannot be verified, it does not ship. Never fabricate a statistic, a customer quote, a review score, or a search volume. If a figure is needed and unavailable, leave an explicit placeholder and say so.
2. **Verify the write, always.** Read back after every mutation. Assert the specific field changed. Success payloads lie (see the trap index in the appendix).
3. **Render-verify before declaring done.** A green test suite is not a rendered page. Look at the output, at desktop and at mobile width, before you call anything finished.
4. **Root-cause before acting.** A metric that moved is a symptom. Isolate one variable at a time. Most "rankings dropped" reports are measurement artifacts.
5. **Demand-gate every build.** Do not create a page, a section, or an article split without a demand number attached to it. Zero-demand content is cost with no upside and a scaled-content risk.
6. **Value-first, never manipulation-first.** If a tactic only makes sense because a search engine exists, it is a liability. Ask: would this help a person if search engines vanished tomorrow?
7. **Write it down where the next person will find it.** Undocumented setup is setup that will be redone badly.

## 1.2 The three documents every engagement needs

**The state document.** One canonical file that answers "where are we". It contains: deliverables produced with file paths, what is done, what is pending and blocked on whom, live findings with dates, and the current baseline numbers. Update it at the end of any significant session. Without this, every context switch costs a re-derivation.

**The methodology document.** This manual, or your fork of it. Process, not project facts.

**The decision log.** Things that were considered and rejected, with the reason. This is what stops a team from re-proposing the same bad idea every quarter. Example entries worth keeping: pages deliberately not restored, splits deliberately not made, tactics rejected on policy grounds.

Keep project facts out of the methodology document and methodology out of the project files. When a new pattern or gotcha is discovered in real work, generalize it (strip names, domains, IDs) and add it to the methodology file under the relevant section. That is how this manual stays alive.

## 1.3 Working discipline

- **Cheap checks before expensive work.** Before a large research pass or a bulk build, confirm the recipe does not already exist, confirm the files and tools exist, confirm the target pages exist. Redo work is the single largest cost sink.
- **Sequential over mass-parallel for anything with a shared design.** Fanning out ten builds in parallel means one design mistake lands in ten places before anyone sees it. Build one, review it, then scale.
- **Small steps on anything irreversible.** Deletions, redirects, publishing, sending, and anything outward-facing get confirmed first.
- **Back up before mutating.** Especially any serialized blob (page-builder data, options arrays, log files). A pre-write copy turns a destructive bug into a non-event.
- **Never put credentials on a command line.** Read them in-process from the credential store, never echo, never write them to a file, never include them in a log or a report.

## 1.4 Verification for Part 1

- The state document exists, is under 3 pages, and was updated in the last two weeks.
- Every claim in the most recent deliverable has a source next to it.
- The last three mutations you made were read back and asserted.
---

# Part 2. Site architecture and the page-type system

## 2.1 Why the page-type system matters

A site is not a pile of pages. It is a small number of repeated **types**, each with a fixed purpose, a fixed template, a fixed schema payload, and a fixed set of quality gates. Once types are defined, every new page is a config entry rather than a design project, quality is consistent, and the whole site can be regenerated from a generator script if the template changes.

The catalog below is the full set worth having on a B2B or SaaS site. Not every site needs all of them, but every page on a site should belong to exactly one.

## 2.2 The page-type catalog

| Type | Purpose | URL pattern | Template essentials | Schema | Notes |
|---|---|---|---|---|---|
| Home | Positioning, routing | `/` | Value prop, proof, primary CTA | Organization, WebSite | Keep under ~2,500 words; long homepages dilute |
| Product/platform hub | The "what it is" page | `/platform/` | Capability map, links to feature pages | Organization, WebPage, SoftwareApplication | One hub, many children |
| Feature page | One capability, deep | `/platform/<feature>/` or `/<feature>/` | Keyword in H1, use cases, proof | WebPage, FAQPage | Decide top-level vs nested once and enforce it |
| Solutions hub | Routing by need | `/solutions/` | Grouped grid by surface, business area, specialization | WebPage, FAQPage | Do not duplicate the platform hub's job |
| Industry/vertical page | Routing by buyer segment | `/industries/<vertical>/` | Regulations, scenarios, sector proof, sector stats | WebPage, FAQPage | Needs genuinely distinct content per vertical or it is doorway content |
| Comparison page | Competitive capture | `/comparison/<a>-vs-<b>/` | Honest matrix, fit sections, pricing, migration | WebPage, FAQPage | Decide brand-first vs competitor-first URL per page based on the query |
| Alternatives page | Category capture | `/<competitor>-alternatives/` | List with real evaluation criteria | WebPage, ItemList, FAQPage | Must be genuinely useful, not a lead form with a list |
| Blog post | Demand capture and authority | `/blog/<slug>/` | Full SOP in Part 6 | BlogPosting, FAQPage | The workhorse |
| Glossary | Entity grounding, AEO | `/glossary/` | One page, all terms, cross-linked | DefinedTermSet, DefinedTerm, FAQPage | Resist splitting into per-term pages unless demand proves it |
| Case study | Proof | `/case-study/<outcome-slug>/` | Challenge, solution, how it worked, results | Article, Organization | Slug by outcome, not by person's name |
| Whitepaper / ebook | Lead magnet plus indexable substance | `/whitepapers/<slug>/`, `/ebooks/<slug>/` | Form in hero, plus real indexable content below | Report or Book, FAQPage | A gated page with no indexable body ranks for nothing |
| Webinar / tutorial | Video plus transcript-derived text | `/webinars/<slug>/`, `/tutorials/<slug>/` | Click-to-play facade, written guide, takeaways | VideoObject, FAQPage | Video alone is never cited by answer engines; pair it with text |
| Event page | Registration | `/events/<slug>/` | Agenda, speakers, location, CTA | Event | Event schema needs `image`, or it fails validation |
| Landing page | Single conversion | `/<campaign>/` | Form in hero, one CTA, no navigation distractions | WebPage, FAQPage | One offer per page |
| Thank-you page | Post-conversion | `/thank-you/` | Reassurance, next steps, retention links | WebPage | noindex; this is where the conversion event fires |
| Free tool | Utility-led acquisition | `/free-tools/<tool>/` | Working tool, plus FAQ and how-to copy | WebApplication or WebPage, FAQPage | Tools without copy do not rank |
| Legal | Compliance | `/privacy-policy/` etc | Verbatim legal text, styled only | WebPage | Never rewrite legal wording |
| Newsletter archive | Reach plus indexable text | `/newsletter/<slug>/` | Article layout | Article | Web version of the email, not a duplicate of a blog |
| Integrations | Partner and long-tail capture | `/integrations/<partner>/` | What connects, how, setup | WebPage, FAQPage | Frequently forgotten in sitemaps; see 4.6 |
| Author page | E-E-A-T entity hub | `/author/<name>/` | Bio, credentials, external profiles | Person, ProfilePage | Keep indexable if single-author; noindex empty author archives |
| Careers | Employer brand, JobPosting | `/careers/` | Roles, culture, process | JobPosting | Real roles only |
| Academy / certification | Enablement, retention | `/academy/` | Courses, outcomes, certification path | ItemList, Course | Do not publish prices you cannot verify |
| Media coverage | Third-party proof | `/media-coverage/` | Card grid of real mentions | ItemList | Keep the JSON-LD in sync with the visible cards |
| Research / data page | Original data for citation | `/research/` | Numbered findings, methodology | Dataset, Article, FAQPage | Original data is the single strongest AEO asset; never fake methodology |

## 2.3 URL and slug rules

- **Decide nesting once, enforce forever.** Mixed patterns (`/feature/` for some, `/platform/feature/` for others) produce 404s in navigation, wasted internal links, and duplicate targeting. Audit the live 200 set before writing any navigation.
- **Slug by outcome or topic, never by a person's name** for case studies. `/case-study/regression-cut-45-percent/` outlives `/case-study/jane-doe/`.
- **Slug contains the primary keyword**, lowercase, hyphenated, no stop-word padding, no year unless the page genuinely re-publishes annually.
- **Never change a slug without a 301** and never change one for cosmetic reasons on a page with impressions.
- **Trailing slash consistency** across the whole site. Pick one, enforce with a redirect rule.
- **Query parameters are not URLs.** Any parameter that does not change content must be canonicalized away and excluded from analytics (Part 5.7).

## 2.4 Hub and spoke, and internal link equity

The single most common cause of "published but never indexed" is not content quality. It is that nothing links to the page.

- Every content type needs at least one **indexed** hub page linking to every child.
- Every child links back to the hub and sideways to two or three siblings.
- New page types (custom post types especially) start with zero inbound links and are therefore invisible. Adding them to the sitemap is necessary but not sufficient: crawlers strongly prefer link-discovered URLs.
- A useful diagnostic: for each content type, compute the percentage of URLs that are indexed. If one type sits far below the others and its pages show "discovered, currently not indexed" with no referring URLs, the problem is internal linking, not content.

## 2.5 Content model in the CMS

Record and keep current:

- **Post types**: name, REST base, whether public, whether it has an archive, whether it has a single template, whether it is in the sitemap.
- **Taxonomies**: which types they attach to, whether they are indexed, whether empty terms 404.
- **Custom fields**: field names, storage keys, and whether they are writable through the API. Repeater-style fields typically store as `field` = row count plus `field_{i}_{subfield}` per row, with a parallel underscore-prefixed key mapping to an internal field ID. Discover the exact keys by reading all meta on a record that already has data, then reuse that shape.
- **Rendering source of truth.** On page-builder sites, the visible page often renders from a builder data blob, and the CMS's normal content field is a stale mirror. Editing the mirror changes nothing. Establish which field actually renders before any bulk edit, and diff the two before assuming they match.

## 2.6 Template and design-system layer

**Body-only fragments.** When pages are pasted into a CMS or builder that already supplies the header and footer, author them as body-only fragments: no nav, no footer, no document scaffolding. Scope every CSS rule under a single wrapper class. Never use bare element selectors, because the host theme's globals will fight them.

**Theme-hardening rules that repeatedly matter:**

- Force heading font-family, weight, style, and color with high specificity. Themes override headings aggressively.
- Force text color on dark sections, or the theme's dark ink renders invisible.
- Kill injected pseudo-element decorations. A theme that adds a decorative glyph before every quote element will overlap your first character. If a pseudo-element cannot be overridden, use a different element (a figure instead of a quote element).
- Lock image dimensions at class specificity. A global `img{height:auto!important;max-width:100%!important}` in the theme will blow logos up to natural size and shatter a layout.
- Beware the specificity trap between a scoped link rule and a button rule: a scoped `a` color lock out-ranks a button class, producing invisible button text. Out-specify buttons explicitly, and set the text-fill property as well as color, because some themes set text-fill on links which makes plain color ineffective.
- Do not rely on CSS variables resolving; give hex fallbacks.
- Icons: inline vector markup only. Icon web components and CDN icon fonts get stripped by HTML importers and by script-blocking caches.
- Images: hosted URLs only, never data URIs, because lazy-loaders blank them. Above-the-fold images get eager loading, high fetch priority, explicit dimensions, and a no-lazy attribute.
- Embedded video: never a raw lazy iframe. Use a click-to-play facade (poster image plus button plus a tiny script that injects the real iframe on click). Optimizing caches routinely replace iframes and leave an empty box.

**Design tokens.** Extract the real values from a live page's computed CSS rather than trusting a brand deck. Record: primary and hover color, ink color, muted text variants, card border and background, dark-section background, success color, radii, shadows, spacing scale, and the exact font families and weights per heading level. Re-verify before any new build, because token drift is common.

## 2.7 Verification for Part 2

- Every live URL maps to exactly one page type.
- Every page type has a hub, and every hub is indexed.
- The nesting pattern is consistent, and navigation contains zero links to non-200 URLs.
- For each custom post type: it is public, has a sitemap, has inbound internal links, and its pages are indexed at a rate comparable to the rest of the site.
---

# Part 3. Platform, plugins, and the automation bridge

## 3.1 The functional stack

Whatever the CMS, these roles must be filled, and it is worth naming which product fills each so nobody installs a second one:

| Role | What it must do | Failure mode if duplicated or missing |
|---|---|---|
| SEO layer | Titles, meta, canonical, robots directives, sitemaps, redirects, schema, 404 monitor | Two SEO plugins produce duplicate meta and conflicting canonicals |
| Page builder | Visual layout | Builder data becomes the true render source; the CMS content field goes stale |
| Page cache | Serve HTML fast | Cache does not purge on API writes; edits appear not to have landed |
| Asset optimiser | Minify, defer, lazy-load | Delays consent scripts past the tag they are supposed to gate; blanks images |
| Forms | Capture leads | Multiple form systems fragment conversion tracking |
| Consent | Legal basis and signal | A cosmetic banner that sends no signal is a compliance exposure |
| Custom fields | Structured content | Fields that are not API-writable block automation |
| Analytics tag | One measurement path | Duplicate tags inflate users and break attribution |
| Security | Firewall, malware scan, activity log | Admin-level API credentials with no monitoring |
| Backup | Restore point | No rollback for a bad bulk edit |

**Plugin hygiene rules.** Audit the installed list quarterly. Two versions of the same plugin active simultaneously is a fatal-error waiting to happen. Remove one-time setup and migration plugins after use. File-manager plugins are an attack surface and should be removed once work is done. Every plugin that injects front-end assets is a performance cost; measure it.

## 3.2 API access patterns

**Prefer application-scoped credentials over user passwords.** Long-lived application passwords or API tokens tied to an admin identity, revocable individually, are the right shape. Short-lived plugin-issued tokens break silently on expiry.

**Store credentials in the agent or tool config, never in scripts, never on a command line, never in a report.** Read them in-process. If a safety layer blocks reading a stored credential for direct requests, ask the human once, explicitly, rather than working around it.

**Two access paths are worth having:**

1. The generic content API the CMS ships with. Works immediately, no plugin needed, good for reads and simple writes.
2. A small purpose-built endpoint bundle you control (the "bridge", below), for everything the generic API cannot do.

**Read with the edit context** when you need raw stored values. The default rendered view is post-processed and is not a safe basis for round-tripping content.

## 3.3 The automation bridge: what to build

A single small plugin or endpoint bundle, versioned in your repo, giving you direct control over the things the stock API refuses. This is the highest-return piece of infrastructure in the entire stack. Endpoint blueprint:

| Endpoint | Method | Purpose |
|---|---|---|
| `create-post` | POST | Create with title, content, status, slug, author, terms, meta in one call |
| `create-any` / `update-any` | POST | Create or update **any** post type, including types with the REST API disabled, and set slug, publish date, status, meta |
| `set-meta` | POST | Direct metadata writes: SEO title/description/focus keyword, featured image ID, structured-data payloads, custom fields |
| `post-meta` | GET | Read every meta key on a record. This is how you discover custom-field storage shapes |
| `set-terms` | POST | Assign categories and tags without going through the slow save path |
| `delete-posts` | POST | Guarded bulk delete, requiring an explicit confirmation flag |
| `redirect` / `redirects` | POST / GET | Create and list arbitrary source-to-destination redirects |
| `option` / `option-search` | GET / POST | Read and write global settings objects |
| `hooks` | GET | List callbacks registered on a lifecycle hook. This is how you prove a cache plugin is not purging on save |
| `errorlog` | GET | Tail the application error log |
| `columns`, `db-threads`, `db-kill` | GET / POST | Schema inspection and stuck-query recovery |
| `profile-insert` / `profile-trace` | POST / GET | Kill-proof per-step trace of a slow write, including SQL and outbound HTTP, readable after the request is killed |
| `user-meta` | POST | Write user metadata, for author entity fields |

**Deployment discipline.** Keep the source in version control. Before packaging, run a syntax and brace-balance check, because a parse error in a server-side plugin takes the whole site down. Keep the previous version handy for instant rollback.

## 3.4 The write traps (all of these have happened)

**TRAP: the endpoint silently ignores an unknown field.** A generic update endpoint that accepts a field it does not consume returns a complete success payload and changes nothing. Two consecutive "successful" writes, content unchanged both times. **Rule: for body content, use the endpoint documented to accept body content, and read the record back to confirm.**

**TRAP: double unescaping.** Some endpoint layers strip backslashes twice before storage. Writing a JSON blob (a page-builder payload, a serialized settings object) verbatim silently destroys it: escaped quotes lose their escaping, newline escapes become the letter n, unicode escapes become literal text. The result is invalid JSON and a blank page once caches clear, and the write returns success. **Rule: quadruple every backslash before sending, then assert the round trip is byte-identical and still parses. Always back the blob up to disk first.**

**TRAP: pre-serialized values get double-serialized.** Never send a hand-built serialized string as a metadata value. The storage layer will serialize it again, and the reading code will receive a string where it expects a structure, which can throw a fatal error on every uncached render. **Rule: send structured JSON and let the platform serialize.**

**TRAP: the sanitizer eats rich markup.** Some content-type update helpers run content through a permissive-HTML filter that strips inline styles, script and style blocks, vector markup wrappers, and breaks data URIs. The matching read helper returns an equally stripped view, so a round trip looks clean while destroying the page. **Rule: for any page with inline CSS, inline vector graphics, or structured-data blocks, read and write through the raw content API with the edit context, never through a convenience helper. Compare the stripped text of your local source against the stripped text of the rendered page before trusting your local copy as a base.**

**TRAP: the save hangs but persists.** On some stacks, creating a record triggers a hook chain that hangs until the server kills it, yet the record is written. A blind retry then creates a duplicate with a `-2` slug. **Rule: fire once with a short client timeout, then verify by slug or ID. Never blind-retry a create.**

**TRAP: fields passed at create time do not stick.** Featured image and taxonomy assignments passed in a create payload frequently verify as empty. **Rule: create first, then set featured image and terms in separate calls, then verify.**

**TRAP: the cache does not purge.** Direct metadata writes bypass the normal save lifecycle, so cache plugins never fire their purge hooks. Custom post types are often missing from the cache plugin's purge list entirely. Symptoms: the database has the new value, the live page serves the old one indefinitely. **Rule: after a metadata-only write, touch the record through the normal update path to fire purge hooks, or clear the specific caches involved. Verify with a cache-bypassing request, then with a normal one.**

**TRAP: the builder has its own cache in front of the page cache.** Even with the page cache bypassed, a builder may serve pre-rendered widget markup from its own stored copy. Clearing the page cache does nothing. **Rule: clear the builder's compiled files and data, or null the per-record cached-markup keys, then verify.**

**TRAP: media upload through a convenience tool truncates.** Base64 file parameters on generic tooling have low, undocumented ceilings; the file uploads "successfully" and is corrupt past a few kilobytes. **Rule: upload binaries as raw binary bodies with the correct content type and a filename disposition header. Verify by reading back the stored dimensions and file size, and by fetching the public URL anonymously.**

## 3.5 The publish-date trap

A record saved with a publish timestamp in the future, relative to the **server** clock, is scheduled rather than published, and the URL returns 404. Timezone differences between your machine and the server make "now" dangerous. **Rule: use a clearly past timestamp, send an explicit published status, then re-read and assert the status.** Some stacks additionally revert status in a post-save hook, so re-read a few seconds later, not immediately.

## 3.6 Verification for Part 3

- You can create, update, publish, and delete content of every public type from a script.
- You can set SEO metadata, structured data, featured images, and custom fields from a script, and read them back.
- You can create a redirect from a script and prove it with a request that does not follow redirects.
- You know which cache layers exist and how to invalidate each.
- A backup of any serialized blob exists before it is written.
---

# Part 4. Search engines: consoles, indexing, and crawl control

## 4.1 Search Console: property setup

**Property types.** A domain property covers every subdomain and protocol and is the better analytical unit. A URL-prefix property covers exactly one origin. Verify both if you can: some API surfaces behave differently between them.

**TRAP:** service-account API access can succeed against a URL-prefix property and return 403 against the domain property of the same site, or vice versa, depending on how the identity was granted. If an API call 403s, try the other property form before assuming the credentials are wrong.

**Verification methods**, best first: DNS TXT record (survives site rebuilds, covers the whole domain), then a file at the root, then a meta tag, then the analytics or tag-manager association. Prefer DNS. Keep a record of which method is in use, because a site migration that drops a root file silently unverifies the property.

**Permission levels.** Read access is enough for performance data and URL inspection. **The Indexing API requires the calling identity to be an owner of the property, not merely a full user.** This is the single most common reason instant indexing fails while everything else works.

## 4.2 Programmatic access: the service-account pattern

1. Create a cloud project. Enable the Search Console API, the Indexing API, and the Analytics Admin and Data APIs.
2. Create one service account. Download one key file. Reuse this identity for search console, indexing, and analytics: fewer identities, fewer permission surprises.
3. Store the key file outside any repo, in a fixed path. Point every tool at that same path.
4. Grant the service-account email: owner on the search-console property, and at least viewer on the analytics property. Grant editor on analytics only if you intend to write config through the API.
5. Record the exact scopes each task needs. Read-only search console, analytics read-only, analytics edit, and indexing are separate scopes.

**HARD RULE: bypass any wrapper for large analytical pulls.** Tool wrappers return every row into your working context, which makes a multi-thousand-row query impossible and an even moderate one expensive. Call the REST endpoint directly and analyze locally, printing only the summary.

**Skeleton for a bulk performance pull** (any language; the shape is what matters):

```
POST https://searchconsole.googleapis.com/webmasters/v3/sites/{URL-ENCODED-PROPERTY}/searchAnalytics/query
{
  "startDate": "YYYY-MM-DD",
  "endDate":   "YYYY-MM-DD",
  "dimensions": ["query"],            // or page, country, device, date
  "rowLimit": 25000,                   // hard cap; page with startRow
  "startRow": 0,
  "dataState": "final",               // or "all" to include fresh partial data
  "dimensionFilterGroups": [{"filters":[
      {"dimension":"country","operator":"equals","expression":"usa"}]}]
}
```

Notes that save hours:

- The property must be percent-encoded in the path.
- `rowLimit` caps at 25,000. Page with `startRow` until a short page comes back.
- Useful dimensions: `query`, `page`, `country`, `device`, `date`, `searchAppearance`. `searchAppearance` cannot be combined with most others and does **not** expose AI-answer surfaces.
- Save large responses to disk as JSON and parse from disk. Do not stream thousands of rows through anything with a context limit.

**HARD RULE: quarantine machine-shaped queries before computing any CTR or position average.** Real search-console data contains a growing volume of prompt-like strings that are not human searches: length over ~90 characters, containing quote characters, starting with a dash or backslash, matching patterns like "act as", "site:", "prompt:", "generate N", scripts outside your market's writing system, or containing currency-and-magnitude patterns. These sit at artificially strong positions and will corrupt every average. In one real dataset this was 757 of 13,730 queries.

## 4.3 Sitemap configuration

**Structure.** One sitemap index at the root, one child sitemap per post type, plus taxonomy and author sitemaps only if those archives are genuinely indexable and useful. Images inside the page sitemaps rather than a separate image sitemap.

**Per-type toggles.** Every SEO plugin exposes a per-post-type sitemap switch and a per-taxonomy switch. The naming pattern is stable enough to audit programmatically: type switches look like `pt_<type>_sitemap`, taxonomy switches like `tax_<taxonomy>_sitemap`, with parallel keys for an HTML sitemap. **Audit these as a set.** The classic failure is a new custom post type that is public, linked, and completely absent from every sitemap because the toggle defaulted off. Symptom: the child sitemap URL returns 404 and the URLs appear in no sub-sitemap.

**Settings worth pinning:**

- Entries per page: a few hundred to keep files small and diffable.
- Include images: on. Include the featured image separately only if it is not already in the body.
- Exclude low-value roles from the author sitemap.
- Exclude specific known-junk IDs by ID rather than by hacking templates.
- Author sitemap: on only if author archives are indexable and there is a real author entity behind them.
- Taxonomy sitemaps: off by default. Thin tag archives are crawl-budget pollution.

**Verification:** fetch the index, fetch every child, assert each returns valid XML with a plausible URL count, and diff the union of sitemap URLs against your crawl of the site. Anything in the crawl but not the sitemap, or in the sitemap but returning non-200, is a defect.

## 4.4 Indexing directives and title/meta defaults

Configure defaults once per post type instead of setting them per page:

- **Global robots**: index, follow, with `max-snippet:-1`, `max-image-preview:large`, `max-video-preview:-1`. These three enable full snippet and image display.
- **Per-type title pattern** and **description pattern** using the platform's variables, so an unedited page still gets a sane title.
- **Per-type default structured-data type**: article type for blog posts, none for utility pages, product for products, and so on.
- **Attachment pages: noindex, and redirect attachment URLs to the parent or to the file.** Attachment pages are pure duplicate content.
- **Tag archives: noindex** unless they are curated hubs with real copy.
- **Date archives: disabled or noindex.**
- **Search results and internal search pages: noindex.**
- **Empty taxonomy archives: noindex.**
- **Author archives: index only if single-author or if each author is a genuine entity with a real profile.** Otherwise noindex. Author archives at 0% indexation while everything else indexes fine is a signal the archive should be noindexed rather than fixed.
- **Paginated subpages**: index but with self-referencing canonicals; do not canonicalize page 2 to page 1.

## 4.5 robots.txt

A workable default, adapted per site:

```
User-agent: *
Allow: /wp-admin/admin-ajax.php        # or the equivalent async endpoint

# Admin and system paths
Disallow: /wp-admin/
Disallow: /wp-content/plugins/
Disallow: /wp-content/themes/

# Internal search: infinite low-value URL space
Disallow: /?s=
Disallow: /search/

# Feeds: duplicate content
Disallow: /feed/
Disallow: */feed/

# Generic pagination parameters only. Do NOT block author/blog/category pagination.
Disallow: /*?paged=
Disallow: /*?page=

# Keep genuine entity hubs crawlable, even if a broader rule would catch them
Allow: /author/<primary-author>/

# Thin tag archives
Disallow: /tag/

# Do not expose the user enumeration endpoint
Disallow: /wp-json/wp/v2/users

Sitemap: https://<SITE>/sitemap_index.xml
```

**HARD RULE: check robots.txt for rules that block your own entity pages.** A blanket `Disallow: /author/` blocks the single most important E-E-A-T asset on the site. Add an explicit `Allow` for the real author path.

**AI crawlers.** Decide deliberately and document the decision. If you want to be cited by answer engines, allow the AI crawlers explicitly and verify with a request using each crawler's user agent that you get a 200 and readable text. Blocking them is a legitimate choice, but it is incompatible with an AEO strategy, and half-blocking (allowing one, blocking another) produces inconsistent citation behavior that is very hard to diagnose later.

## 4.6 Instant indexing

Two independent mechanisms; use both.

**Indexing API (Google).** Requires owner permission and the API enabled on the project. Daily quota is typically 200 URLs. Officially prioritized for job postings and broadcast events, but it processes all page types and is a meaningful nudge. Batch submissions and record the response for every URL.

**IndexNow (Bing, Yandex, Seznam, Naver).** A key file hosted on the site authorizes submissions.

```
POST https://api.indexnow.org/IndexNow
Content-Type: application/json; charset=utf-8
{
  "host": "<SITE>",
  "key": "<32-char-key>",
  "keyLocation": "https://<SITE>/<32-char-key>.txt",
  "urlList": ["https://<SITE>/page-1/", "..."]   // up to 10,000
}
```

- HTTP 200 means validated and accepted. 202 means received but the key is not yet validated.
- **TRAP: the key file's location scopes which URLs it authorizes.** A key hosted in a media-upload subdirectory only authorizes URLs under that subdirectory; submitting any other path returns 422. **The key file must be at the site root.** If the CMS cannot place a file at the root, serve it from a code hook that returns the key content at the root path with a 200.
- Many SEO plugins have an IndexNow module that submits automatically on publish. Enable it, and keep the manual path for bulk resubmissions.

**Search-engine-specific submission APIs.** Bing Webmaster exposes a batch URL submission endpoint with generous daily and monthly quotas. Query the quota endpoint before a large batch. Success is an HTTP 200 with a null payload, which looks like a failure if you are checking for a body.

**What instant indexing does and does not do.** It is a crawl notification. It does not create ranking, does not fix thin content, and does not substitute for internal links. Pages resubmitted repeatedly while still showing "discovered, currently not indexed" have a link-equity problem (2.4), not a submission problem.

## 4.7 Indexing diagnostics

Use the URL inspection API to classify every URL in a problem set into:

| State | Meaning | Fix |
|---|---|---|
| Submitted and indexed | Healthy | None |
| Crawled, currently not indexed | Seen, judged not worth indexing | Content quality, duplication, or thinness |
| Discovered, currently not indexed | Known but never crawled | Internal links, crawl budget |
| URL is unknown | Not discovered at all | Sitemap plus internal links plus submission |
| Excluded by noindex | Directive | Check the directive is intentional |
| Duplicate, alternate page with canonical | Consolidated elsewhere | Check the canonical is the page you want |
| Soft 404 | Thin or empty, or a redirect to an irrelevant target | Fix content, or redirect to a genuinely equivalent page |

**A redirect to a topically unrelated page is a soft 404,** not a save. Redirecting everything to the homepage is the classic version of this mistake.

## 4.8 Bing and the second engine

Do not treat the second engine as a rounding error. It has its own webmaster tools with data the primary engine does not expose:

- **Crawl stats and crawl issues** at a granularity that helps diagnose infrastructure problems.
- **Keyword research and related keywords** independent of the primary engine's tool.
- **AI-answer performance**: a report measuring **citations in AI answers** rather than clicks, grouped by "grounding query" and classified by intent (informational, commercial, comparison, planning, research) and topic cluster. This is currently the only first-party window into answer-engine citation behavior, and it should drive topic selection alongside the primary engine's query data.
- Site move notification when you migrate domains.
- Query parameter handling and URL blocking controls.

**TRAP:** some wrapper tooling around webmaster APIs mis-types responses (returning a list where a dict is expected) and throws. When a wrapper fails, call the underlying endpoint.

## 4.9 404 monitoring and crawl-budget hygiene

- Turn on 404 monitoring in the SEO layer, in simple mode (log the URL, not every request detail), with a bounded log size and query parameters ignored.
- Review weekly. Every recurring 404 is either a redirect you owe someone or an internal link you need to fix.
- **Investigate root causes, not symptoms.** For each broken URL, determine: does traffic come from search, from a referrer, or direct? Did the URL ever exist (check an internet archive index)? Which live pages still link to it? Only then choose between publishing the missing page, redirecting, or letting it 404.
- Crawl-budget pollution audit: count indexed URLs that are parameter variants, paginated archives, tag archives, attachment pages, and internal search results. Each is a page the crawler spends budget on instead of your money pages.

## 4.10 Verification for Part 4

- Property verified by DNS, sitemap submitted, zero errors, and the submitted-versus-indexed counts are known.
- Service account can pull performance data and inspect a URL.
- A test URL submitted to both indexing mechanisms returns success.
- The key file is at the root and returns 200.
- Every public post type appears in the sitemap index.
- robots.txt blocks nothing you want indexed, and explicitly allows entity hubs.
---

# Part 5. Analytics: the full measurement specification

This part is deliberately the most detailed in the manual, because analytics is the layer that decides whether every other layer can be judged. It is written so that a second, third, or tenth property can be configured identically without thinking, and so that any inherited property can be audited against the same specification. Sections 5.1 to 5.9 are the build. Section 5.10 is the 50-point audit, written as pass criteria so the output is a defect list rather than an opinion.

## 5.1 Account and property structure

- **One account per organization.** One property per **site**, not per section, not per environment.
- **One web data stream per property.** Multiple streams for the same site produce duplicated sessions.
- Record for the register: account ID, property ID, stream ID, measurement ID, property creation date, time zone, currency, industry category, service level.
- **Time zone and currency are effectively permanent.** Changing the time zone shifts every historical day boundary and creates a discontinuity in every trend chart. Set them correctly on day one, in the reporting time zone the business actually uses.
- **Property type** should be the ordinary type unless you have a specific reason for a subproperty or roll-up, which requires the paid tier.

Example of a healthy record, in the exact shape the Admin API returns:

```
name:             properties/<PROPERTY_ID>
parent:           accounts/<ACCOUNT_ID>
displayName:      <site-name>
industryCategory: TECHNOLOGY
timeZone:         America/Los_Angeles
currencyCode:     USD
serviceLevel:     GOOGLE_ANALYTICS_STANDARD
propertyType:     PROPERTY_TYPE_ORDINARY
```

## 5.2 The 60-minute new-property configuration checklist

Do these in order. Each line is a setting that exists in the admin UI and is readable through the Admin API.

1. **Create property.** Set name, time zone, currency, industry.
2. **Create one web data stream.** Note the measurement ID (`G-XXXXXXXXXX`) and the numeric stream ID; you need the numeric one for API calls.
3. **Enhanced measurement.** Turn on the events you actually want and know the shape of. The full field set:
   - `streamEnabled`
   - `scrollsEnabled` (fires at 90% depth)
   - `outboundClicksEnabled`
   - `siteSearchEnabled` plus `searchQueryParameter` (a comma-separated list; `q,s,search,query,keyword` is a sane default) and optional additional query parameters to capture
   - `videoEngagementEnabled` (embedded video start, progress, complete)
   - `fileDownloadsEnabled`
   - `pageChangesEnabled` (history-based page changes for single-page apps)
   - `formInteractionsEnabled` (form start and submit)
4. **Data retention.** Set event data retention and user data retention to the maximum the tier allows (typically fourteen months on the free tier), and enable reset on new activity. The default of two months silently destroys year-over-year analysis.
5. **Google signals.** Off unless you have a demographic or cross-device need and a lawful basis. It adds thresholding that hides rows in reports.
6. **Data redaction on the stream.** See 5.5.
7. **Internal traffic filter.** Define an internal-traffic rule matching your office and VPN IP ranges, then set the filter to active. A defined rule that is left in testing mode filters nothing.
8. **Unwanted referrals.** Add payment processors, auth providers, and your own subdomains that should not start new sessions.
9. **Cross-domain measurement.** If the visit spans domains (marketing site plus app plus docs), configure it, or every hop starts a new session and attribution resets.
10. **Key events.** See 5.3.
11. **Custom dimensions.** See 5.4.
12. **Reporting identity.** Blended or observed. Pick one and document it, because switching it changes every historical user count in reports.
13. **Attribution settings.** Choose the model and the lookback windows deliberately, and write the choice down with the date. A silent change makes two periods incomparable.
14. **Session timeout.** Leave it at the default unless there is a specific reason. Changing it changes every session-based metric, including the conversion rate.
15. **Custom channel group.** Build one that names the channels this business actually has, including a rule that captures AI-assistant referrals, which the default grouping scatters across referral, direct, and unassigned.
16. **Developer traffic filter.** Activate it if a debug parameter is used against production.
17. **Link the search console property** and the ads account (with auto-tagging on, and manual tagging off so the two do not fight).
18. **Enable the warehouse export** if volume or retention justifies it. The retention ceiling is a hard data loss otherwise.
19. **Audiences.** Create only the ones that have a stated purpose and a consumer.
20. **Grant API access** to the service account, at the permission level the automation genuinely needs.
21. **Verify in the debug view** that a real page view arrives, with the expected parameters, from a real browser session, and that a real conversion completes end to end.

## 5.3 Key events (conversions)

**HARD RULE: a key event must represent a business outcome, not a page load.** A property whose only key event is a default ecommerce event that never fires is a property with no conversion data at all, and this is extremely common on non-ecommerce sites.

The Admin API shape:

```
keyEvents: [
  { eventName: "purchase",     countingMethod: "ONCE_PER_EVENT" },
  { eventName: "demo_booked",  countingMethod: "ONCE_PER_SESSION", custom: true, deletable: true }
]
```

- `ONCE_PER_SESSION` for lead and enquiry events, so one person hammering refresh does not create ten conversions.
- `ONCE_PER_EVENT` for transactions and for genuinely repeatable actions.
- Remove or ignore default key events that never fire; leaving them makes the conversion column look populated when it is empty.

**Recommended key-event set for a B2B site**, in priority order:

| Event | Trigger | Counting | Notes |
|---|---|---|---|
| `demo_booked` | Thank-you page view after the demo form | Once per session | The single most important number on the site |
| `generate_lead` | Any gated asset submission | Once per session | Ebook, whitepaper, webinar registration |
| `sign_up` | Account creation | Once per session | Often needs an app-side event |
| `contact` | Contact form submit | Once per session | |
| `file_download` | Ungated PDF download | Once per event | Enhanced measurement provides it |
| `click_primary_cta` | Click on the main CTA | Once per session | Diagnostic, not a conversion; helps find where intent dies |

**Event create rules** turn an existing event into a named event without touching site code. The rule shape:

```
destinationEvent: "demo_booked"
eventConditions:
  - { field: "event_name",    comparisonType: "EQUALS",                  value: "page_view" }
  - { field: "page_location", comparisonType: "CONTAINS_CASE_INSENSITIVE", value: "/thank-you/" }
sourceCopyParameters: true|false
```

**TRAP:** a rule whose only condition is `event_name EQUALS <something that is not an event name>` will never fire and will sit in the config looking legitimate for years. Audit every rule's conditions against the real event names in the event report.

**Per-form thank-you pages are the cheapest reliable conversion tracking there is.** One thank-you URL per form, each with its own event create rule, gives clean per-offer conversion data with zero code. Set them noindex.

## 5.4 Custom dimensions and metrics

Most properties have none and should have several. Register them as event-scoped or user-scoped custom dimensions:

| Dimension | Scope | Why |
|---|---|---|
| `page_type` | Event | Report by page type from Part 2, not by URL pattern guessing |
| `content_cluster` | Event | Roll up a topic cluster's performance |
| `form_id` / `form_name` | Event | Distinguish which form produced a lead |
| `author` | Event | Author-level content performance |
| `logged_in` | User | Separate customers from prospects |
| `plan_tier` | User | If the app can pass it |
| `ab_variant` | Event | Any experiment |

Register the dimension **before** you start sending the parameter, or the first weeks of data are unqueryable. Dimension names are limited in count, so plan the set rather than adding ad hoc.

## 5.5 Data redaction and parameter hygiene

The equivalent of the old "exclude URL query parameters" setting lives on the data stream:

```
/dataStreams/<STREAM_ID>/dataRedactionSettings
  queryParameterRedactionEnabled: true
  queryParameterKeys: [ ...up to 30 keys, not case sensitive... ]
```

**What it actually does, and this matters:** it replaces each listed parameter's **value** with `(redacted)`. It does not strip the key. So `?x=1&nonitro=1&utm_source=google` becomes `?x=(redacted)&nonitro=(redacted)&utm_source=google`. Campaign parameters are untouched, so attribution is safe. It applies only to `page_location`, `page_referrer`, `page_path`, `link_url`, `video_url`, and `form_destination`.

**Consequence: redaction consolidates URL variants, it does not remove sessions.** If a scraper is inflating organic sessions with cache-bypass parameters, redaction collapses fifty phantom URLs into one string per page but leaves the session count inflated. To actually exclude them you need either a client-side guard that does not fire the tag when those parameters are present, or an event edit rule that stamps an internal-traffic flag which the internal-traffic filter then excludes.

**Parameters worth redacting on almost every site:** cache and optimiser bypass flags, print and preview flags, builder and template preview parameters, session and trace identifiers, and any parameter your own tooling appends when fetching clean HTML.

**TRAP: API writes to this settings object require editor permission.** A viewer-level service account can read every admin object and gets a 403 on any patch. Read via API, write via the UI, or grant editor deliberately.

## 5.6 Tag management and consent

- **One container, one measurement path.** Duplicate tags (a plugin-injected tag plus a container tag plus a hard-coded tag) inflate users and sessions and produce impossible new-user percentages. If new users sit at 95 to 98% of all users, suspect duplicate measurement before you suspect the audience.
- **Consent mode.** A consent banner that does not emit a consent signal is cosmetic. The default state must be set **before** the measurement tag loads, region-aware, all-denied for the regions that require it, and updated on accept or reject.
- **TRAP: the optimiser delays the consent script.** If the consent script is loaded through a "delay JavaScript until interaction" mechanism, it runs after the tag it was supposed to gate. Exclude consent scripts from delay, defer, and minification.
- **Verify at runtime, not in the interface.** Open the network panel, find the measurement request, and read the consent-state parameter. It should show a denied state before consent and a granted state after acceptance. Tag-assistant plus the debug view plus that parameter is the only proof that works.
- **Consequence of a missing default:** analytics collects fully (so traffic data is intact), but the compliance position is false, and any future ads integration will undercount conversions in consent regions while remarketing audiences silently fail to build.

## 5.7 Analytics data hygiene: the five distortions

These are the specific ways analytics lies, all observed in real data.

1. **Bot and scraper traffic wearing a search referrer.** Symptom: a cluster of URLs with cache-bypass parameters, concentrated in one channel and absent from every other channel. Proof it is synthetic: one of the affected paths is a noindex page, which cannot receive organic search traffic. Real measured share in one case was 14.4% of organic sessions; an earlier, sloppier estimate on a different window said 35%. **Always split landing pages on a parameter regular expression before quoting any organic growth number.**
2. **Campaign parameter pollution from internal links.** Internal links carrying campaign parameters restart attribution mid-session. Audit internal links for campaign parameters and strip them.
3. **Malformed campaign values.** A single mistyped source value creates a phantom channel. Audit the source and medium value list monthly; anything that is not in your documented taxonomy is a defect.
4. **"(not set)" landing pages.** Usually a measurement race on first pageview or a tag firing before the page path is available. If it exceeds a few percent, investigate.
5. **Channel misclassification.** Answer-engine referrals may land in referral, direct, or an unnamed channel depending on how the property groups them. Create a custom channel group that captures AI assistants explicitly, because that traffic is small, high-intent, growing, and invisible if you do not name it.

## 5.8 Programmatic analytics access

- The Admin API (property, streams, key events, custom dimensions, rules, retention, redaction) and the Data API (reports) are separate. Both are needed.
- Read paths used in this manual, for a property `properties/<ID>`:
  - `/dataStreams`, `/keyEvents`, `/customDimensions`, `/customMetrics` on the stable version
  - `/dataStreams/<STREAM_ID>/dataRedactionSettings`, `/eventCreateRules`, `/enhancedMeasurementSettings`, `/googleSignalsSettings`, `/dataRetentionSettings` on the alpha version
- Reporting requires at least one dimension; a metrics-only request errors.
- Date ranges are passed as a structured list of start and end dates, not as separate start and end flags. Relative expressions like `28daysAgo` and `today` are accepted.
- Sort by passing an order-by structure naming the metric and a descending flag.
- Useful default dimension set: `landingPagePlusQueryString`, `sessionDefaultChannelGroup`, `sessionSource`, `sessionMedium`, `pagePathPlusQueryString`, `pageReferrer`.
- Multiple date ranges in one call gives you period-over-period without two round trips.

## 5.9 Companion measurement tools

- **Session recording and heatmaps.** Use for qualitative diagnosis of a specific page, not as a traffic source of truth. Watch for interface-breaking JavaScript errors; a crash on the primary conversion page is a priority-zero bug that no analytics dashboard will surface.
- **Visitor identification tools.** Configure the ideal-customer-profile filter, or the report becomes noise. In one real audit, only 16% of identified visitors matched the buyer profile: 83% held non-buyer job titles and 71% were in non-technical industries. That is both a filter problem and a content-targeting problem.
- **Uptime and performance monitoring.** Cheap, and it catches the class of problem that makes every other metric drop at once.

## 5.10 The analytics configuration audit

Run this on any property you inherit, and again quarterly. It is written as pass criteria, so the output is a defect list rather than an opinion.

**How to run it.** Read every settable object through the Admin API (5.8), which is faster and more complete than clicking through the interface and leaves an artifact you can diff next quarter. Three things the API cannot tell you and which must be checked in a browser: how many measurement tags actually fire on a page load, whether the consent signal changes when consent is granted, and whether a real conversion completes end to end. Do those three manually on a real page, in a real browser, in a normal (non-logged-in) session.

**Severity rating to apply to each finding.** Critical means the data is wrong or missing and every downstream report is unsafe. High means an important segment or outcome cannot be measured. Medium means analysis is harder than it needs to be. Low means hygiene.

### 5.10.1 Account, property, and stream

| # | Check | Pass criterion | Common failure | Severity |
|---|---|---|---|---|
| 1 | Property count for this site | Exactly one property receives production traffic | Two properties collecting in parallel, reports disagree, nobody knows which is canonical | Critical |
| 2 | Data stream count | One web stream per site | A second stream created during a redesign and never removed | Critical |
| 3 | Measurement tag count on a page | Exactly one collection request per page view | A plugin tag, a container tag, and a hard-coded tag all firing; users and sessions inflated | Critical |
| 4 | Time zone | Matches the reporting time zone the business uses | Left at the default, so every daily figure is shifted and year-over-year has a discontinuity where it was changed | High |
| 5 | Currency | Matches the billing currency | Revenue reported in the wrong unit | High |
| 6 | Industry category | Set | Benchmarks unavailable | Low |
| 7 | Property naming | Names the site and the environment | Three properties called "GA4" and nobody knows which is staging | Low |
| 8 | Access list | Only current people and services, with the minimum role each needs | Departed staff and a shared login still hold edit rights | High |
| 9 | Service account access | Present, with the level the automation actually needs | Read-only where writes are required, so config drifts back to manual | Medium |

### 5.10.2 Data collection

| # | Check | Pass criterion | Common failure | Severity |
|---|---|---|---|---|
| 10 | Enhanced measurement | Each sub-event deliberately on or off, and the search parameter list matches the site's real search parameter | Site search on with the default parameter list while the site uses a different one, so search data is empty | Medium |
| 11 | Page-change tracking | On for any single-page application | Off, so all app views collapse into one page view | High |
| 12 | Cross-domain list | Every domain in the real visit path is listed | The app or checkout domain missing, so every hop starts a new session and attribution resets to direct | Critical |
| 13 | Unwanted referrals | Payment providers, auth providers, and own subdomains excluded | A payment provider appears as a top traffic source and steals conversion credit | High |
| 14 | Internal traffic rule | Defined **and** the filter set to active | Rule defined, filter left in testing mode, which filters nothing | High |
| 15 | Developer traffic filter | Active if a debug parameter is used in production testing | Test sessions counted as real | Medium |
| 16 | Session timeout | Deliberate, usually the default | Set to an extreme value during an experiment and never reverted, which changes every session metric | Medium |
| 17 | Data retention | At the maximum the tier allows, reset on new activity enabled | Left at the shortest option, so year-over-year exploration is impossible and the data is already gone | High |
| 18 | Google signals | Deliberate. Off unless there is a need and a lawful basis | On by default, adding thresholding that hides rows in reports without saying why | Medium |
| 19 | Data redaction | On, with the junk-parameter list, and the semantics understood | Assumed to remove bot sessions when it only replaces parameter values | High |
| 20 | IP or geo handling | Matches the privacy commitment made in the policy | Policy promises something the configuration does not do | High |

### 5.10.3 Events and outcomes

| # | Check | Pass criterion | Common failure | Severity |
|---|---|---|---|---|
| 21 | Key events exist | At least one key event represents a real business outcome | The only key event is a default ecommerce event that has never fired, so the conversion column is structurally empty | Critical |
| 22 | Key events fired recently | Every key event has data in the last 7 days | A conversion that broke when a form was replaced, unnoticed for months | Critical |
| 23 | Counting method | Once per session for leads, once per event for transactions | Lead events counted per event, so one refresh-happy visitor produces ten conversions | High |
| 24 | Event create rules | Every rule's conditions match real event names and real values | A rule whose condition can never be true, sitting in the config looking legitimate | High |
| 25 | Event naming | One convention, lower case with underscores, no near-duplicates | `Demo_booked`, `demo_booked`, and `book_demo` all present, splitting the same outcome three ways | Medium |
| 26 | Event volume ceiling | Distinct event names well under the property limit | Unbounded event names generated from page titles, which will hit the cap and silently drop data | High |
| 27 | Parameter cardinality | No high-cardinality value sent as an event parameter without a plan | Session identifiers as parameters, which explode dimension cardinality and produce "(other)" rows | Medium |
| 28 | Form and download tracking | Either enhanced measurement or explicit events, not both for the same action | Double-counted submissions | Medium |
| 29 | Thank-you page conversions | One thank-you URL per form, each noindexed | One shared thank-you page, so no offer can be attributed | High |
| 30 | Ecommerce events | The full purchase sequence present and internally consistent | Purchase without item detail, so product reporting is empty | High |

### 5.10.4 Dimensions, reporting, and integrations

| # | Check | Pass criterion | Common failure | Severity |
|---|---|---|---|---|
| 31 | Custom dimensions | Registered for the parameters actually being sent, and registered before collection started | Parameters collected for months with no registered dimension, so the history is unqueryable | Medium |
| 32 | Dimension count | Comfortably under the property limit | Limit reached, so a genuinely needed dimension cannot be added | Medium |
| 33 | Reporting identity | Chosen deliberately and documented | Switched later, changing every historical user count with no note in any report | Medium |
| 34 | Attribution settings | Model and lookback windows deliberate and documented | Compared against another period after a silent model change | Medium |
| 35 | Channel grouping | A custom group that names the channels this business cares about, including AI assistant referrals | AI-assistant traffic scattered across referral, direct, and unassigned, so a growing segment is invisible | Medium |
| 36 | Search Console link | Linked, and the linked property is the one that has the data | Unlinked, so query data never appears alongside behaviour | Medium |
| 37 | Ads links | Linked if ads run, with auto-tagging on | Manual tagging plus auto-tagging fighting each other | High |
| 38 | Warehouse export | Enabled if the volume or retention need justifies it | Not enabled, so the retention ceiling is a hard data loss | Medium |
| 39 | Audiences | Only ones in use, each with a stated purpose | Dozens of abandoned audiences, none used, all still processing | Low |
| 40 | Explorations and reports | The default report set trimmed to what the team reads | Nobody trusts the reports because nobody knows which are maintained | Low |

### 5.10.5 Privacy and data quality

| # | Check | Pass criterion | Common failure | Severity |
|---|---|---|---|---|
| 41 | Consent signal | The consent state in the collection request changes when consent is granted | A banner that emits no signal at all, so the compliance position is false | Critical |
| 42 | Consent script load order | The consent default runs before the measurement tag | The consent script delayed by an optimiser until user interaction, firing after the tag it should gate | Critical |
| 43 | Personal data in parameters | No email addresses, names, or identifiers in page paths or event parameters | Personal data in a query string, which is both a policy breach and a data-processing violation | Critical |
| 44 | Privacy policy alignment | The policy describes what is actually collected | Policy written before the current stack | High |
| 45 | Bot and parameter pollution | Landing pages split on the junk-parameter pattern show no unexplained cluster | A scraper inflating one channel by double digits, quoted in board reports as growth | Critical |
| 46 | New-user share | Plausible for the business, typically well under 90 percent | 95 percent or higher, which almost always means duplicate measurement or a cookie problem | High |
| 47 | "(not set)" share | Low single digits at most, on any dimension you rely on | A quarter of landing pages unattributable, usually a tag-timing race | High |
| 48 | Campaign parameter hygiene | Every source and medium value matches a documented taxonomy | One mistyped value creating a phantom channel; internal links carrying campaign parameters and restarting attribution mid-session | High |
| 49 | Traffic continuity | No unexplained step change in sessions on any single day | A step change on a deploy date that nobody investigated | High |
| 50 | Debug verification | A real conversion, performed manually, appears in real time and in the debug view | Nobody has ever tested the conversion path end to end | Critical |

### 5.10.6 The audit output

Report it as a table of defects, not as a description of the setup: check number, finding, severity, evidence (the API response or the screenshot), fix, owner. Then a one-paragraph verdict that answers the only question the reader has: **can the numbers in the current reports be trusted, and if not, which ones.**

Re-run the same audit after the fixes, and keep both artifacts. Two dated exports of the configuration objects make the next audit a diff instead of a re-derivation.

## 5.11 Verification for Part 5

- Exactly one measurement tag fires on a page load. Prove it by counting the collection requests.
- The key events list contains at least one event that fired in the last seven days.
- Redaction is on with the correct key list, verified by reading the settings object back.
- Retention is at the maximum.
- A test conversion, performed manually end to end, appears in real time.
- Consent state visibly changes in the collection request when consent is granted.
- The internal traffic filter is active, not in testing.
- The 50-point configuration audit in 5.10 has been run, and every Critical finding is closed.
---

# Part 6. Content operations

## 6.1 Keyword research and demand gating

**Classify every keyword by buyer intent before doing anything else.** The four buckets, in descending commercial value for a B2B site: transactional (demo, pricing, buy), commercial investigation (best, vs, alternatives, review, comparison), problem-aware informational (how to fix, why does), and category informational (what is). Volume is inversely correlated with value; do not let a big number choose your roadmap.

**The impressions-descending cutoff technique.** To separate "we have zero visibility" from "we rank but nobody clicks", pull every query the site receives sorted by impressions descending, and compare that list against your target list. A target absent from the list entirely is a visibility problem: no page exists or no page is eligible. A target present with impressions but no clicks is a position or a snippet problem. These have completely different fixes and are constantly confused.

**Cross-check page existence before trusting an absence.** A keyword with no data may simply have no page. Check the site before diagnosing the market.

**HARD RULE: never fabricate or assume a volume figure.** If you cannot verify it, either get it from a tool with a date attached, or state that it is unverified.

**Demand-gate every build.** Before creating any page or splitting any article, attach a real number: impressions over a defined window, average position, and the query set. Real example of the discipline working: a proposal to split one long article into three was tested against ninety days of query data. One sub-topic had 398 impressions, two had zero. Only the one with demand was built. The other two would have been filler with a scaled-content risk attached.

**Cannibalization check before proposing any new page.** The weak version is comparing titles and keywords. The strong version: run both queries (the existing page's target and the proposed new topic) against a live answer engine and compare the answers **and the cited sources**. Heavy overlap means one page already covers it: revamp rather than split. Genuinely different answers and sources mean a real new page.

## 6.2 The topic cluster model

- One **pillar** page per cluster, targeting the head term, linking to every spoke.
- **Spokes** target long-tail and question variants, and each links back to the pillar.
- A cluster underperforms in one of three distinguishable ways, and each has a different fix:
  1. **Not indexed.** Link equity or discovery problem (2.4).
  2. **Indexed, no impressions.** Targeting problem: the page is not about the query anyone types.
  3. **Impressions, no clicks.** Snippet, intent-mismatch, or the answer is being captured in the results page itself.
- **Gating criteria before scaling any templated page family:** the template must have proven itself on at least three manually built pages that rank; each generated page must contain genuinely unique substance (real data, real scenarios, real regulations), not permuted boilerplate; and there must be a demand number per page. Scaling a template that has never ranked multiplies a failure.

## 6.3 The blog production standard

This is the workhorse type. The full path, in order.

**Step 1. Study the standard.** Open two live reference posts that the stakeholder has praised, and note their exact structure and image treatment before writing anything.

**Step 2. Check the live state of the target.** If revamping, fetch the current content with the edit context, the featured image, in-body images, publish date, and status.

**Step 3. Structure.** The house shape:

1. Featured image
2. A bold `TL;DR:` paragraph. Two to four sentences, self-contained, containing one real cited statistic. This is the block answer engines lift.
3. A `Quick answers` section: three bold questions each followed by a direct answer of 40 to 60 words.
4. Body, with **question-phrased H2s** and a direct answer in the first two or three sentences of each section.
5. A real in-body photograph, placed after the quick answers.
6. Varied inline data visualizations spread through the whole post, including the second half.
7. One styled, contextual CTA box at roughly 75 to 85% depth.
8. FAQ block.
9. Bottom line.
10. Numbered sources list.

**Step 4. Research and sourcing.** The strictest rules in the manual:

- Real statistics only. Never invent, never estimate and present as measured.
- **Every external domain cited exactly once per article.** Deduplicate hard.
- **Introduce new authoritative domains on every post.** Recycling the same five sources across a library is a visible pattern and a weak signal.
- Acceptable authorities: major press, research and analyst firms, academic and government sources, standards bodies, and large-vendor engineering research.
- **Do not cite a direct competitor's blog as an authority.** Naming and analysing competitors **in the content** of a blog is fine and is often the point; citing them as the source of truth is not.
- **Verify every URL returns 200 before publishing.** A 200 is not sufficient on its own: check the response is a real document, because some pages return 200 with an empty JavaScript shell and no content. A human clicking it will see nothing.
- External links get `rel="noopener nofollow"`, with one deliberate exception: the single most authoritative source per post can be dofollow.
- Attribute analyst and expert quotes by name and title.

**Step 5. Images.**

- In-body images are **real photographs** of the actual subject, never flat vector or cartoon illustrations.
- Every image must be **unique across the library**. Keep a registry file of used image filenames and check it before choosing. Avoid over-used stock series.
- Pick the literal subject, not the generic genre. A person at a laptop tells the reader nothing; a code inspector screen, a checklist, a chatbot interface, or a records system tells them what the article is about.
- Keyword-relevant file name before upload, plus alt text containing the focus phrase, plus title and caption.
- Convert to a modern compressed format at a sane quality (roughly 1280 wide, tens of kilobytes).
- No photo-credit captions on stock images.
- Featured image is a separate asset from every in-body image.

**Step 6. Data visualizations.**

- Author at the **content column width**, not on a wide canvas. A wide graphic scaled down to fit the column shrinks its labels below the body text size and looks broken. Target roughly a 760 unit wide viewport with labels around 13 to 15 units, values 15 to 20, and section headers 22 to 23.
- **Vary the type across a post and across the library:** horizontal stat callouts, ring or donut, two-by-two quadrant, horizontal timeline, comparison matrix, line or area, numbered vertical flow.
- **Horizontal multi-step flows are banned.** Five narrow boxes in a row cannot hold real labels and become unreadable on mobile. Use a vertical numbered flow: full width rows, number circle, title, sub-label, joined by a vertical line.
- Value labels must sit fully inside the drawing area with margin. Caption and source lines go at the bottom with generous clearance and must never overlap content.
- Use real monoline icons, never colored squares standing in for icons.
- Render and inspect at desktop and mobile widths before shipping.
- Critical figures must **also** appear in the surrounding prose, because a number that exists only inside a graphic is invisible to text-based extraction.

**Step 7. On-page scoring gate.** Run a scorer and require a minimum before delivery. The tests that carry real weight:

1. Focus keyword at the **start** of the SEO title.
2. Focus keyword in the meta description (150 to 160 characters) and in the slug.
3. Focus keyword as an **exact phrase inside the first 10% of the content**. Work it into the opening summary naturally. This is the most commonly missed heavy test.
4. Length in the top tier for the format (2,500 words or more for a pillar).
5. Focus keyword in at least one subheading and at least one image alt.
6. **Density 0.5 to 2.5%.** At 2,500 words that is roughly 12 to 15 natural exact-phrase mentions, not two. Distribute across the summary, one quick answer, two or three sections, the solution section, the plan section, the closing, and an image alt. Never push past the ceiling.
7. Three or more internal links plus external links, with one earned dofollow.
8. A number in the title (the year qualifies).
9. Short paragraphs (120 words maximum) and media present in the content.

Deliberately ignore the low-weight trivia (power words, sentiment words, plugin-detected tables of contents). Note that most scorers compute client-side in the editor, so an API-created draft shows its score only when a human opens it.

**Step 8. Keyword placement checklist**, systematically rather than front-loaded only: slug, title tag, H1, intro (primary plus variations), each H2 (a **variation**, not the same phrase repeated), body (synonyms and related terms), image alt, and the conclusion (bookending the H1).

**Step 9. Formatting rules.**

- **No em dashes or en dashes anywhere.** Use commas, periods, colons, or parentheses. Verify with a search of the finished file; this rule is broken accidentally more than any other.
- Minimize hyphens beyond genuine compound terms.
- No decorative arrows, stars, or punctuation strings.
- Banned hype vocabulary: game changer, leverage, robust, seamless, unlock, delve, cutting-edge, next-gen, revolutionize. Replace vague adjectives with measurable facts.
- No quotation marks around ordinary technical terms.
- Never hide key information inside tabs, accordions, or expandable elements. Core answers stay in visible markup.
- Do not hand-write an author byline in the body; the content system already attributes it.
- Never add a visible "last updated" line if the stakeholder has banned it; freshness lives in the post dates and the structured data.

**Step 10. Humanization.** Vary sentence length. Use first person where the publication's voice allows. Include real specifics and worked numbers. Have an opinion. Confident, direct writing measurably outperforms hedged writing for citation, so write plainly about what is genuinely known, which is not a license to overclaim.

**Step 11. Validate.** Automated pass for banned characters, template leakage, unbalanced markup, duplicated words, and byline errors. Then a proofreading pass. If no local grammar engine exists, a language-model proofreading pass returning explicit find-and-replace pairs is an acceptable fallback; apply only genuine corrections and watch for false positives on substrings.

**Step 12. Publish safely.** See Part 8.

## 6.4 CTAs

**HARD RULE: every CTA must be earned by the paragraph above it.** The failure mode that gets flagged by editors is a two-line generic CTA that could sit on any article. A CTA needs:

- A headline naming the specific thing this article's reader now wants.
- One or two sentences explicitly tying the offer to what was just explained, ideally citing a number from the article.
- A verb that describes the action being claimed, not a passive one.
- A visually distinct container, not a bare inline link buried in a paragraph.

Place one styled CTA box at roughly 75 to 85% depth, in addition to the natural closing link. Match the offer to the funnel stage: soft "learn more" style offers on early-funnel informational posts, demo and trial offers on comparison and decision posts. If an offer's rationale is unclear to a reader, cut it entirely rather than leave a CTA nobody understands. An asset that requires real work from the reader (send us your data, run this audit) will draw fewer clicks and better ones; judge it on quality of response, not click count.

## 6.5 Buyer-intent and audience targeting

If only a minority of identified visitors match the buyer profile, the content is the cause as much as the targeting is.

- Default new topics to buyer-intent formats: build versus buy, buyer's guides, migration guides, "best X" roundups, comparisons, and support content for the money pages.
- Add an audience-qualifying signal early in top-of-funnel posts so the wrong reader self-selects out: name the role, name the workflow, speak to the systems that audience actually uses.
- Point internal links at decision-stage pages, not only at other blog posts.
- Stop producing thin news-recap content about unrelated companies. It pulls the wrong audience and is exactly the profile that scaled-content enforcement targets.
- Judge brand and informational posts on reach and citations, not on pipeline. Measure pipeline from decision-stage pages.

## 6.6 Editorial review: the five recurring notes

Real editorial feedback clusters into the same five notes. Pre-empt them.

1. **"The text does not match the title."** If the headline promises a comparison, the body must be the comparison. Background material that outgrows the promise belongs in a separate article. Fix by cutting off-topic sections and replacing them with on-topic depth, not by shortening uniformly.
2. **"Too long, it is a book."** Length is a symptom of two articles sharing a URL. Split on **intent** boundaries, and only where demand data supports each piece. Do not split a single query family into two pages that will then compete.
3. **"It only makes sense to someone who already knows the tool."** Every named entity gets a one-line explanation of what it is and who it is for on first mention. This pulls against "make it shorter", and the honest resolution is to trade off-topic words for explanatory words rather than to cut everything.
4. **"The CTA is lost."** See 6.4.
5. **"That is not the right terminology."** Check the phrase against real query data before defending it. If the term the article is built on has less demand than the alternative, the article is targeting a phrase nobody uses, and a retitle plus a slug change plus a redirect is cheap when the page has no equity to protect.

## 6.7 E-E-A-T and trust

- **Author entity.** A real named author with a profile page, a biography, credentials, a job title, an organization link, and links to external professional profiles. Emit person structured data site-wide, and keep the author archive indexable if the author is real and singular.
- **Organization entity.** Logo as an image object, plus links to the organization's profiles on independent platforms.
- **Never source a customer quote, testimonial, named-customer statistic, or attributed claim from your own live site** and reuse it in different content without the owner explicitly supplying it for that use. Even a real, published quote can be out of date, out of contract, or unapproved for the new context.
- **Honest dates.** Publish and modified dates must reflect real edits. Repeated date bumps without content changes are a detectable deceptive-freshness pattern, and they mislead readers.
- **Competitor policy.** Two different rules that are constantly confused: on product and marketing pages, no competitor mentions and no comparison tables. In blogs and dedicated comparison pages, naming and analysing competitors is expected and is a measurable citation advantage. Never link out to a competitor from marketing copy; hyperlinks go to research and standards sources.
- **Verify product claims against product documentation**, not against your own marketing pages. Marketing over-promises relative to documentation more often than anyone expects, and customer-facing content that describes behavior the product does not have is caught immediately by the people who have the product open.

## 6.8 Search-engine spam policy guardrails

Apply on every content and site task. The categories that matter most to a content operation:

- **Scaled content abuse** is the top risk for anyone generating pages from templates or models. Generated pages must carry genuine original value: real data, real analysis, real specifics. Thin near-duplicates at volume are the exact target.
- **Doorways**: many near-identical pages targeting query permutations that all funnel to one place.
- **Keyword stuffing**: keyword in the H1 is fine, repeating it mechanically is not.
- **Hidden text**: never hide content with zero opacity, off-screen positioning, or matching colors.
- **Sneaky redirects and cloaking**: a legitimate restructure with 301s is fine; showing crawlers different content is not. Fetching a clean copy of your own page for analysis is not cloaking.
- **Link spam**: never buy links or manipulate anchor text. Once a link scheme is neutralized, any ranking benefit it gave is permanently lost, not merely paused. Indexing submissions are not link building.
- **Site-reputation abuse**: third-party or sponsored content hosted on your domain must be moderated and relevant.

Recovery from an enforcement action takes months of re-verification even after the fix. The cheap test: would this page help a person if search engines did not exist?

## 6.9 Internal linking as a tracked program

- Run it as an audit with a tracked sheet, not an ad hoc pass. Columns: source URL, target URL, anchor text, placement context, date added, verified live.
- Priority order for where links should point: money pages first, then pillar pages, then under-indexed content types, then siblings.
- Place links contextually inside prose. Never group them into a link dump.
- Three or more internal links per article, drawn from the live sitemap so you never link to a URL that does not exist.
- After any bulk change, re-verify every link resolves to a 200.
- Under-indexed page types are almost always an internal-linking deficiency; the fix is links from already-indexed pages, not more submissions.

## 6.10 Verification for Part 6

- Every published article passes the scoring gate, the banned-character check, and the source-verification check.
- No image appears on two articles.
- Every article has one contextual styled CTA and three or more internal links.
- Every external citation returned a real document, not just a 200.
---

# Part 7. AEO and GEO: being cited by answer engines

Answer-engine optimization is not a rebrand of SEO. It is a second gate. Traditional search gets a page into the retrieval shortlist; a different set of factors decides which shortlisted page actually gets cited.

## 7.1 The four gatekeepers

From a 252,000-trial forced-choice study across six models (two near-identical pages, one factor changed, which does the model cite). All six models agreed on these four. Miss one and nothing else matters.

1. **Exact topic match, not category match.** The page must be about the specific question asked, not merely adjacent to it.
2. **Name a real number where the question implies one.** Pages that publish a price or a range beat pages that say "contact us", especially in business-to-business. **This conflicts with a no-public-pricing policy, and that conflict is a business decision, not a technical one. Raise it explicitly; do not resolve it unilaterally.**
3. **A genuine, current date visible on the page.** Cheap, and the effect size is large: a recent date beat a six-year-old one by an order of magnitude. This is not a license to fake dates (6.7).
4. **Be retrieved at all.** Not an on-page factor. This is ordinary findability, and there is no point optimizing the other three for a page that never enters the candidate set.

## 7.2 Secondary differentiators

These matter only once the gatekeepers are satisfied:

- Real specifications and technical detail beat vague description.
- Depth beats thin breadth: one deep page beats several shallow permutations of the same idea.
- Evidence and data beat bare assertion.
- **Confident, direct writing beats hedged writing by a very large margin.** Hedging language ("might", "possibly", "could") suppresses citation dramatically.
- **Openly comparing against named alternatives is a citation advantage, not a risk.**

## 7.3 The important corrective: formatting is not the lever

Reformatting a wall of text into tidy sections, headings, and bullets had approximately no effect in the study. What mattered was closing the **keyword gap**: whether the page actually contains the specific words and concepts the question uses, stated explicitly and plainly. That was worth a six to forty times swing.

**Practical consequence:** do not spend a week restructuring. Spend it making pages say, plainly and specifically, who they are for, what they do, and what the numbers are. Structure still helps humans and helps extraction; it is just not the thing that wins the citation.

## 7.4 How answer engines actually source content

Observed from raw traffic inspection rather than vendor claims:

- **Multiple retrieval pipelines exist**: an open-web pipeline you compete in, a licensed-publisher tier you cannot enter, and third-party scraper pipelines you also compete in. Cleanly scrapable server-rendered HTML wins in all the ones you can compete in.
- **Query wording, not topic, decides whether a live search happens at all.** Definitional and how-to phrasings are frequently answered from model memory with no fetch. Product research, comparisons, news, and "best X in <year>" phrasings trigger retrieval. Decision-stage and comparison pages therefore sit in the competable bucket; glossary pages mostly earn their value through training-data presence and ordinary search.
- **Fetched is not cited, and cited is not mentioned.** Citation binds to text. Video gets fetched for metadata and is almost never cited. Always pair a video with full text.
- **JavaScript-rendered content is invisible.** Retrieval systems search the delivered HTML for currency symbols and numbers. Prices, specifications, and key figures rendered by script, or living only inside images, are unreadable, and the engine cites a third-party aggregator instead. **Key numbers must exist as plain text in the served HTML.**
- **There is no ranking score in the pipeline.** No secret algorithm to reverse-engineer, only facts the model can or cannot read.

## 7.5 Snippable answer format

- Every key answer is self-contained: it still makes sense when lifted out of context with no surrounding paragraph.
- Direct answers of 40 to 60 words for snippet targeting.
- Headings phrased as the **full query**, not as a topic label.
- Definitions written term-first: "X is ...".
- Match the format to the intent: comparison intent gets a table, planning intent gets numbered steps, informational intent gets a concise definition first.
- Break complex material into clean reusable chunks.
- Prefer HTML over PDFs and images for anything that matters. Always provide alt text.

## 7.6 Machine-readable site files

- **A curated site map file for language models** at a well-known root path: a short, hand-maintained map of the site's most important pages with one-line descriptions. Keep it curated; an auto-generated dump of every URL is noise.
- **A full-text companion file** containing the complete text of the top ten to twenty pages. Generate it with a text-extraction library, serve it at a stable root path with a 200 status and a noindex header. **TRAP: serving it from a dated upload directory hard-codes a path that breaks on re-upload.** Serve from a stable location.
- **TRAP: some SEO plugins HTML-escape the content of a free-text field.** If you paste the curated map into such a field, ampersands, angle brackets, and quotes come out escaped and the file is malformed. Write the text escape-safe: spell out "and", avoid quote characters and angle brackets.
- Structured data on every page, per Part 4.4 defaults, plus the page-type-specific types in the Part 2 table.
- Entity grounding: link concept terms to their entries on a public knowledge base so the engine can resolve what you are talking about.

## 7.7 Measuring AI visibility

Traffic is not the primary metric here, because assistants answer without sending a click. A brand can grow in answer-engine visibility while sessions stay flat.

**The three metrics:**

1. **Citation frequency**: how often the brand appears in answers across a fixed prompt set.
2. **Sentiment and factual accuracy**: whether the description, positioning, and pricing are correct. A wrong mention is worse than no mention.
3. **Citation share**: presence versus named competitors on the *same* prompt set.

**Pairing rule: never report one of these alone.** Frequency with share. Mention count with sentiment. Citation share with the competitor gap list.

**The method that works without vendor tooling:** a fixed set of roughly twenty buyer questions, run monthly across each major assistant, logging cited or not, sentiment, accuracy, and which competitors were cited. Same prompts every month. Report the trend, not the snapshot.

**The cheap leading indicator:** branded search volume in the search console. The impact chain runs answer-engine visibility, then branded search, then high-intent visits, then pipeline. Branded search trend is the free proxy.

**A first-party citation report** exists in at least one major webmaster tool (4.8), grouped by grounding query and intent. Use it.

**Watch for the artifact:** measured answer-engine queries land as impressions at very strong positions with near-zero clicks. That is expected behavior, not a CTR failure, and it will drag your site-wide CTR down while things are going well. Segment it out before drawing conclusions.

## 7.8 Verification for Part 7

- Every AI crawler you intend to allow returns a 200 with readable body text on a representative page.
- Key numbers appear as text in the served HTML, verified by fetching without executing scripts.
- The root machine-readable files return 200 and are well-formed.
- The prompt set exists, has been run at least twice, and the results are in a comparable format.
---

# Part 8. Publishing pipeline and quality gates

## 8.1 The pipeline

```
brief -> draft -> validate -> render-verify -> score gate -> publish -> verify live -> submit for indexing -> log
```

No step is optional and none can be reordered. The most commonly skipped step is render-verify, and it is the one that catches the errors a reader will actually notice.

## 8.2 Pre-delivery validation

Automated, fast, and run on every deliverable:

1. Structured data parses as valid JSON and contains the node types you intended.
2. Markup tags balance.
3. Every internal anchor resolves; every internal link target returns 200; every external link returns a real document.
4. Banned characters absent (em dash, en dash, decorative glyphs).
5. No template leakage: unrendered placeholders, unresolved variables, editor comment markers.
6. Focus keyword present in the H1; exactly one H1 on the page.
7. Heading hierarchy is sequential.
8. No duplicated words, no doubled sentences.
9. No prohibited content per the site's policy rules (competitor mentions on marketing pages, breadcrumb markup where the theme already supplies it, and so on).
10. Image sources all return 200 and are the intended files.

## 8.3 Render-verification

**HARD RULE: nothing visual ships without being rendered and looked at.** Not screenshotted and assumed. Looked at, zoomed into the details.

**Desktop.** Render at 1280 and 1440. Inspect the hero and every major section. Confirm images load, colors and fonts are right, nothing overflows, and the layout is intact.

**Mobile, done correctly.** This is subtle and worth the detail:

- Headless browsers do not reliably honour a small window size; below roughly 500 units the reported layout width stops shrinking, which produces fake "content is cut" results. Do not trust a raw narrow-window screenshot.
- The reliable technique for a body-only fragment is to embed it in a fixed-width frame inside an outer page and screenshot that.
- **The frame clamps content and hides horizontal overflow**, so also inject a script probe inside the frame: compare document scroll width against client width, and list every element whose right edge exceeds the client width.
- **Page-level overflow is not enough.** A child wider than its parent card gets clipped by the parent's overflow rule: it visibly crops but never expands the page scroll width, so the probe reports fine while content is cut. Probe **every element against its own parent's right edge**. Common causes: viewport-relative widths on elements inside a padded card, fixed minimum widths, and multi-column grids whose cells cannot shrink below their content.
- Test several widths: 360, 414, 600, 768, 900.
- **Also check the paused or reduced-motion state.** Headless browsers default to reduced motion, and many devices pause animation, so an auto-scrolling strip can render as one or two clipped items. Provide a static wrapped fallback for narrow widths.

**Source-order trap.** Media queries add no specificity. A base rule placed later in the file overrides an earlier narrow-width rule at equal specificity. Put narrow-width overrides after the base rules they override, or raise their specificity, or they silently lose.

**Hostile-theme simulation.** A local render cannot show what the host theme will do. Before delivering a fragment, inject a simulated hostile stylesheet after the fragment: link colors forced, a large line height on links and buttons, a global image rule forcing automatic heights, and a decorative pseudo-element before quotes. Then zoom into buttons, FAQ items, logos, and quotes. This is how the invisible-button-text class of bug gets caught before production.

**Very tall pages** exceed screenshot height limits. Slice the page into sections and capture each rather than trusting one giant capture that silently truncates.

## 8.4 The automated test harness

Worth building once and reusing for every body-only page.

- A small build step wraps each fragment into a minimal document into a serve directory, because fragments are not documents and because browser tooling frequently refuses local file access. Serve over a local HTTP server.
- Two device projects: desktop and a real phone profile. Run both; bugs appear in only one surprisingly often.
- **Every spec fails on any console error or page error.** A silent exception must not pass as green.

**The standing check set for every page:**

- Exactly one H1, containing the focus keyword.
- FAQ structured data parses and its question count equals the visible FAQ item count.
- Zero horizontal overflow at 360, 768, and 1280.
- Every interactive control produces a non-erroring result.
- Cross-links resolve, with no stale "coming soon" labels on things that are now live.
- CTA links present and pointing at real paths.

**Two extra passes that a happy-path suite will always miss.** Adding these to one real project took a suite from 118 to 224 tests and found fourteen real defects, eight of them on pages that were already live.

**Accessibility pass.** Run an automated accessibility engine against the standard rule sets. Notes that matter:

- It needs a fresh browser context, not just a page, on some runners.
- Exclude frames that render user-supplied markup; that accessibility belongs to the user.
- **The engine only sees the DOM currently rendered.** Scan the default state, then drive the page into every error, empty, warning, and alternate view and scan each. Two real violations in one project were only findable this way.
- Assert what the engine cannot: full keyboard operability end to end, an accessible name on every form control, a title on every frame, and a focusable, labeled region wrapper on any scrollable results pane.
- Recurring real findings: an unlabelled text area, and opacity used to dim a card pushing text below the contrast floor. Dim with a lighter color token instead of opacity.

**Adversarial pass.** Think like a tester, not like the author:

- Security: script injection through image error handlers, vector load handlers, script-scheme links, frame source documents, and base tags. Prototype-polluting key names.
- Malformed real-world input: unclosed tags, implicit table structure, a full document pasted into a fragment field, the wrong format entirely.
- Unicode, emoji, right-to-left text.
- Boundary and stress: deep recursion, several hundred kilobytes of input, thousands of nodes, oversized strings, with an explicit performance regression threshold.
- Negative paths and recovery from them.

**Testing lessons that generalize beyond this harness:**

- **Never parse a runtime error message for structured data.** Engine error text is not a contract and changes between versions. Write your own scanner if you need a position or a code.
- **Text assertions cannot see a visual no-op.** A progress bar that painted as a flat line passed every text assertion; only a screenshot caught it. The underlying bug was a height rule on an inline element, which is ignored.
- **Do not measure an element mid-transition.** Settle first. Do not loosen the assertion to make a race pass.
- **A test that never changes the state is measuring nothing.** Clear to a known state and assert a distinguishable end state. Beware asserting against a pre-filled demo value that already matches.
- **An object used as a lookup map must be created without a prototype.** A plain object literal inherits property names that are already truthy, which produces false negatives, not crashes. This was the highest-severity defect found in an entire build.

## 8.5 Publishing and live verification

1. Publish with an explicitly past timestamp and an explicit published status.
2. Wait a few seconds, re-read the record, and assert the status, the content markers (counts of images, graphics, FAQ entries), and the metadata.
3. Fetch the live URL and assert a 200.
4. Fetch it again with the cache bypassed and compare. A difference means a cache layer is stale (3.4).
5. Render-verify the live page, not the local file.
6. Submit to the indexing mechanisms in Part 4.6.
7. Record the publish in the state document and in any tracking sheet.

**Cache-purge ordering when replacing an asset.** If a metadata-only write set a new asset ID, the page cache still serves the old URL. Correct order: upload the new asset, set the reference, touch the record through the normal update path to fire the purge hooks, fetch the live page and confirm the new URL appears, and **only then** delete the old asset. Deleting first produces a broken image on a cached page.

## 8.6 Verification for Part 8

- The last five published pages each have a render-verification artifact and a live 200 check.
- The test suite passes at both device sizes with zero console errors.
- The accessibility pass is clean in default and error states.
---

# Part 9. Email and newsletter operations

Email is a different medium with different physics from the web. Rules that are correct on the site are wrong here.

## 9.1 Program structure

**Define the audiences first.** A typical business-to-business split:

- **Prospects.** Problem and solution framing, one conversion CTA.
- **Customers.** Product education, tips, retention. The CTA is enablement or support, not a sales demo.
- **Advocates and partners.** Shareable wins, enablement material.

**Know the seniority you are writing to.** Most readers of an operations newsletter do not talk to a finance chief; they talk to their own vice president. Budget-justification framing should address the level the reader actually deals with. Getting this wrong makes otherwise good copy read as if it was written for someone else.

**One primary CTA per edition.** A "read the blog" button and a "book a demo" button in the same email compete and both lose. A secondary, clearly subordinate link (a podcast episode, an archive link) is fine.

## 9.2 Formats

Pick one per edition and commit: curated links, original essay, story-driven, how-to, news roundup, question and answer, case-study deep dive, behind the scenes, or a hybrid. A hybrid explainer works well for prospects; a how-to or case-study deep dive works well for customers.

## 9.3 The build pipeline

- **Author in a semantic email framework, not hand-written table markup.** The framework buys you: bulletproof buttons in legacy clients, inlined styles for clients that strip head styles, automatic font fallbacks, and consistent spacing.
- Each edition is a paired source file and compiled output. The compiled output is what gets pasted into the sending platform; the source is what you edit next time.
- Compile with strict validation and minification. Watch total size: the major webmail client clips messages beyond roughly 102 kilobytes, and a typical compiled newsletter lands around 35 to 40 kilobytes, which is comfortable.
- Deliver **body-only** if the platform supplies the wrapper and the unsubscribe footer. Paste into a raw-HTML content block.
- Personalization merge tags must survive compilation. Verify the tag is intact in the compiled file.

## 9.4 Email medium rules (these differ from the web)

- **No script, no animation frameworks.** Motion means an animated image or nothing.
- **Inline vector markup is unreliable**: major clients strip it. This directly contradicts the web rule in Part 2.6.
- **Every image must be hosted at a public URL.** Data URIs are stripped. There is no embedding path.
- **Modern image formats fail in some desktop clients.** Export thumbnails as widely supported raster formats.
- **Icons: use monochrome text glyphs colored with the surrounding style,** not emoji (inconsistent rendering) and not hosted image icons (extra hosting, breaks silently). This is a deliberate refinement of the web's inline-vector rule.
- Cards are built as a transparent outer section wrapping a tinted inner column with border, radius, and padding, rather than as nested tables.
- Use a wrapper with an explicit background over a page background to get the "white container on tinted page" look reliably.
- Buttons need a fallback background color on the containing cell, because gradient support is uneven.
- Alt text on every image, and the alt text follows the same no-dash rule as the body.

## 9.5 Copy rules

- **No em dashes or en dashes anywhere**, including the preheader and alt text.
- **The CTA names the action and the object**: "Read the full post on X", not "Find out more".
- **Launch and urgency sends lead with the verified surprising number, not the product name.** Feature-announcement tone reads as routine. Save the "introducing" framing for the second beat.
- Use cohort or capacity scarcity language only when it is true, and **never invent a slot count or a deadline**. Ask for the real number.
- Use claiming verbs on urgency CTAs ("claim my seat") rather than passive ones ("get my seat").
- De-text aggressively: cut each card to one or two lines with the key phrase emphasized, use a two-column scannable ledger instead of prose where you are comparing two states, add a short signed editor's note, and add a reply prompt. Whitespace does more for readability than another paragraph.
- Voice: human and specific, not a generic technology-startup register.

## 9.6 Design

- Use the brand palette. Verify which color the brand actually treats as primary, because automated brand extractors often return the wrong one, and a stakeholder will notice immediately.
- Reserve a neutral tone (slate or gray) for the "caution" or "needs a human" side of any two-sided layout. A second saturated color clashes with the primary.
- Heroes should **show the product doing something real**, not an abstract gradient. Floating interface fragments and captured states read as genuine.
- Keep the same structural skeleton across editions so the audience learns to scan it.

## 9.7 Deliverability

Non-negotiable technical setup for the sending domain:

- **SPF** record authorizing the sending platform.
- **DKIM** signing enabled and verified in the platform.
- **DMARC** policy published, starting at none with reporting on, moving to quarantine then reject once the reports are clean.
- A dedicated sending subdomain, so a deliverability problem in marketing email does not damage transactional or corporate email.
- Warm up a new sending domain gradually rather than sending to the entire list on day one.
- **List hygiene:** suppress hard bounces immediately, sunset chronically unengaged subscribers, never buy a list, and make the unsubscribe obvious and one-click.
- Monitor: delivery rate, bounce rate, complaint rate, open and click rates by segment.

## 9.8 Pre-send QA gate

1. Compiled file size under the clipping threshold.
2. Zero banned dash characters in body, subject, preheader, and alt text.
3. Personalization tag present and correctly formed; test with a missing value to confirm the fallback.
4. Every link resolves to a 200, and every link carries the campaign parameters you intend.
5. Every image URL is public and returns 200 from a signed-out request.
6. Render in the major clients, including a dark-mode check.
7. Plain-text alternative reads sensibly.
8. One primary CTA only.
9. Subject line options prepared, plus the preview text, which is a separate field and is not the first line of the body.
10. Send a seed test to yourself and one colleague before the real send.

## 9.9 The web archive of the email

Publish each edition as a web article too. It is indexable, it is linkable, and it earns search traffic the email never will. Use the article page type from Part 2, with proper article structured data and an author entity. Do not simply duplicate an existing blog post: the archive version should be the email's content, edited for the web.

## 9.10 Verification for Part 9

- Authentication records verified in the platform's own domain check.
- The last send had zero broken links and zero missing images.
- One primary CTA, and its click rate is being tracked.
- The web archive version of the last three editions is live and indexed.
---

# Part 10. Reporting, root-cause analysis, and the metric traps

## 10.1 Reporting cadence and windows

- **Compare equal windows.** Three consecutive 30-day windows beats one 90-day block against another, because it shows direction rather than a single delta, and it survives seasonality better than a year-over-year comparison on a young site.
- Do not compare a partial current period against a complete previous one. Search-console data in particular finalizes over several days.
- State the data state you queried (final versus fresh) in every report, because the two disagree at the edges.
- Fixed cadence: weekly operational check (indexing, errors, publishes, 404s), monthly performance report, quarterly strategy review, and an annual technical audit.

## 10.2 Report structure

Every report follows the same skeleton, which makes them comparable across months:

1. **Verdict.** One paragraph. What is true, stated plainly, including when the answer is "the premise of the question was wrong".
2. **Numbers.** The comparison table with the windows named and the data state stated.
3. **Findings.** Each one: what was observed, what it means, how confident you are, and what evidence would change your mind.
4. **Root cause per finding.** Not a symptom restated.
5. **Recommended actions, ordered**, each with an owner and an effort estimate. Anything requiring a decision from the reader is called out as blocking.
6. **What was deliberately not done**, and why. This section prevents the same rejected idea returning next quarter.
7. **Method and limitations.** Which tools, which windows, which filters, what could not be measured and why.

**Honesty calibration.** If the data does not support a conclusion, say so and name the evidence that would settle it. "Unresolved, needs a manual check of the results page" is a legitimate finding. Manufacturing a confident cause is how a team spends a quarter fixing the wrong thing.

**Deliverable format.** A standalone file the stakeholder owns: complete, self-contained, all styles embedded, no external dependencies, openable offline. Give the file path. Do not deliver analysis exclusively as chat text, and do not publish it to a third-party hosting surface unless the stakeholder asked for that.

## 10.3 Root-cause analysis method

1. **Restate the claim as a testable proposition.** "Rankings are falling" becomes "average position for the non-brand query set worsened between window A and window B".
2. **Check the measurement before the phenomenon.** Most reported collapses are artifacts (10.4).
3. **Isolate one variable.** Split brand from non-brand, clean URLs from parameter URLs, one page from the cluster, one country, one device.
4. **Look for a coincident change**: a deployment, a migration, a template change, an algorithm update, a competitor move, a seasonality boundary.
5. **Falsify your own hypothesis.** Find the observation that would disprove it and go looking for it.
6. **Quantify the size of the effect** before recommending work proportional to it.

**A worked example of the method paying off.** A "rankings are falling" investigation found clicks up 12.6%, impressions up 23.8%, and average position improved. The reported CTR decline was arithmetic: impressions grew faster than clicks. Meanwhile a third of the reported traffic growth in a previous report turned out to be synthetic parameter traffic, and most of the "recoverable clicks" the standard tooling proposed were sitelink artifacts. The reflex action (rewrite titles) would have burned a quarter on already-optimized pages while missing that the only real decline was falling demand for the brand name, which is not an SEO problem at all and needs a different owner.

## 10.4 The metric traps

Nine specific ways the standard reports mislead. Check each before drawing a conclusion.

1. **Brand versus non-brand.** A total-clicks decline is frequently a brand decline masking non-brand growth. Compute non-brand as total minus brand so the anonymized long tail is captured, and report both.
2. **Sitelink impressions.** Secondary pages log position-one impressions for the brand query while the homepage takes the click. Those pages then appear in every "CTR opportunity" report as huge recoverable-click opportunities. They are fake. **Always pull a page's query mix before believing a CTR gap.** In one dataset, roughly 687 of the tool's recoverable clicks were this artifact.
3. **Vanity impressions.** A page picking up thousands of impressions across hundreds of unrelated queries has an impressive impression count and no relevance. Judge a page on its target query, not on its total.
4. **Parameter and bot traffic.** See 5.7. Split on the parameter pattern before quoting any growth number.
5. **CTR as a headline metric while answer-engine impressions grow.** Answer-engine queries generate impressions that never click. CTR falls while the strategy works. Segment them.
6. **Position averages polluted by machine-shaped queries.** See 4.2.
7. **Duplicate measurement inflating users.** See 5.6.
8. **Time-window mismatch.** Comparing a 31-day month to a 28-day month is a 10% swing before anything happens.
9. **Indexation percentage without a denominator.** "80% indexed" means nothing without knowing whether the denominator includes junk URLs that should never be indexed.

## 10.5 The audit inventory

A complete technical and content audit covers, at minimum:

| Area | Checks |
|---|---|
| Indexing | Submitted versus indexed per type, states breakdown, orphan pages, noindex audit |
| Sitemaps | Structure, per-type coverage, errors, staleness, junk inclusion |
| Crawl | Crawl stats, error trend, budget spent on junk URL space |
| Redirects | Chains, loops, soft 404s, redirect-to-irrelevant-target |
| Duplication | Parameter variants, canonicals, near-duplicate content clusters, cannibalization pairs |
| On-page | Title and description length and uniqueness, H1 presence and uniqueness, heading order |
| Structured data | Presence per type, validity, required-field errors |
| Performance | Field data where available, lab data, largest-element timing, layout shift, server response time |
| Media | Oversized images, missing alt text, non-modern formats, broken sources |
| Internal links | Orphan pages, depth from home, links to non-200 targets, anchor distribution |
| Analytics | Duplicate tags, key event health, parameter pollution, channel classification |
| Content | Thin pages, decayed pages, unpublished finished drafts, pages with impressions and no clicks |
| Compliance | Consent signal, privacy policy currency, cookie inventory |

**Performance priorities**, highest return first: server response time, then render-blocking resources, then the hero image and its loading strategy, then font loading, then everything else. A page builder with a slow server response is a platform problem and no amount of image optimization fixes it. Isolate response time by requesting a static asset and a rendered page from the same origin and comparing.

## 10.6 Verification for Part 10

- The last report separated brand from non-brand and stated its windows and data state.
- Every "opportunity" in it was checked against the query mix.
- Every recommendation has an owner.

---

# Part 11. Migrations, redirects, and content consolidation

## 11.1 The URL migration playbook

1. **Freeze the old URL inventory.** Export every URL with its impressions, clicks, and inbound links before touching anything.
2. **Build the map.** One row per old URL: new URL, status code, reason, and the equivalence rationale. Every row must be a genuine equivalent.
3. **Never wildcard across families whose slugs do not correspond.** A slug-preserving wildcard from a retired family to a live family converts clean 404s into redirect-then-404 chains, which is strictly worse: it wastes crawl budget and produces soft 404s.
4. **Redirect to the closest genuine equivalent, or do not redirect.** A redirect to the homepage or to a generic hub is a soft 404 and consolidates nothing.
5. **301 for permanent moves.** 302 only for genuinely temporary states.
6. **No chains.** Redirect A to C directly, not A to B to C. Audit for chains after the migration.
7. **Update internal links to the new targets.** Do not rely on redirects for internal navigation.
8. **Resubmit the sitemap and submit the new URLs** for indexing.
9. **Notify the second engine** through its site-move tool if the domain changed.
10. **Monitor for 30 days**: 404 log, redirect hit counts, impressions by URL, and the old URLs disappearing from the index while the new ones appear.

## 11.2 Triage for a retired content family

When a large family of pages has been removed and still shows impressions, the decision is not automatic.

**Get the real numbers first.** Impressions on a 404 mostly mean the engine has not recrawled yet. The recent 28-day figure is roughly what is recoverable, not the 90-day figure. One real family decayed from 7,952 impressions to 13 while the decision was being debated. **The redirect window closes; act or accept the loss.**

**Do not restore if any of these hold:**

- The content is genuinely gone and would have to be re-authored from scratch.
- The economics do not work. One real case: 47 clicks across 88 days over about 180 pages is 0.26 clicks per page per quarter at 0.24% CTR and average position 22.7.
- The content profile is a policy risk. Fabricated or off-topic company-news filler at volume is precisely the scaled-content profile enforcement targets. Restoring it risks the whole domain for a handful of clicks.

**Do redirect, individually,** the subset where a genuine live equivalent already exists and the impressions justify it. Verify every destination returns 200 before creating the rule.

**Do build new content** where a retired page held a genuine page-one position for a real query cluster. Those positions belonged to the dead page and are not inherited, but the cluster proves demand. Check demand per proposed piece; build only the ones with numbers.

**Let the rest 404.** A clean 404 is an honest signal and costs nothing.

## 11.3 404 leakage investigation

A repeatable four-tool method:

1. **Analytics**, filtered to each broken path, with referrer, source, and medium dimensions, to establish whether the traffic is organic, referred, or direct.
2. **An internet archive index**, to establish whether the URL ever served a real page on this domain and when it disappeared. Free, no authentication.
3. **A grep across all published content** for the broken path fragment, to find which live pages still link to it. This finds the root cause rather than the symptom.
4. **Search console**, for impressions and clicks per URL, to size the loss.

Then choose per URL: publish the missing page (surprisingly often a finished draft exists and was never published), redirect to a genuine equivalent, fix the internal links, or accept the 404.

**Cases seen in the wild that generalize:**

- A typo in a slug repeated across four live articles, whose target was a complete, fully optimized draft sitting unpublished for months. Publishing it under the typo'd slug fixed four internal links and needed no redirect at all.
- A page that existed for years, was removed with no redirect, and still receives organic clicks.
- A taxonomy archive that 404s because its last remaining item was deleted or retagged.
- A URL structure the site never used, receiving direct traffic from an old citation somewhere off-platform.
- An archive root redirecting to an image file, which is always a misconfiguration.

## 11.4 Cannibalization and consolidation

**Detection.** Group by query: any query where two or more of your URLs receive impressions is a candidate. Rank candidates by total impressions of the query.

**Diagnosis.** Three distinct situations that look identical in a report:

1. **True duplicates.** Consolidate: keep the strongest, 301 the others into it, and merge the unique substance.
2. **Different intents sharing a phrase.** Separate by intent. Retitle each to its own intent, give each its own focus phrase, and cross-link them. Example resolution: one definitional page ("What is X and how it works") and one narrow benefits page ("Benefits of X: scale, skills, cost"), each with a distinct focus phrase.
3. **One weak page dragging a strong one.** Improve or remove the weak one.

**Title hygiene while you are in there.** Remove trailing spaces, brand-name suffixes that eat character budget, filler words, and stuffed keyword lists.

**After any consolidation:** verify the live pages with the cache bypassed, resubmit both to the indexing mechanisms, and note the change with a date so the next report can attribute the movement.

## 11.5 Verification for Part 11

- Zero redirect chains and zero redirect loops.
- Every redirect destination returns 200 and is topically equivalent.
- No internal link points at a redirected URL.
- The 404 log's recurring entries are all deliberate.
---

# Part 12. Automation, agent operations, and the tool stack

## 12.1 The principle

Automate the parts that are deterministic and verifiable: data pulls, submissions, validation, rendering, publishing, and reporting scaffolds. Do not automate judgement: topic selection, editorial decisions, and anything outward-facing without a human confirmation.

## 12.2 The tool stack by function

| Function | What you need | Notes |
|---|---|---|
| CMS control | Authenticated API client plus your custom bridge | Part 3 |
| Search console | Direct REST with a service account | Part 4.2 |
| Second engine | Webmaster API client | Part 4.8 |
| Analytics | Admin API and Data API clients, or a CLI wrapper | Part 5.8 |
| Rank and keyword data | Whatever tool the organization licenses, exported to a file | Always store the export; tool indexes change |
| Crawler | A local crawler for the full URL inventory | Run before and after every migration |
| Headless browser | Rendering, screenshots, and probes | Part 8.3 |
| Test runner | The page test harness | Part 8.4 |
| Image pipeline | Sourcing, cropping, format conversion, upload | Part 6.3 step 5 |
| Document generation | Markdown to styled HTML, HTML to PDF via browser print, HTML to slides | Part 12.5 |
| Media transcription | Speech-to-text for video and podcast source material | Part 12.5 |
| Version control and hosting CLI | For playbooks, generators, and public assets | |

**Runtime note.** Install language runtimes into a user-local prefix rather than system-wide, and put that prefix on the path per command rather than editing shell profile files. Editing a shell profile without explicit permission is a standing prohibition in many environments, and per-command path exports are just as effective.

## 12.3 Scripts worth writing once

These pay for themselves within a week:

1. **`api.py` / `api.js`**: an authenticated client for the CMS with a single request function. Every other script imports it. **The single most common bug in these helpers is a base-URL that already includes the API prefix, so callers must know whether to include it. Pick one convention and document it in the file's first comment.**
2. **`pull_search.py`**: paginated performance pull to a JSON file, with the machine-query quarantine built in.
3. **`pull_analytics.py`**: sessions and key events by landing page and channel, with the parameter split built in.
4. **`crawl_inventory.py`**: sitemap union, live status per URL, page type classification.
5. **`submit_index.py`**: batch submission to both indexing mechanisms with per-URL result logging.
6. **`validate_content.py`**: the Part 8.2 checks as a single command.
7. **`render_verify.mjs`**: desktop and mobile screenshots plus the overflow probes.
8. **`build_<pagetype>.py`**: one generator per page type. Configuration list at the top, shared CSS and section renderers in the body, one output file per entry. Editing the data and re-running regenerates the whole family consistently. This is what makes a template change a five-minute job instead of a fifty-page edit.
9. **`redirect_apply.py`**: read a CSV of source, destination, code; create each; verify each with a non-following request.
10. **`score_check.py`**: the on-page scoring gate as a pre-flight command.

**Generator gotchas.** Older language versions disallow backslashes inside format expressions; keep escapes in named variables. When a template needs a literal percent sign, avoid percent-style formatting entirely.

## 12.4 Scheduled automation

| Job | Frequency | What it does |
|---|---|---|
| Index submission on publish | Event-driven | Submit to both mechanisms automatically |
| Sitemap freshness check | Daily | Fetch the index and every child; alert on non-200 or a large count change |
| 404 sweep | Weekly | Pull the log, diff against last week, alert on new recurring paths |
| Broken-link sweep | Weekly | Crawl and report links to non-200 targets, internal and external |
| Position and click snapshot | Weekly | Append to a time series so trends survive tool-retention limits |
| Core vitals check | Weekly | Field data for the top pages |
| Backup verification | Weekly | Confirm the last backup exists and is restorable |
| Content decay report | Monthly | Pages whose clicks fell more than a threshold over three windows |
| Indexation census | Monthly | State per URL, by page type |
| Answer-engine prompt set | Monthly | The Part 7.7 method |
| Structured-data validation | Monthly | Sample per type, assert required fields |
| Full audit | Quarterly | Part 10.5 |

**Alerting rule:** an alert nobody acts on is noise that trains people to ignore alerts. Every scheduled job either produces an action or is deleted.

## 12.5 Content production pipelines worth standardizing

- **Branded PDF**: author as HTML with print styles, render via a headless browser's print-to-PDF. Inject a filler band on every interior page (a three-up card row, a statistic band, a callout) to eliminate dead bottom space, which is the single most common complaint on generated documents. Keep total size modest by baking textured backgrounds as flat images rather than generating them procedurally in the document.
- **Slide decks**: author each slide as an HTML page at presentation dimensions, render each to a high-resolution image, then assemble into a deck. For animated builds, generate the reveal states as separate layers and inject the animation timings programmatically.
- **Cover art**: a fixed background template plus a generated illustration composited into a defined region. Two rules learned painfully: **size by inscribed fit** (scale the artwork so its bounding rectangle fits inside the target shape, computed from the shape's semi-axes) rather than by a fixed pixel width, or corners crop; and **never put color codes or brand words in a generation prompt**, because the model renders them as literal garbled text. Describe colors in words, forbid text explicitly, and verify the output by looking at it.
- **Video and audio source material**: pull captions where they exist; where they do not, extract the audio and transcribe locally. A transcript turns a one-hour recording into an article, a set of quotes, and a page's worth of takeaways.
- **Data visualizations**: keep a library of chart builders (stat callout, ring, quadrant, timeline, matrix, bar, funnel) so a post can vary its visual language without one-off work. Author at content width (Part 6.3 step 6).

## 12.6 Agent operating rules

If part of the work is done by an AI agent, these rules are what make the output trustworthy:

- **Check the stored knowledge base before improvising.** A recurring asset almost always has an approved recipe already. Improvising a "good enough" substitute for an established pipeline is the most expensive category of mistake, because the work has to be redone and trust drops.
- **One memory system, one location, pinned by absolute path.** If the tooling derives its storage location from the working directory, the record fragments across directories and nothing is findable. Pin it.
- **Write findings down immediately**, not at the end of a session. Batching in working memory means losing them.
- **Number entries by reading the file, never by remembering.** Check the highest existing number immediately before writing, assert your number does not already exist, write, then confirm it appears exactly once. Concurrent writers collide silently otherwise.
- **Never mutate a shared log with a pattern that can span entry boundaries.** A greedy or dot-matches-newline pattern over a multi-entry file can swallow everything from one match to the end of the file. Isolate the target entry, or anchor the substitution to a single line. Assert the entry count before and after.
- **Re-read immediately before any full-file write-back and merge anything that appeared since your snapshot.** Otherwise a concurrent write is silently destroyed, the write-back succeeds, and the victim gets no error.
- **Back up before mutating**, and verify your entries survived rather than only that they were written.
- **Delegate research and search breadth; never delegate the final synthesis.** Fanning out readers is efficient. Handing the writing to a subagent produces output that has to be rewritten and, in practice, reintroduces banned characters and house-style violations. Verify delegated output against the house rules explicitly; a rule stated up front is not sufficient.
- **Report faithfully.** If a step failed, say so with the output. If a step was skipped, say that. Do not describe partial work as complete.

## 12.7 Verification for Part 12

- Every scheduled job has run in its expected window and produced either an action or a clean result.
- The script library runs from a clean checkout with only a credentials file added.
- The knowledge base has been searched at the start of the last three tasks.

---

# Part 13. Governance, security, and continuity

## 13.1 Credentials

- One register of every system, its owner, its access method, and its rotation date.
- Application-scoped credentials, one per integration, individually revocable.
- Stored in the platform's credential store or a secrets manager. Never in a repo, never in a script, never on a command line, never in a log, never in a report, never echoed to a terminal.
- Rotate on any suspicion of exposure, and immediately on personnel change.
- Service accounts get the minimum permission the task genuinely needs. Note that "minimum" for indexing submission is owner-level, which is higher than instinct suggests.
- Public repositories never contain client data, keys, competitor research, or proprietary numbers.

## 13.2 Backups and rollback

- Automated site and database backups, verified by an actual restore test at least once.
- A local pre-write copy of any serialized blob before touching it.
- Version control for every generator, playbook, and template.
- A documented rollback path for the automation bridge: the previous package, ready to upload.

## 13.3 Change control

- Anything outward-facing (publishing, sending, redirecting, deleting) is confirmed before execution unless there is standing authorization for that specific class of work.
- Approval for one action does not extend to the next one.
- Deletions are staged: rename or mark first, verify nothing broke, delete later.
- Every irreversible change is logged with a date, an actor, and a reason.

## 13.4 Continuity

- The state document (1.2) is the handover artifact.
- Every recurring process has a written runbook with the exact commands.
- Every generator has its configuration inline and a comment saying what to edit and what to re-run.
- Institutional knowledge that lives only in a conversation is lost knowledge.

## 13.5 New-site onboarding checklist

Print this. Tick every line.

**Access**
- [ ] CMS admin, application credential created
- [ ] Hosting and DNS access
- [ ] Search console verified, both property forms if possible
- [ ] Second-engine webmaster tools verified
- [ ] Analytics admin access
- [ ] Tag manager publish rights
- [ ] Email platform access
- [ ] Cloud project with the four APIs enabled, one service account, key stored

**Inventory**
- [ ] Full URL crawl exported
- [ ] Sitemap union exported and diffed against the crawl
- [ ] Post types, taxonomies, and custom fields documented
- [ ] Page-type classification applied to every URL
- [ ] Plugin and integration inventory with owner per role
- [ ] Design tokens extracted from a live page

**Search**
- [ ] Sitemap index submitted, zero errors
- [ ] robots.txt reviewed line by line, entity hubs explicitly allowed
- [ ] Per-type indexing directives set
- [ ] Attachment, tag, date, and search archives handled
- [ ] Indexing API access confirmed with a live submission
- [ ] IndexNow key at the root, returning 200, submission validated
- [ ] 404 monitoring on

**Analytics**
- [ ] One property, one stream, duplicate tags removed
- [ ] Enhanced measurement configured
- [ ] Retention at maximum, reset on activity on
- [ ] Redaction configured with the parameter list
- [ ] Internal traffic filter active
- [ ] Unwanted referrals listed
- [ ] Cross-domain configured if applicable
- [ ] Key events defined, created, and verified firing
- [ ] Custom dimensions registered
- [ ] Consent mode implemented and verified at runtime
- [ ] Search console linked

**Content operations**
- [ ] Page-type templates and generators in place
- [ ] Image pipeline and used-image registry
- [ ] Scoring gate command working
- [ ] Validation command working
- [ ] Render-verify command working
- [ ] Test harness running at two device sizes
- [ ] Author and organization entities published

**Program**
- [ ] Baseline numbers captured and dated
- [ ] State document created
- [ ] Reporting cadence agreed with owners
- [ ] Scheduled jobs live
- [ ] Backup verified by a restore test

---

# Part 14. Specialized surfaces

The preceding parts cover the general case. These are the surfaces with their own rules, each worth a short, complete treatment so nobody has to guess.

## 14.1 Local presence

Relevant if the business has a physical location, a service area, or country-specific sales teams.

- **Claim and verify the business profile** on the major map platforms. Unverified profiles can be edited by strangers.
- **Name, address, phone consistency** across the site, the profile, and every directory. Inconsistency is the single most common local ranking defect. Keep one canonical string and use it literally everywhere.
- **On-site markers**: a real address in the footer or on a contact page, local business structured data with the same values as the profile, opening hours, and a map embed only if it does not cost you a second of load time.
- **One page per genuine location.** Location pages that differ only by a swapped city name are doorway pages. If you cannot write real, specific content about a location, do not create a page for it.
- **Reviews** are part of the ranking surface and part of the answer-engine surface. Ask real customers, never incentivize a rating, never write them yourself, and reply to the negative ones in public.
- **Track it separately.** Profile views, direction requests, and calls do not appear in site analytics.

## 14.2 International and multi-language

- **Pick a structure and never mix**: subdirectories per locale, subdomains per locale, or country domains. Subdirectories are usually the cheapest to run and consolidate authority best.
- **Language annotations must be reciprocal.** Every alternate must point back, every set must include a self-reference, and codes must be valid language or language-region pairs. A one-way annotation is ignored.
- **Add a default fallback** for unmatched locales.
- **Never auto-redirect on the visitor's detected location.** Offer a switcher and remember the choice. Automatic redirection blocks crawlers, traps travelers, and is the classic cause of an entire locale never being indexed.
- **Translation quality is a ranking and trust factor.** Machine translation shipped without review reads as low-effort and, at volume, as scaled content. Keyword research must be redone per locale: the literal translation of a term is frequently not the term people search.
- **Currency, date format, units, and legal text** change per locale, not just the words.
- **Measure per locale**: separate search-console filters, and a locale dimension in analytics.

## 14.3 Ecommerce and catalog sites

- **Faceted navigation is the biggest crawl-budget risk on the web.** Decide per parameter: indexable and linked, crawlable but not indexed, or blocked entirely. Write the decision down as a table; it will be relitigated.
- **One canonical URL per product.** Variants either share a canonical or get genuinely distinct pages; never both.
- **Out-of-stock and discontinued products**: keep the page with clear status and alternatives if the item returns, redirect to the closest equivalent if it never returns, and never let a catalog silently 404 at scale.
- **Product structured data** with price, currency, availability, condition, and review data only if the reviews are real and on-page.
- **Category pages are the money pages** for commercial queries. They need real copy above or below the grid, not just a product list.
- **Pagination**: self-referencing canonicals on every page, a crawlable link path, and never a canonical from page 2 to page 1.
- **Site search** results stay out of the index, but the internal search query log is one of the best keyword research sources you own.

## 14.4 App and product surfaces

- **App store listings** have their own keyword field rules and their own review dynamics. Treat the store page as a landing page with its own conversion test.
- **Deep links** need verified association files on both the web and app sides, or they silently fall back to the browser.
- **Documentation and help centres** frequently outrank the marketing site for problem-aware queries. Treat the documentation as a first-class content surface: it needs titles, descriptions, structured data, internal links to the marketing site, and inclusion in the sitemap. It is also the place answer engines will look for factual product claims.
- **Status pages and changelogs** earn links and are often the most-visited pages nobody optimizes.

## 14.5 Video, audio, and long-form media

- **Video ranks and is rarely cited.** Retrieval systems fetch video metadata and cite text. Always publish a text companion: a written guide, a transcript, and the key takeaways as prose.
- **Transcripts** are the cheapest content asset you own. Pull existing captions where they exist; where they do not, extract the audio and transcribe locally. One hour of recorded material becomes an article, a set of quotes, and a page of takeaways.
- **Video structured data** needs an upload date with a timezone offset, an explicit duration, and a thumbnail that actually resolves.
- **Podcast episodes** need an episode page with a transcript, not just an embedded player. The player is not indexable content.
- **Hosting choice matters for speed.** A third-party player loaded on page load is one of the heaviest things you can put above the fold; use a click-to-play facade (2.6).

## 14.6 Paid and organic interaction

Even in a purely organic program, know these:

- **Query data from paid search is the fastest way to validate commercial intent** before committing to an organic page.
- **Landing pages built for paid traffic should usually be excluded from the index** unless they are genuinely useful standalone pages, otherwise they cannibalize the organic equivalent.
- **Attribution overlap** is real: branded paid clicks frequently take credit for demand that organic and answer engines created. Whenever the two are reported together, state the model.
- **Never let a paid campaign parameter into an internal link** (5.7).

## 14.7 Accessibility, performance, and security as ranking-adjacent work

- **Accessibility** is a legal requirement in many markets, a usability requirement everywhere, and it overlaps heavily with machine readability. The Part 8.4 pass covers the automated half; the manual half is keyboard operability and honest alternative text.
- **Performance** is covered in Part 10.5. The ordering rule bears repeating: server response time first, everything else after.
- **Security headers** are cheap and are checked by some quality tooling: a strict transport policy, content type options, frame options or a frame-ancestors policy, and a referrer policy. Add a content security policy only if you can maintain it, because a broken one takes the site down.
- **HTTPS everywhere**, with mixed content eliminated, and certificate expiry monitored. An expired certificate is a total outage that most monitoring misses.

---

# Appendix A. Structured data templates

## A.1 The rule that matters most

Emit structured data through the SEO layer's own schema system where one exists, rather than hand-injecting a second block. Two sources of the same node type on one page compete, and the platform's own graph usually wins.

## A.2 FAQ payload written through a plugin's schema store

Plugins that store schema as a template object frequently require a fuller key set than the raw specification does. A minimal three-key object stores without error and is then **silently omitted** from the emitted graph. The working shape has seven keys:

```json
{
  "metadata": {
    "type": "template",
    "shortcode": "s-<uuid>",
    "isPrimary": "",
    "title": "FAQ",
    "reviewLocationShortcode": "[<plugin_rich_snippet_shortcode>]"
  },
  "@type": "FAQPage",
  "name": "%seo_title%",
  "url": "%url%",
  "datePublished": "%date(Y-m-dTH:i:sP)%",
  "dateModified": "%modified(Y-m-dTH:i:sP)%",
  "mainEntity": [
    { "@type": "Question",
      "name": "Question text",
      "acceptedAnswer": { "@type": "Answer", "text": "Answer text" } }
  ]
}
```

**Always verify by fetching the live page with the cache bypassed and asserting the node type is present in the emitted graph.** Storing without error is not evidence of emission.

## A.3 Node types by page type

| Page type | Nodes |
|---|---|
| Any page | Organization, WebPage |
| Blog post | BlogPosting with author Person, publisher Organization with logo image object, datePublished, dateModified, keywords, wordCount, inLanguage, image |
| Comparison, feature, solution | WebPage, FAQPage |
| Glossary | DefinedTermSet, DefinedTerm per term (with a knowledge-base link where the term is a public concept), FAQPage |
| Case study | Article, Organization |
| Whitepaper | Report with an associated media object pointing at the file, FAQPage |
| Ebook | Book with an ebook format, FAQPage |
| Webinar, tutorial | VideoObject with upload date including a timezone offset and an explicit duration, FAQPage |
| Upcoming event | Event with attendance mode, virtual location, performers, and an image, plus VideoObject with a broadcast event where relevant |
| Course listing | ItemList of Course |
| Media mentions | ItemList, renumbered whenever cards change |
| Research page | Dataset, Article, FAQPage |
| Author page | Person with job title, organization, and external profile links, ProfilePage |
| Careers | JobPosting per real role |

**Breadcrumb caveat:** if the theme already emits breadcrumb markup site-wide, do not emit a second set from a page fragment, and do not render a second visible breadcrumb. Strip both the markup node and any references to it.

**Event caveat:** an event node without an image fails validation. Get the real file URL from the media record; an attachment's title or slug is not its filename.

---

# Appendix B. Configuration reference

## B.1 SEO layer option keys (pattern, stable across many installs)

Audit these programmatically by reading the plugin's option objects.

**Titles and meta object**

| Key pattern | Meaning | Recommended |
|---|---|---|
| `robots_global` | Site-wide index directive | `['index']` |
| `advanced_robots_global` | Snippet controls | `max-snippet:-1, max-image-preview:large, max-video-preview:-1` |
| `title_separator` | Title separator glyph | A plain hyphen or pipe |
| `homepage_title`, `homepage_description` | Home patterns | Explicit, not the default |
| `pt_<type>_title` / `_description` | Per-type patterns | Title plus separator plus site name |
| `pt_<type>_robots` / `_custom_robots` | Per-type directives | Utility types noindexed |
| `pt_<type>_default_rich_snippet` | Default schema type | `article` for posts, off for utility types |
| `pt_<type>_default_article_type` | Article subtype | `BlogPosting` for posts |
| `pt_<type>_primary_taxonomy` | Which taxonomy drives the canonical | Set for posts |
| `pt_attachment_robots` | Attachment pages | `['noindex']` |
| `attachment_redirect_urls` | Redirect attachment pages | On |
| `tax_post_tag_robots` | Tag archives | `['noindex']` |
| `disable_date_archives` | Date archives | On |
| `noindex_search` | Search results | On |
| `noindex_empty_taxonomies` | Empty terms | On |
| `author_custom_robots` / `author_robots` | Author archives | Index only for a real single author |
| `url_author_base` | Author path segment | Keep default and allow it in robots |
| `knowledgegraph_type` / `knowledgegraph_name` | Entity type and name | Organization plus the exact legal or trading name |
| `twitter_card_type` | Social card | `summary_large_image` |
| `noindex_paginated_pages` | Paginated subpages | Off, with self-referencing canonicals |

**TRAP:** the knowledge-graph entity name and the website name are separate fields and frequently hold a stale or abbreviated brand name. Check both.

**Sitemap object**

| Key pattern | Meaning | Recommended |
|---|---|---|
| `items_per_page` | URLs per child sitemap | A few hundred |
| `include_images` | Images in sitemaps | On |
| `include_featured_image` | Featured image separately | Off if already in body |
| `exclude_roles` | Roles excluded from the author sitemap | Low-privilege roles |
| `exclude_posts` | Specific IDs excluded | Junk and staging pages |
| `authors_sitemap` | Author sitemap | On only with a real author entity |
| `pt_<type>_sitemap` | Per-type inclusion | **On for every public type. Audit as a set.** |
| `tax_<taxonomy>_sitemap` | Per-taxonomy inclusion | Off unless curated |
| `html_sitemap` and `html_sitemap_*` | Human sitemap | Optional; useful for internal linking |
| `video_sitemap_post_type` | Types scanned for video | Include every type that embeds video |

**General object**

| Key | Meaning | Recommended |
|---|---|---|
| `redirections_header_code` | Default redirect code | 301 |
| `404_monitor_mode` / `_limit` / `_ignore_query_parameters` | 404 logging | Simple, bounded, parameters ignored |
| `new_window_external_links` | External links open in a new tab | On for outbound citations |
| `nofollow_external_links` | Global nofollow | Off; control per link instead |
| `breadcrumbs` and `breadcrumbs_*` | Breadcrumb rendering | On at theme level, and never duplicated in fragments |
| `robots_txt_content` | robots.txt served from the plugin | The Part 4.5 block |
| `attachment_redirect_default` | Where attachment pages go | The site root or the parent |
| `strip_category_base` | Removes the category path segment | Off unless the URL design requires it |
| `content_ai_*` | Assistive content settings | Set language and tone to match the house style |

## B.2 Analytics configuration reference

| Object | Field | Recommended |
|---|---|---|
| Property | `timeZone`, `currencyCode`, `industryCategory` | Correct on day one, never changed |
| Data stream | `measurementId`, numeric stream ID | Recorded in the register |
| Enhanced measurement | `scrollsEnabled`, `outboundClicksEnabled`, `siteSearchEnabled`, `videoEngagementEnabled`, `fileDownloadsEnabled`, `pageChangesEnabled`, `formInteractionsEnabled`, `searchQueryParameter` | All on unless a specific event is noisy |
| Retention | `eventDataRetention`, `userDataRetention`, `resetUserDataOnNewActivity` | Maximum, reset on |
| Signals | `state` | Disabled unless there is a lawful basis and a need |
| Redaction | `queryParameterRedactionEnabled`, `queryParameterKeys` | On, with the junk-parameter list, maximum 30 keys |
| Key events | `eventName`, `countingMethod` | Once per session for leads, once per event for transactions |
| Event create rules | `destinationEvent`, `eventConditions`, `sourceCopyParameters` | Conditions audited against real event names |
| Custom dimensions | parameter name, scope | Registered before the parameter starts sending |

## B.3 Redirect map format

```csv
source,destination,code,reason,verified
/old-path/,/new-path/,301,slug restructure,2026-01-15
```

Verify with a request that does not follow redirects, and assert both the status code and the location header.

---

# Appendix C. The trap index

The complete list of "it reported success and did nothing", or "it reported failure and did something", from this manual. If something inexplicable is happening, read this list first.

| # | Trap | Section |
|---|---|---|
| 1 | Update endpoint silently ignores an unknown field and returns success | 3.4 |
| 2 | Endpoint strips backslashes twice, destroying a JSON blob, returns success | 3.4 |
| 3 | Pre-serialized value gets double-serialized and fatals on render | 3.4 |
| 4 | Content sanitizer strips inline styles, scripts, and vector markup on save, and the read path hides it | 3.4 |
| 5 | Save hangs but persists; a retry creates a duplicate | 3.4 |
| 6 | Featured image and terms passed at create time do not stick | 3.4 |
| 7 | Cache does not purge on API writes, especially for custom types | 3.4 |
| 8 | Page builder serves its own cached markup in front of the page cache | 3.4 |
| 9 | Base64 file upload truncates silently and corrupts the image | 3.4 |
| 10 | Future publish timestamp relative to server clock produces a 404 | 3.5 |
| 11 | API succeeds on one property form and 403s on the other | 4.1 |
| 12 | Indexing submission requires owner permission, not full-user | 4.1 |
| 13 | Machine-shaped queries at fake positions corrupt CTR and position averages | 4.2 |
| 14 | A new post type is public and linked but absent from every sitemap | 4.3 |
| 15 | robots.txt blocks the site's own author entity hub | 4.5 |
| 16 | IndexNow key hosted outside the root only authorizes its own subdirectory; 422 elsewhere | 4.6 |
| 17 | Batch submission success is a 200 with a null body, which looks like a failure | 4.6 |
| 18 | Redirecting an irrelevant URL to a hub creates a soft 404 | 4.7, 11.1 |
| 19 | Webmaster API wrapper mis-types the response and throws | 4.8 |
| 20 | Analytics parameter redaction replaces values, does not remove sessions | 5.5 |
| 21 | Analytics config writes need editor permission; reads work at viewer | 5.5 |
| 22 | An event create rule with an impossible condition sits looking legitimate forever | 5.3 |
| 23 | Duplicate measurement tags inflate users to 95 percent-plus new | 5.6 |
| 24 | Optimiser delays the consent script past the tag it should gate | 5.6 |
| 25 | Bot traffic with cache-bypass parameters inflates one channel only | 5.7 |
| 26 | An external citation returns 200 with an empty script-rendered shell | 6.3 |
| 27 | Key figures only inside a graphic or rendered by script are invisible to extraction | 6.3, 7.4 |
| 28 | Machine-readable file served from a dated upload path breaks on re-upload | 7.6 |
| 29 | Plugin free-text field HTML-escapes the content, malforming the file | 7.6 |
| 30 | Narrow headless window does not shrink the layout; fake overflow reports | 8.3 |
| 31 | Fixed-width frame hides horizontal overflow; page-level probe says fine while content is clipped | 8.3 |
| 32 | A child overflowing its parent crops visibly without changing page scroll width | 8.3 |
| 33 | Media queries add no specificity; a later base rule silently wins | 8.3 |
| 34 | Scoped link color rule out-specifies a button class, producing invisible button text | 2.6, 8.3 |
| 35 | Global theme image rule blows fixed-size logos up to natural size | 2.6 |
| 36 | Theme pseudo-element decoration overlaps the first character of a quote | 2.6 |
| 37 | Lazy-loader blanks data-URI images and empties raw iframes | 2.6 |
| 38 | Reduced-motion default renders an animated strip as one clipped item | 8.3 |
| 39 | Error-message text parsed for structured data; the format changed | 8.4 |
| 40 | Green text assertions with a visually broken render | 8.4 |
| 41 | Object literal used as a lookup map returns true for inherited names, causing false negatives | 8.4 |
| 42 | Sitelink impressions manufacture fake CTR opportunities | 10.4 |
| 43 | Wildcard redirect across non-corresponding slug families creates redirect-then-404 chains | 11.1 |
| 44 | Deleting the old asset before the cache serves the new one breaks the live image | 8.5 |
| 45 | Attachment title is not the filename; a schema image reference 404s | Appendix A |
| 46 | Minimal schema object stores cleanly and is silently omitted from the graph | Appendix A |
| 47 | Concurrent full-file write-back silently destroys another writer's appended entries | 12.6 |
| 48 | A dot-matches-newline substitution over a multi-entry file swallows everything to end of file | 12.6 |

---

# Appendix D. Quick reference sheets

## D.1 Blog pre-publish checklist

- [ ] Focus keyword in slug, title start, meta description, H1, first 10% of body, one subheading, one image alt, and the conclusion
- [ ] Density between 0.5 and 2.5 percent
- [ ] 2,500 words or more for a pillar
- [ ] Summary block, quick answers block, question-phrased subheadings, FAQ block, sources list
- [ ] Three or more internal links, contextual, all resolving
- [ ] External sources verified as real documents, each domain once, new domains introduced
- [ ] One earned dofollow, everything else nofollow
- [ ] Unique real photograph, keyword file name, alt, title, caption, registry updated
- [ ] Varied data visualizations, authored at column width, spread through the whole post including the second half
- [ ] One styled contextual CTA at 75 to 85 percent depth
- [ ] Zero em dashes, zero en dashes, zero banned hype vocabulary
- [ ] Structured data present and valid
- [ ] Author set to the real author, not the API user
- [ ] Publish date in the past relative to the server
- [ ] Scoring gate passed
- [ ] Rendered and inspected at desktop and mobile
- [ ] Live URL returns 200 and matches the intended content
- [ ] Submitted to both indexing mechanisms
- [ ] Logged in the state document

## D.2 Weekly operational check

- [ ] Indexing states for anything published in the last two weeks
- [ ] New 404s
- [ ] Sitemap index and children all 200
- [ ] Search console errors and manual actions
- [ ] Key events still firing
- [ ] Broken internal and external links
- [ ] Backups present

## D.3 Monthly report inputs

- [ ] Three equal 30-day windows, search console: clicks, impressions, CTR, position, brand and non-brand split
- [ ] Analytics: sessions, engaged sessions, key events, by channel and by landing page, parameter-cleaned
- [ ] Second engine: clicks, impressions, AI citation report
- [ ] Indexation census by page type
- [ ] Publishes and changes shipped, with dates
- [ ] Answer-engine prompt-set results
- [ ] Core vitals for the top pages

## D.4 The one-line rules

1. Never trust a write response; read it back.
2. Never ship a visual you have not looked at.
3. Never quote a number you have not verified.
4. Never build a page without a demand number.
5. Never redirect to something that is not a genuine equivalent.
6. Never bump a date without a real edit.
7. Never put a credential on a command line.
8. Never delete before the replacement is confirmed live.
9. Never let one tool's success payload be your evidence.
10. Write down the gotcha the day you find it.

---

# Appendix E. Glossary

Terms used in this manual, defined the way they are used here.

| Term | Definition |
|---|---|
| AEO | Answer engine optimization. Work aimed at being cited inside an AI-generated answer rather than at a blue-link ranking |
| GEO | Generative engine optimization. Used interchangeably with AEO by most practitioners; where a distinction is drawn, GEO emphasizes the generation surface and AEO the retrieval and citation step |
| Answer engine | Any system that answers a question directly, whether an AI assistant, an AI answer panel in a search results page, or a chat interface with retrieval |
| Bootstrap | The Part 0 sequence for taking a site from no instrumentation to full instrumentation |
| Bridge | A small purpose-built API endpoint bundle you control, filling the gaps the stock content API leaves (Part 3.3) |
| Buyer intent | The commercial stage a query implies, from category-informational through to transactional |
| Cannibalization | Two or more of your own URLs receiving impressions for the same query, splitting signals so neither wins |
| Content model | The post types, taxonomies, and custom fields that define how content is stored |
| Crawl budget | The finite crawling a search engine will spend on a site; wasted on parameter variants, thin archives, and attachment pages |
| Demand gate | The rule that no page is built without a verified impression or volume figure attached to it |
| E-E-A-T | Experience, expertise, authoritativeness, trust. The quality framing search raters use, implemented through real authors, real credentials, and verifiable claims |
| Gatekeeper | One of the four factors that decide whether a shortlisted page is cited by an answer engine at all (Part 7.1) |
| Hub and spoke | A hub page linking to every child page in a content type or cluster, with each child linking back |
| Key event | An analytics event marked as a business outcome, formerly called a conversion |
| Machine-shaped query | A prompt-like string appearing in search-console data that is not a human search, and which corrupts averages if left in |
| Page type | One of the repeated templates a site is built from, each with a fixed purpose, schema payload, and quality gate (Part 2.2) |
| Parameter pollution | Query-string variants of the same page fragmenting analytics and index coverage |
| Render-verify | Rendering a page in a browser and visually inspecting it before declaring the work done |
| Sitelink artifact | Secondary pages logging position-one impressions for a brand query while the homepage takes the click, producing fake CTR opportunities |
| Snippable answer | A self-contained answer that still makes sense when lifted out of its surrounding context |
| Soft 404 | A page that returns a success status while offering no useful equivalent content, including a redirect to an unrelated destination |
| State document | The single canonical file recording what is done, what is pending, and on whom it is blocked (Part 1.2) |
| Trap | A documented case where a tool reports success while doing nothing, or reports failure while having succeeded (Appendix C) |
| Verification block | The end-of-part checklist that turns a section from advice into an audit |

---

*End of manual. When a new pattern, trap, or discipline is discovered in real work, generalize it and add it to the relevant part. A manual that stops growing is a manual that has stopped being used.*
