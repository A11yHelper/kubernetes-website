---
title: Learn More Button Design
date: 2026-06-06
author: copilot
---

Summary
-------

Add a visually prominent "Learn More" button next to the existing Quickstart CTA on the homepage. The button will link to the same resource as the Quickstart button and reuse existing primary button styles.

Scope
-----

- Add markup for `learnMoreButton` beside `quickstartButton` in the hero template.
- Reuse existing `.button` styles for primary appearance. Optionally add a small layout tweak for spacing if desired.
- No separate JavaScript needed; simple anchor + button markup.

Design decisions
----------------

Approaches considered:

- Approach A — Mirror quickstart (chosen): Add an adjacent anchor that links to the same `.RelPermalink`. Minimal risk, consistent UX.
- Approach B — Link to separate Learn More doc: better UX if a different resource exists; requires the URL and content.
- Approach C — Add non-linked CTA placeholder: useful during iterative content planning, but not ideal for production.

Chosen approach: Approach A. Rationale: user requested the button and asked it link to the same target; reuse of existing styles keeps visual consistency and avoids CSS churn.

Implementation
--------------

Template change (already applied):

```html
<a href="{{ .RelPermalink }}"><button id="quickstartButton" class="button">{{ .LinkTitle }}</button></a>
<a href="{{ .RelPermalink }}"><button id="learnMoreButton" class="button" aria-label="Learn More">Learn More</button></a>
```

CSS
---

The site already defines `.button` with primary coloring. If additional separation is desired, add a small rule in `assets/scss/_custom.scss`:

```scss
.header-hero #learnMoreButton.button {
  margin-left: 0.75rem; // space between CTAs
}
```

Testing
-------

- Run `hugo server -D` and confirm both buttons appear side-by-side in the hero and both navigate to the tutorial page.
- Verify mobile wrapping and spacing looks reasonable.

Rollback
--------

Remove the added anchor/button markup from `layouts/page/home.html`.

Notes
-----

This spec is short and focused; if you want the Learn More button to point to a different docs page, update the anchor's `href` to the desired `.RelPermalink` or path and adjust any copy.

Commit message suggestion: "Add Learn More CTA next to Quickstart on home hero"
