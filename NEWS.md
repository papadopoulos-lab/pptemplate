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
