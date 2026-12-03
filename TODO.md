# Open todos — Method and Inquiry

Working list of known gaps. Items are removed once done, not ticked off.

## Content

### Git and GitHub with RStudio — bring up to schema, then republish

`resources/git-github-rstudio.qmd` was written in October and accidentally
published without the hub's front matter. It is now **excluded from rendering**
(see the negation in the `project: render:` list in `_quarto.yml`) and removed
from `_site`, so it is no longer live. To bring it back:

- Add the full front matter schema: `description`, `image`, `learning-objectives`
  (2–4 concrete skills), `categories` (thematic tags **plus** `tutorial` and the
  levels), `level`, `content-type`, and the `citation` block with an explicit
  `id: graebner2026-git-github-rstudio`.
- Replace `date: last-modified` with fixed `date:` / `date-modified:` values.
  With `last-modified` the page's date — and therefore its position in the
  date-sorted resource listing — changed on every render.
- Drop the page-level `format:` block; the project-level settings in
  `_quarto.yml` already cover `toc`, numbering and code tools.
- Decide on the heading level once the site-wide question below is settled.
- Remove the render exclusion from `_quarto.yml`.

The page also promises a **second page on Git workflows** ("I will add a post on
this shortly") — commit, push, pull, branches, resolving conflicts in RStudio.
That page does not exist yet. Either write it, or drop the promise.

## Site-wide

### Move body headings from `#` to `##`

`##` is the better practice, and the current CLAUDE.md rule ("body content
always starts at level 1") is wrong. Quarto renders the page title as an
`<h1 class="title">`, so a body that starts at `#` emits several `<h1>`
elements per page — five on `resources/logarithms-introduction.qmd`, for
instance. Screen readers and search engines both read the heading levels as a
document outline, and that outline should have exactly one top-level entry. The
pages that already start at `##` (`about.qmd`, `teaching.qmd`, `index.qmd`,
`tracks/index.qmd`, `tracks/statistics-recap.qmd`, the one blog post, and
`resources/git-github-rstudio.qmd`) render with a single `<h1>` and sections
still numbered 1, 2, 3.

Scope of the change: **734 headings across 54 pages** (362 at `#`, 339 at `##`,
33 at `###`). It needs to be done with a script that shifts every heading down
one level while skipping

- `#` comment lines inside R code chunks, and
- `##` callout titles inside `:::` fences, which are callout syntax and must
  stay as they are.

Two further changes belong with it:

- `number-depth: 2` in `_quarto.yml` must become `3`. The depth counts absolute
  heading levels, so after the shift a depth of 2 would number only the top
  level and leave subsections unnumbered.
- The heading-hierarchy table in `CLAUDE.md`, its "never use `##` as the first
  heading level" rule, and the `# Video lecture {.unnumbered}` and
  `# References {.unnumbered}` conventions all have to be rewritten to match.

Do it as a single commit of its own, followed by a full render and a look at a
few pages, since it touches every content page on the site.

## Visual

### Replace placeholder images

Six resource pages and all six track pages still use
`assets/images/placeholder.png`:

- `resources/accessing-development-data-in-r.qmd`
- `resources/human-development-and-social-indicators.qmd`
- `resources/income-output-and-complexity-indicators.qmd`
- `resources/measuring-inequality-and-poverty.qmd`
- `resources/measuring-institutions-wgi.qmd`
- `resources/theory-ladenness-of-observation.qmd`
- all of `tracks/*.qmd`

## Structure

### Two learning tracks are missing

Fifteen resource pages belong to no track, and they fall into two coherent
clusters that would each make a track:

**Philosophy of science and argumentation** — `epistemology-ba`,
`scientific-explanation-deductive-nomological-model`,
`theories-models-hypothetico-deductive-method`,
`propositional-logic-operators-truth-tables-syllogisms`,
`constructing-and-reconstructing-arguments`,
`evaluating-arguments-validity-soundness-fallacies`.

**Qualitative and mixed methods** — `qualitative-vs-quantitative-research`,
`conducting-research-interviews`, `case-study-research-design`,
`mixed-methods-and-methodological-pluralism`,
`intro-to-systematic-literature-review`.

The remainder are standalone by design or belong to an existing track's
"Related resources" only: `experiments-in-r`, `hypothesis-testing-exercises`,
`using-ai-for-r-coding`, `git-github-rstudio`.

### An MA/PhD epistemology page was planned but never written

`resources/epistemology-ba.qmd` is a Pattern 2 page (level-specific), so it was
meant to have an `epistemology-phd.qmd` sibling. The sibling link has been
removed for now, since it pointed at a page that does not exist. If the sibling
is written, restore the callout link in both directions.

## Housekeeping

### Two data files are now unused

`resources/data/firm_growth.csv` and `resources/data/marketing_efficiency.csv`
were only used by the log and quadratic examples that were removed from
`resources/linear-regression-r.qmd` when that material was consolidated into
`resources/logs-and-functional-forms-in-regression.qmd`. No page reads them any
more. Delete them, or reuse them in an exercise.

### `collapse="true"` on individual callouts

Five pages still set `collapse="true"` on individual callouts. The global
`assets/scripts/collapse-callouts.html` already collapses every callout, so
these produce a duplicated toggle. Find them with:

```
grep -rln 'collapse="true"' resources tracks
```
