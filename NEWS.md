# pptemplate 0.3.5

* The shared workflow calls the workflow of checkit, with the same inputs.

# pptemplate 0.3.4

* The static checks fail when an article holds more than 2500 authored words, or a table cell holds more than 30. No input changes these limits.
* The shared workflow takes a new input, `word-limits`, with lines `<path>: <words>` for text files that are not articles.

# pptemplate 0.3.3

* The static checks have eight more linters. They report code that never runs,
  blocks of code in comments, and mistakes such as `x == NA`.
* The static checks fail when the documentation names a function of swereg,
  batchit or mht that does not exist.
* The static checks run `pkgdown::check_pkgdown()`, so a help page that is
  missing from the reference index fails in the first job, not the last.

# pptemplate 0.3.2

* The lint gate scores each method of an R6 class on its own, and then the
  rest of the `R6Class()` call. Before, it added up every method, so a class
  of simple methods failed.

# pptemplate 0.3.1

* The shared workflow takes a new input, `cran-snapshot`, a Posit Package
  Manager snapshot date in the form `YYYY-MM-DD`. Each job builds the URL from
  the Ubuntu codename of its runner. batchit kept `noble` in a hand-copied URL
  after the runner moved to Ubuntu 26.04, and its pkgdown job failed.
* The job stops with an error when a caller sets both `cran` and
  `cran-snapshot`, or when `cran-snapshot` is not a `YYYY-MM-DD` date.
* To migrate a caller, replace `cran: <P3M URL>` with
  `cran-snapshot: "<date>"` in its `with:` block.

# pptemplate 0.3.0

* **This release renames the package from `pkgdowntemplate` to `pptemplate`.**
  The GitHub repository is now `papadopoulos-lab/pptemplate`.
* **Every consuming package MUST change two lines.** Set
  `Config/Needs/website: papadopoulos-lab/pptemplate` in its `DESCRIPTION`, and
  `template: package: pptemplate` in its `_pkgdown.yml`. No markup, CSS or SCSS
  rule changes. The `rw-` class prefix is unchanged, so no consuming package's
  `index.md` needs an edit.
* **This release adds the shared reusable workflow
  `.github/workflows/r-package.yml`.** It runs `loc-limit`, then `R-CMD-check`,
  then `pkgdown`. Every consuming package calls it by full commit SHA, so one
  edit here cannot change a caller's gate without a diff in that caller.

# pkgdowntemplate 0.2.1

* The family strip is reordered to **swereg, batchit, mht**. 0.2.0 shipped it
  alphabetical, which put the study-specific classifier ahead of the package a
  reader actually arrives for. The new order walks outwards from the general to
  the specific: `swereg` builds the skeletons, `batchit` is what it dispatches
  with, `mht` is the classifier built on top. The reasoning is recorded as a
  comment above the component so the next person to add a package does not
  "fix" it back to alphabetical.
* No markup, CSS or structural change. Each consuming package picks the new
  order up on its next pkgdown build.

# pkgdowntemplate 0.2.0

* The shared footer now carries a family strip: a `<nav class="rw-family">` with a
  `packages ↗` label and links to batchit, mht and swereg, in alphabetical order.
  It is a custom `family_strip` footer component, added to `footer: structure: left`
  in `inst/pkgdown/_pkgdown.yml`.
* The `.rw-family` and `.rw-family-label` rules in `inst/pkgdown/extra.scss` already
  existed and were previously unused. They are unchanged; only the markup that uses
  them is new.
* Each consuming package picks the strip up on its next pkgdown build. No change is
  needed in a consuming package's own `_pkgdown.yml`.
