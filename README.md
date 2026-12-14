# stressmodel-paper

Compiled manuscript and supporting information artifacts for the dominance-hierarchy stress-gradient modeling paper (*dyadic belief dynamics, social dominance hierarchies, and glucocorticoid stress gradients*), served statically via GitHub Pages (`index.html`).

## Contents

- `index.html` — Landing page linking to the rendered manuscript and supporting information.
- `manuscript.html`, `manuscript.pdf`, `manuscript.docx` — Rendered manuscript builds.
- `supporting_information.html`, `supporting_information.pdf`, `supporting_information.docx` — Rendered supporting information builds.

## Note on Source & Errata

This repository distributes compiled manuscript outputs only; the manuscript source resides upstream. Unresolved `[TODO]` draft markers (`stressmodel-paper-001`: affiliation placeholder, confirmation tags, AI-assistance wording tag, and data-availability link) have been cleaned up in `manuscript.html`, while the binary builds (`manuscript.pdf` and `manuscript.docx`) await the next upstream Quarto rebuild. Known items to carry into the next upstream manuscript rebuild:

1. **Draft placeholders in binary builds (`stressmodel-paper-001`)**: Update the upstream Quarto source so `manuscript.pdf` and `manuscript.docx` match `manuscript.html` (no `[TODO]` placeholders; Data Availability pointing to the GitHub release/archival DOI upon acceptance).
2. **Abstract vs. Results (`stressmodel-paper-003`)**: The abstract states *"Purely dyadic belief dynamics never produced a linear order"*, whereas Results reports *"produced at most 2 of 20 Linear groups at any point"* ("never" applies only to the separate $\zeta = 0$ trait experiment, 0 of 40). Revise abstract wording to *"rarely (at most 2 of 20 groups at any point)"*.
3. **Wolf glucocorticoid citation (`stressmodel-paper-004`)**: Discussion cites `Mech (1999)` for dominant-high glucocorticoid gradients in wolves; `Mech (1999)` covers wolf pack social structure/division of labour without glucocorticoid data — cite `Sands & Creel (2004, Anim. Behav. 67:387–396)` for wolf glucocorticoid gradients and retain `Mech (1999)` for social structure only.
