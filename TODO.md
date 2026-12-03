# Open todos — Method and Inquiry

Working list of known gaps. Items are removed once done, not ticked off.

## Deployment

### The site has not been published since 15 October

Everything below the line is committed and pushed, but Netlify is not connected
to this repository, so **pushing deploys nothing**. The live site still serves
the October build. Publish with the double-clickable `Update.command`, or:

```
quarto render && quarto publish netlify --no-render
```

`_site` is already rendered and consistent with the current `_quarto.yml`, so
the publish needs no preparation. What is waiting to go live:

- **Logs and Other Functional Forms in Regression**, and its place as step 4 of
  the Introduction to Regression in R track.
- The consolidation that followed it: the corrected skewness advice on the
  logarithms page, and the removal of the duplicated log and quadratic examples
  from Linear Regression in R.
- **Comments on every page.** They were on 22 of 51 resource pages; the giscus
  configuration now sits once in `_quarto.yml`, so all of them have comments
  except the landing and listing pages.
- **Body headings now start at `##`**, so every page has a single `<h1>`.
  Section numbering is unchanged. External deep links are safe: Quarto wraps
  each section in `<section id="...">` with the id slugified from the heading
  text, and only the `class="levelN"` beside it changed, so a link such as
  `/resources/logarithms-introduction.html#what-are-logarithms` still resolves.
- **The Git and GitHub with RStudio page disappears from the site**, including
  from the resource listing, the search index and the sitemap. Its URL,
  `/resources/git-github-rstudio.html`, will 404. It was live from 15 October,
  so if it has been linked from a course site or a mail, that link breaks until
  the page is brought up to schema (see below).
- The dead epistemology sibling link, and the duplicated callout toggles.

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
- Nothing to do about its heading levels: it already starts at `##`, which is
  now the site-wide convention.
- Remove the render exclusion from `_quarto.yml`.

The page also promises a **second page on Git workflows** ("I will add a post on
this shortly") — commit, push, pull, branches, resolving conflicts in RStudio.
That page does not exist yet. Either write it, or drop the promise.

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
