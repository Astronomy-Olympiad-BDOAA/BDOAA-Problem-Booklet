# 🌌 BDOAA Problem Booklet

<p align="center">
  <a href="https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/stargazers">
    <img src="https://img.shields.io/github/stars/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet?style=for-the-badge&logo=github&label=Stars" alt="GitHub Stars">
  </a>
  <a href="https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/network/members">
    <img src="https://img.shields.io/github/forks/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet?style=for-the-badge&logo=github&label=Forks" alt="GitHub Forks">
  </a>
  <a href="LICENSE.md">
    <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-F15B53?style=for-the-badge" alt="BDOAA — All Rights Reserved">
  </a>
</p>

<p align="center">
  <em>A growing archive of Bangladesh Olympiad on Astronomy and Astrophysics problems for students, trainers, and educators.</em>
</p>


<p align="center">
  <a href="https://raw.githubusercontent.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/main/BDOAA_Booklet.pdf" target="_blank">
    <img src="https://img.shields.io/badge/Open%20Latest%20PDF-F15B53?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Open Latest PDF" />
  </a>
</p>

The **Open Latest PDF** button opens the current booklet PDF directly. The booklet is a work in progress; the PDF may change before the first formal release.

---

## ✨ Overview

The **BDOAA Problem Booklet** is an ongoing project to compile the problems of the **Bangladesh Olympiad on Astronomy and Astrophysics (BDOAA)** into a structured, accessible collection.

The present goal is to cover the **Regional and National rounds from 2018 through 2026**, preserving the development of the Olympiad while making earlier problems easier to study, teach from, and reference.

This repository is being developed collaboratively under the BDOAA organization. The current booklet initiative and compilation are being coordinated by **Fahim Rajit Hossain Shwadhin** ([GitHub](https://github.com/Rajit13), [ORCID](https://orcid.org/0009-0002-4699-8059)) together with BDOAA collaborators.

## 📚 Planned coverage

| Year | Regional Round | National Round |
|---|---|---|
| 2018 | Planned | Planned |
| 2019 | Planned | Planned |
| 2020 | Planned | Planned |
| 2021 | Planned | Planned |
| 2022 | Planned | Planned |
| 2023 | Planned | Planned |
| 2024 | Planned | Planned |
| 2025 | Planned | Planned |
| 2026 | Planned | Planned |

The structure may evolve as older papers are recovered, checked, typeset, and standardized.

## 🎯 Project goals

- Collect BDOAA Regional and National round problems in one maintained archive
- Preserve problems from earlier editions of the Olympiad
- Standardize notation, formatting, figures, and references where appropriate
- Make the material easier to use for Olympiad preparation and instructor training
- Maintain a transparent Git/GitHub history for corrections and future editions
- Build a foundation that can later support indexing by topic, year, round, and difficulty

## 🧭 Current status

**Work in progress.**

The repository is currently being organized and the 2018–2026 problem archive is being assembled. Problems and metadata may be added gradually rather than all at once.

Until a formal release is tagged, files in the repository should be treated as development versions.

## 🤝 Contributing

Contributions that improve the accuracy and usefulness of the archive are welcome, especially:

- locating missing Regional or National round papers
- checking problem statements against original papers
- correcting transcription or LaTeX errors
- reconstructing diagrams at publication quality
- checking units, notation, and numerical constants
- improving indexing and metadata

### Suggested workflow

1. Fork this repository
2. Create a separate branch
3. Make your changes
4. Open a pull request with a clear description of the source and the changes made

When correcting an older problem, please identify the **year**, **round**, and **problem number** whenever possible.

## 🛠 Intended workflow

The booklet is expected to be maintained primarily with:

- LaTeX
- Git and GitHub
- source checking against original BDOAA papers
- reproducible figures and diagrams where practical

## 📖 Citation

Until a formal edition is released, please cite the repository as:

```bibtex
@misc{bdoaa_problem_booklet,
  author       = {{Bangladesh Olympiad on Astronomy and Astrophysics (BDOAA)}},
  title        = {BDOAA Problem Booklet},
  year         = {2026},
  howpublished = {\url{https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet}},
  note         = {Ongoing compilation of BDOAA Regional and National round problems, 2018--2026},
  urldate      = {2026-10-15}
}
```

## 📜 Copyright and permissions

**Copyright © Bangladesh Olympiad on Astronomy and Astrophysics (BDOAA). All rights reserved.**

BDOAA owns the original Olympiad problems and related official material compiled in this booklet. Publication of this repository and its PDF on GitHub does not grant a Creative Commons licence or general permission to copy, adapt, redistribute, translate, or republish the material. Please seek written permission from BDOAA for uses beyond those allowed by applicable law.

Individual contributors are acknowledged for their editorial and technical work; that acknowledgement does not alter the copyright ownership of BDOAA's original problems. Any externally sourced photographs, figures, or other third-party content remain subject to the respective rights holders' terms.

See [LICENSE.md](LICENSE.md) for the full repository rights notice.

## 🖨️ Compile locally without Git pull conflicts

The booklet uses **\`\\small\` (9 pt)** for its problem text. XeLaTeX build logs confirm that 9 pt is used for both Bengali and English paragraphs.

Do **not** compile into the repository root: the finished \`BDOAA_Booklet.pdf\` is tracked because the README links to it. Instead, generate personal build files in the ignored \`build/\` directory:

\`\`\`bash
mkdir -p build
xelatex -output-directory=build -interaction=nonstopmode -file-line-error BDOAA_Booklet.tex
xelatex -output-directory=build -interaction=nonstopmode -file-line-error BDOAA_Booklet.tex
\`\`\`

Your locally compiled PDF will be \`build/BDOAA_Booklet.pdf\`. All intermediate files in \`build/\` are ignored by Git. GitHub Actions separately compiles and updates the official root-level PDF.

If a previous local compilation modified **tracked** root-level build files, first inspect \`git status\`; if only the PDF and generated files are modified, restore those build outputs before pulling. Do not restore your edited TeX sources.
