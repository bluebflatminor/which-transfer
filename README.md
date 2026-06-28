# which-transfer

**Same Verb, Two Operations** — a field note on the two operations the word *transfer* hides in photonic integration, and the measurement question that surfaces when one of them reaches manufacturing scale.

📄 **Read the page:** https://bluebflatminor.github.io/which-transfer/ *(after Pages is enabled)*

---

## The claim

In integrated photonics, "transfer" names two physically different operations:

- **Coupon — device-level.** Micro-transfer-printing: a fabricated device membrane is lifted by a stamp and placed on a low-loss waveguide. It fails *mechanically* — release stress, coupon collapse, misalignment.
- **Film — materials-level.** Placing an atomically-thin sheet (graphene, a 2D layer) onto an oxide. It fails as *wrinkles, tears, polymer residue, a doping shift*.

Same word, different physics, different yield story, different evidence that the transfer even worked. So when a heterogeneously-integrated device comes back "transfer-limited," the term is carrying two unrelated diagnoses at once — and the fix depends entirely on which one was meant.

> The word should make you ask *which transfer*. Usually it doesn't.

## The question that follows

On the film side, optical quality is still certified by **cut-back** — fabricate test structures of varying length, measure insertion loss, regress loss against length. The method is dependable, well understood, and destructive.

The open question is not whether cut-back is *scientifically valid* — it plainly is. It is whether destructive sampling stays *economically representative* as the work moves from a research line (a handful of structures) to a pilot line (hundreds of devices per wafer, several wafers a week) — or whether the field will eventually want a non-destructive, on-stack measure taken **before** the material enters the device, rather than after.

This is not a call for a standard. It is a marker — naming a latent gap while it is still latent.

## Status

A field note, not a proposal. Reviewed for clarity; **not** experimentally validated. The single input that would actually test it is a reply from someone who runs one of these lines — see [Contributing](#contributing).

## Evidence

References were retrieved June 2026 from primary sources. **Per project workflow, resolve every DOI before reuse.**

1. *Centimetre-scale micro-transfer printing for heterogeneous integration of thin-film lithium niobate with silicon photonics* — process mechanics: PDMS stamp pick-up by fast retraction, transfer by slow retraction, sacrificial-oxide undercut. `arXiv:2412.15157`
2. *InAs/InP quantum-dot C-band single-photon source integrated by micro-transfer printing* — coupon thickness (sub-µm to ~20 µm); stress-induced damage and coupon collapse on release. `arXiv:2411.16490`
3. *Mixed-dimensional heterostructures by micro-transfer printing of InP thin films onto monolayer graphene and MoS₂* — the two routes meeting in one process. `doi:10.1007/s11664-025-11884-w`
4. *Present and future of micro-transfer printing for heterogeneous photonic integrated circuits* — materials span (LiNbO₃, PZT, BTO, 2D materials, Ce:YIG, QD films); maturity gaps named as supply chain, integration yield, device reliability. `APL Photonics 9, 010901 (2024) · doi:10.1063/5.0181099`
5. *Nanotechnologies — Classification framework for graphene-related 2D materials* — descriptors for sheet and particle forms; a materials-classification tier, not device integration. `ISO/TS 9651:2025 · iso.org/standard/84232`
6. *Nanomanufacturing — sheet resistance of graphene-based films by terahertz time-domain spectroscopy* — non-contact electrical characterization on test films; not an optical or on-stack measurement. `IEC TS 62607-6-10:2021 · webstore.iec.ch/publication/28888`

The **film-route failure modes** describe established transfer phenomenology and are stated without a single-source citation by design. References [1]–[4] were retrieved June 2026 from primary sources; standards [5]–[6] were verified against the ISO and IEC catalogues the same month. No claims remain flagged for verification.

## Contributing

The most useful contribution is a **counter-example**: a point where destructive sampling does or doesn't break at volume, from someone who has actually measured it. Corrections to the taxonomy or to the references are equally welcome. Open an issue.

## Files

| File | What it is |
|------|------------|
| `index.html` | The page — self-contained, no build step. Light/dark mode, print stylesheet, keyboard-focusable, reduced-motion respected. |
| `README.md` | This file. |

To publish: enable **GitHub Pages** on the default branch, root folder. The page serves from `index.html` at the repository root.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — this work is dedicated to the public domain. No rights reserved; attribution is appreciated but not required. Full text in [`LICENSE`](LICENSE).

---

*Solbakken Research Initiative · 2026*
