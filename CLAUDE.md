# Method and Inquiry — Claude Project Context

## What this project is

A public, citable educational resource hub for research methods, serving BA, MA, and PhD students. Covers both methodological/theoretical topics (literature review, research design, epistemology, experiments) and implementation topics (R, data cleaning, visualization, regression).

Built with **Quarto**, hosted on **Netlify**, deployed to a custom domain (TBD).

## Architecture — read this first

**The hub is authoritative.** Course sites link into the hub. Content flows outward, never inward.

- `resources/` — the core library of individual resource pages
- `tracks/` — curated thematic learning paths that sequence resource pages
- `blog/` — editorial commentary and updates
- `teaching.qmd` — a single page listing courses with links to their separate sites

Course sites are separate deployments and are not mirrored or reproduced here. The hub has no course-specific content. Tracks may loosely reflect course sequences but are written as general learning paths, not course companions.

## Conventions

### Resource page granularity
Default unit is **workflow-level**: one page per meaningful task or concept a student sits down to do or understand (20–40 min). Titles are action- or understanding-oriented: "Reshaping Data from Wide to Long", "Understanding Statistical Power".

Exception: short **concept pages** are allowed where no workflow framing makes sense ("What is Tidy Data?", "What is Epistemology?"). Test: *can a student finish this page and have accomplished or understood one specific thing?*

### Front matter schema
Every resource page must include this front matter exactly:

```yaml
---
title: ""
description: ""
author: "Claudius Gräbner-Radkowitsch"
date: YYYY-MM-DD
date-modified: YYYY-MM-DD
image: ../assets/images/placeholder.png

learning-objectives:             # MANDATORY — 2–4 bullet points, each a concrete skill or understanding
  - "Understand what tidy data is and why it matters"
  - "Use pivot_longer() to reshape a wide dataset"

categories:     # thematic tags, PLUS the content type and every level again —
  - [at least one thematic tag]   # the listing filter reads this field only
  - tutorial
  - BA
  - MA

level:
  - BA          # BA | MA | PhD — list all that apply

content-type:   # exactly one of: tutorial | video | slides | reading | exercise | concept

citation:
  id: graebner2026-[slug]
  type: entry-encyclopedia
  container-title: "Method and Inquiry"
  editor:
    - name: "Claudius Gräbner-Radkowitsch"
  url: https://euf-methodology-hub.netlify.app/resources/[slug]
---
```

**Why `entry-encyclopedia` and not `entry`.** Quarto maps the CSL type to a
BibTeX entry type, and only some of them have a container field. `entry`
becomes `@misc`, which has nowhere to put `container-title` — so
"Method and Inquiry" appears in the human-readable "cite as" line but is
silently dropped from the BibTeX. `entry-encyclopedia` becomes
`@inreference`, which renders `booktitle = {Method and Inquiry}` while
leaving the "cite as" line identical. Never use `entry`, `webpage`, or
`article` here; they all lose the container.

**Why every page needs an explicit `id`.** Without it, Quarto derives the
BibTeX key from author and year, so *every* page on the hub generates the
identical key `gräbner-radkowitsch2026` — a student citing two hub pages
gets a collision, and the non-ASCII `ä` breaks classic BibTeX workflows.
The convention is `graebner2026-[slug]`: ASCII-only, and unique because
slugs are unique. Use the page's own year if it is not 2026.

`learning-objectives` must be concrete and action-oriented — what a student can *do or explain* after finishing the page, not a description of what the page covers. "Understand the difference between wide and long format" is acceptable. "This page covers data reshaping" is not. Aim for 2–4 objectives; more than 4 is a sign the page scope is too broad.

### Level differentiation
Pages are written at **BA level by default**. There are two sanctioned patterns for handling level differences:

**Pattern 1 — inline callout (default)**
Use this when the page is fundamentally the same workflow or concept for all levels, with added depth for MA/PhD. MA/PhD-specific content is wrapped in a custom callout:

```markdown
::: {.callout-note .level-advanced}
## 🎓 MA / PhD
Content here.
:::
```

**Pattern 2 — separate pages per level (explicit exception)**
Use this when the conceptual treatment genuinely differs across levels — not just in depth but in framing, assumed knowledge, or purpose — and merging them into one page would make both versions worse. Examples: an epistemology page for BA students introducing the concept from scratch vs. a PhD page engaging with the literature; a statistics page that uses intuition and visuals for BA vs. formal notation for PhD.

When using separate pages:
- Each page is a standalone `.qmd` with its own front matter
- The `level` field contains only the single applicable level (`BA`, `MA`, or `PhD`)
- Add a prominent callout at the top of each page flagging the intended level and linking to sibling pages:

```markdown
::: {.callout-note}
## 📖 Level: BA
This page is written for BA students. There is also a version for
[MA/PhD students](../epistemology-phd.qmd).
:::
```

Level callouts (both this Pattern 2 sibling-link callout and the Pattern 1
`.level-advanced` MA/PhD callout) use `callout-note` so they render in EUF
blue — never `callout-tip` (green).

- File naming convention: `[topic]-ba.qmd`, `[topic]-ma.qmd`, `[topic]-phd.qmd`
- All sibling pages share the same thematic tags so they appear together in the resource library

**Deciding between the two patterns**
Default to Pattern 1. Switch to Pattern 2 only when you find yourself writing a callout block so large and structurally different that it dominates the page — that is the signal a separate page is warranted. If in doubt, start with Pattern 1 and split later.

### Tags
Use existing tags from the taxonomy before inventing new ones. Current tags:

**Thematic** (go in `categories:`): `data-cleaning`, `R`, `visualization`, `experiments`, `statistics`, `regression`, `causal-inference`, `literature-review`, `research-design`, `qualitative-methods`, `reproducibility`, `quarto`, `survey-methods`, `epistemology`, `artificial-intelligence`, `philosophy`, `logic`, `argumentation`, `mixed-methods`, `interviews`, `case-study`, `measurement`, `indicators`, `institutions`

**Content type**: `tutorial`, `video`, `slides`, `reading`, `exercise`, `concept`

**Level**: `BA`, `MA`, `PhD`

**Where each kind of tag goes.** Content type and level each have their own
dedicated front-matter field (`content-type:`, `level:`) **and** are repeated in
`categories:`. Both are required, and the duplication is deliberate: the
dedicated fields are the schema, but the filter panel on
`resources/index.qmd` is a Quarto listing whose `filter-ui` reads `categories`,
so a tag that appears only in `level:` or `content-type:` is invisible to the
filter. The `assets/scripts/multi-select-filter.html` script is what splits the
combined `categories` list back into the three panel sections (Topics, Level,
Content type). So a tutorial for BA and MA students carries its thematic tags
plus `tutorial`, `BA`, and `MA` in `categories:`, and also sets
`content-type: tutorial` and `level: [BA, MA]`.

Note: `tidyverse` has been retired as a tag — use `R` instead.

New thematic tags may be added when genuinely needed — add them to this file.

### Data files
- **In the repo:** synthetic/self-generated data, small modified external datasets, small freely redistributable datasets
- **On OSF (linked, not hosted):** large datasets, verbatim third-party data, datasets where acquisition is part of the learning
- Data files live in `resources/data/` — co-located with the resource library (all pages are in `resources/`, so `resources/data/` is shared across all pages)
- R scripts go **in the `.qmd` file as code blocks** by default; standalone `.R` files only when genuinely needed

**World Bank data outside the WDI.** The `WDI()` function queries one database
only — source 2, the World Development Indicators. Several World Bank datasets
live in their own sources and are invisible to it: the Worldwide Governance
Indicators are source 3, with prefixed codes such as `GOV_WGI_CC.EST`. Asking
`WDI()` for one of those returns "indicator was not found", which is easy to
misread as a retired code. Query those sources directly instead:

```
https://api.worldbank.org/v2/country/all/indicator/<CODE>?source=<N>&format=json&per_page=20000&date=<start>:<end>
```

and parse with `jsonlite::fromJSON()`. `https://api.worldbank.org/v2/sources?format=json`
lists the source ids. Two traps worth knowing: the response mixes regional and
income aggregates in with countries (join against
`WDI::WDI_data$country` filtered on `region != "Aggregates"` to drop them), and
a handful of entities come back with an empty `countryiso3code`, which silently
collide with each other when the data are pivoted wide. Wrap the download in an
`eval: false` chunk and commit the resulting cache file, as
`resources/measuring-institutions-wgi.qmd` does.

### File naming
- Resource pages: `kebab-case.qmd` matching the page title closely
- Data files: `kebab-case.csv` / `.rds` etc.
- Images: `kebab-case.png` in `assets/images/`
- Track pages: `kebab-case.qmd` in `tracks/`

### Tracks
Each track page has three parts:
1. Editorial intro (who it is for, what they will be able to do)
2. Manually ordered core sequence with one-sentence annotation per resource
3. Auto-generated "Related resources" listing filtered by relevant tags

### Citability
Every resource page auto-generates a citation block via Quarto's citation feature. The `editor` field is always `Claudius Gräbner-Radkowitsch`. When future contributors add pages, they appear as `author`; the editor field stays the same.

**Co-authored pages (more than one author).** A page with two or more authors must list them in **both** places, or the generated BibTeX comes out wrong:

1. the top-level `author:` (drives the byline and Google Scholar metadata), as a YAML **list** — never a single `"A & B"` string;
2. an explicit `author:` inside the `citation:` block (drives the BibTeX/CSL citation).

Both are required. If you set only the top-level `author:` list, Quarto folds the project-level author from `_quarto.yml` into the citation appendix on top of your list, duplicating the lead author in the BibTeX (e.g. `Gräbner-Radkowitsch, Claudius and Gräbner-Radkowitsch, Claudius and Kothe, Anna-Katharina`). The explicit `citation.author` overrides that merge. The `editor` stays a single `- name:` entry regardless.

```yaml
author:
  - "Claudius Gräbner-Radkowitsch"
  - "Anna-Katharina Kothe"

# …

citation:
  id: graebner2026-[slug]
  type: entry-encyclopedia
  container-title: "Method and Inquiry"
  author:
    - name: "Claudius Gräbner-Radkowitsch"
    - name: "Anna-Katharina Kothe"
  editor:
    - name: "Claudius Gräbner-Radkowitsch"
  url: https://euf-methodology-hub.netlify.app/resources/[slug]
```

Single-author pages need only the single-string `author:` shown in the schema above; they are unaffected by this merge.

### Heading hierarchy
Resource pages use a consistent three-level heading structure, starting at
level 2:

| Level | Markdown | Use |
|-------|----------|-----|
| 1 | `#` | **Never used in the body.** Reserved for the page title, which Quarto renders from the `title:` field |
| 2 | `##` | Main sections (Introduction, background, exercises, etc.) |
| 3 | `###` | Subsections within a main section |
| 4 | `####` | Sub-subsections |

**Why the body starts at `##`.** Quarto renders the `title:` field as an
`<h1 class="title">`. A body section written as `#` therefore becomes a
*second* `<h1>` on the page, and a page with four sections emits five of them.
Screen readers and search engines both read the heading levels as the
document's outline, and that outline must have exactly one top-level entry.
Starting the body at `##` gives the page a single `<h1>` and nests every
section beneath it.

Section numbering is unaffected: `number-depth: 3` in `_quarto.yml` numbers
levels 2 and 3, so main sections come out as 1, 2, 3 and subsections as 1.1,
1.2 — exactly as before. The depth counts absolute heading levels, so it must
stay at 3 for two numbered levels; dropping it back to 2 would leave
subsections unnumbered.

**Callout titles** use `##` inside the `:::` fence — this is callout syntax, not
a page heading, and should never be promoted or demoted. Quarto renders them as
the callout's own header, not as an `<h2>`, so they never enter the document
outline and they do not conflict with a `##` section heading.

Body content always starts at level 2. Never use `#` in the body.

### Video lecture sections
When a resource page has an embedded video, place it under a level-2 unnumbered heading immediately after the front matter (before the introduction):

```markdown
## Video lecture {.unnumbered}
```

Use this exact casing and `{.unnumbered}` to suppress the auto-numbering from `_quarto.yml`.

### Callout boxes
All callout boxes are **collapsed by default** via a global JavaScript snippet (`assets/scripts/collapse-callouts.html`). Do not add `collapse="true"` to individual callouts — that would duplicate the global behaviour and produce double toggle buttons. Write callouts without any collapse attribute; the script handles the rest.

### Relative paths
**Never hardcode the domain or Netlify URL** anywhere in `.qmd` files. Always use relative paths for internal links. This ensures the custom domain migration is seamless.

## Folder structure

```
methods-hub/
├── _quarto.yml
├── index.qmd
├── about.qmd
├── teaching.qmd                  ← single page: list of courses with external links
├── CONTRIBUTING.md
├── CLAUDE.md
├── README.md
│
├── resources/
│   ├── index.qmd                 ← Quarto listing (searchable, filterable)
│   ├── [resource-slug].qmd       ← all resource pages live here, flat
│   └── data/                     ← shared data folder for all resource pages
│
├── tracks/
│   ├── index.qmd
│   └── [track-name].qmd
│
├── blog/
│   ├── index.qmd
│   └── YYYY-MM-DD-slug/
│       └── index.qmd
│
└── assets/
    ├── styles/
    │   └── custom.scss
    └── images/
```

**Flat structure rationale:** All resource pages live directly in `resources/` with no subfolders. URLs are `/resources/[slug]` — permanently tied to content identity, not to any organisational category that might change. Discovery and browsing are entirely tag-driven via the listing's filter panel.

## Deployment

**Deployment is CLI-driven, not GitHub-driven.** Netlify is *not* connected to
this repository and never builds anything: it only receives a finished `_site/`
uploaded by `quarto publish netlify`. Pushing to GitHub therefore does **not**
deploy, and deploying does **not** commit. Both steps are needed, and they are
independent.

The double-clickable **`Update.command`** in the repo root is the normal way to
publish. It compares every source file against the `.last-publish` timestamp,
lists what changed, then runs `quarto render` followed by
`quarto publish netlify --no-render`. Delete `.last-publish` to force a full
redeployment.

The Netlify site id lives in `_publish.yml`, which is committed — with it
present, publishing runs without prompting.

- `_site/` is **git-ignored**. Never commit it, and never hand-edit it.
- `_freeze/` **is** committed, on purpose: it caches executed R output, so a
  fresh clone renders without re-running every chunk.

(Until September 2026 the site was deployed the other way round — `_site/` was
committed and Netlify served it straight from the repo. If you find
documentation or scripts that assume that, they are stale.)

### Daily workflow

**While writing a single page** — live preview, only that file re-renders on save:
```bash
quarto preview resources/[page].qmd
```

**After finishing a page** — render the page and update the listing:
```bash
quarto render resources/[page].qmd
quarto render resources/index.qmd
```

**Full rebuild** — only when making structural changes, adding a new track, or before a significant release:
```bash
quarto render
```

**Deploy** — double-click `Update.command`, or from a terminal:
```bash
quarto render && quarto publish netlify --no-render
```

**Commit** — a separate step, and not optional. `_site/` is ignored; everything
else, `_freeze/` included, should be committed:
```bash
git add -A
git commit -m "add: [description]"
git push
```
Netlify picks up the new `_site/` immediately. No build triggered.

### Keeping local builds fast

- `freeze: auto` is set in `_quarto.yml` — only pages whose source changed since last render get re-executed
- Keep R code in resource pages light — load data, produce one or two outputs, nothing more
- Heavy computation belongs in a separate script; save output as `.rds` or a plot file and read it on the page
- Use `#| cache: true` on any slow chunk that doesn't change often

## What Claude Code should never do

- Hardcode the domain URL in content files
- Create resource pages without the full front matter schema, including `learning-objectives`
- Write `learning-objectives` as page descriptions rather than concrete student-facing skills ("This page covers X" is wrong; "Explain X" or "Apply X to Y" is correct)
- Invent new tags without adding them to the taxonomy in this file
- Put data files anywhere other than `resources/data/`
- Write course-specific content into resource pages — resource pages are general
- Create a `courses/` folder or any course-specific pages — course sites are separate deployments
- Duplicate content that already exists as a resource page
- Create separate pages per level without following the Pattern 2 naming convention and sibling-link callouts defined in the level differentiation section
- Add a Netlify build command or suggest configuring Netlify to run `quarto render`
- Remove `_site/` or `_freeze/` from version control
- Suggest running `quarto render` (full) when only a single page has changed
- Use `#` anywhere in the body — that level belongs to the page title alone, and body sections always start at `##`
- Use `# Video lecture` (level 1) for video sections — always use `## Video lecture {.unnumbered}`
- Lower `number-depth` below 3 — it counts absolute heading levels, and 3 is what numbers both section levels now that the body starts at `##`
- Add `collapse="true"` to individual callouts — the global JS script collapses all callouts automatically
