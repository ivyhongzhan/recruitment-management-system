# Recruitment Lens: Pipeline Analytics Module

**Live demo:** [https://ivyhongzhan.github.io/assets/recruitment-lens.html](https://ivyhongzhan.github.io/assets/recruitment-lens.html)  
**Standalone file:** [`index.html`](index.html)

An interactive descriptive analytics view built by **Hong Zhan** (2026) for exploring cumulative stage progression, subgroup denominators, and application event timelines across 360 generated sample records.

## Capabilities

- **Cumulative stage progression:** Shows how many applications in the current view reached at least each hiring stage (`Applied`, `Screening`, `Interview`, `Offer`, `Hired`).
- **Linked subgroup filtering:** Filter by department, source channel, and application cohort, updating summary denominators and tables together.
- **Channel breakdown:** Compare interview and offer reach rates across five application channels using each channel's own application count as denominator.
- **Timeline explorer and CSV export:** Search individual records, inspect timestamped stage histories, and export the active filtered subset to CSV.

## Modular source and unit tests

- `web/index.html` & `web/styles.css`: Page layout and responsive styles
- `web/core.mjs`: Pure filtering, cumulative summary calculation, and CSV formatting functions
- `web/app.mjs`: DOM rendering, filter state, and detail drawer controls
- `web/data/synthetic_applications.json`: Sample dataset of 360 application records (`seed 20261105`)
- `web/core.test.mjs`: Node test suite

Run unit tests (Node 18+):

```bash
node --test analytics-lens/web/core.test.mjs
```
