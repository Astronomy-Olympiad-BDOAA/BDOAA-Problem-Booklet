# Reference-table sources and numerical priority

## Primary reference

Fahim Rajit Hossain Shwadhin, [*জ্যোতির্বিজ্ঞানের যতকিছু — অলিম্পিয়াড ও অন্যান্য*](https://rajit13.github.io/research.html#astrobook), appendix.

The appendix's astronomical constants, solar and lunar quantities, planetary values, hydrogen spectral wavelengths, symbols, and astronomical units take precedence whenever another source uses different numbers.

## Secondary reference — Ioana A. Zelko

[IOAA Problems by Topic, 2007–2026](https://github.com/ioanazelko/ioaa-problem-book), particularly `latex/book.tex` and `latex/chapters/*.tex`.

This repository contains an organized transcription of competition questions and solutions. **It does not provide a single standalone universal constants appendix** in `latex/book.tex`; several problem solutions refer to constants from their respective original competition papers. Therefore, numerical values in the IOAA collection should be read in context rather than imposed globally.

Relevant comparisons:

| Quantity | Book appendix (primary) | IOAA collection (secondary) | Decision |
|---|---:|---:|---|
| Solar irradiance at Earth | 1366 W m⁻² | 1365.9 W m⁻² (chapter 4 example) | Keep **1366** |
| Mean Earth–Moon distance | 378,000 km | 384,399 km (chapter 1 example) | Keep **378,000** and flag the discrepancy for review |
| Schwarzschild radius for 1 solar mass | Not in base constants appendix | 2.952 km (chapter 10 problem) | Add **2.952 km** as supplementary reference |

## Priority policy

1. A value explicitly stated **inside a particular BDOAA problem** overrides any general table.
2. Otherwise, use the values in the published book’s appendix.
3. If absent there, consult Ioana Zelko's IOAA collection, retaining the context and conventions of the original question.
4. If absent from both but needed in a BDOAA problem, use an explicitly identified, suitably rounded supplementary value.

**Editorial flags:** The book’s values for lunar mass (7.4377 × 10²² kg) and mean Earth–Moon distance (378,000 km) differ from commonly adopted values (~7.342 × 10²² kg and ~384,400 km). The table retains the published values pending scientific review.

Changes to this reference section are intentionally restricted to the booklet's interior, leaving the cover, preamble and problem statements untouched.
