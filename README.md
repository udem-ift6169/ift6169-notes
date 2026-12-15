# IFT 6169: Theoretical principles for deep learning, public notes

Lecture notes for **IFT 6169 (formerly IFT 6085)**, a graduate class at Université de Montréal and Mila taught by [Ioannis Mitliagkas](https://mitliagkas.github.io/).

The class page, syllabus and compiled PDFs are on the website:

- Winter 2027: https://mitliagkas.github.io/ift6169-2027/
- Winter 2023 (last edition of the original class): https://mitliagkas.github.io/ift6169-2023/

This repository holds the **LaTeX sources of the notes that are published**. Work in progress, code and evaluations live in a private repository.

## Layout

| Folder | What it is | Status |
|---|---|---|
| `archive-2023/` | Scribed notes from the 2018-2021 editions, as published in 2023 | Frozen. Typo fixes only; never rename files. |
| `2027/` | Notes for the Winter 2027 edition, one folder per session | Receives lectures once they are ready to publish |

Each edition keeps its own folder. New material never overwrites an earlier edition.

## Building

Each lecture folder builds on its own. See [`archive-2023/README-2023.md`](archive-2023/README-2023.md) for the 2023 notes and [`2027/README.md`](2027/README.md) for the new ones. CI builds every `2027/*/` folder containing a `main.tex` on each push and attaches the PDFs to the run.

## Getting notes onto the website

The website is a separate repository, [`mitliagkas/mitliagkas.github.io`](https://github.com/mitliagkas/mitliagkas.github.io), and its edition folders are frozen once published. PDFs go there by pull request, never by direct push, so each publication is reviewed.

## Contributing

Corrections are welcome as pull requests, one lecture per PR where possible. Open the PR against **this** repository, not the 2021 upstream this repository was forked from. If you scribed or corrected a lecture, add your name to its scribe list under the right year.

## Acknowledgements

Thanks to [Jose Gallego-Posada](https://gallego-posada.github.io/), former TA of the class, who first assembled the existing notes (originally [IFT6085---H2021---Scribed-notes](https://github.com/gallego-posada/IFT6085---H2021---Scribed-notes)). The 2018-2021 notes were written by students who scribed the lectures; each file credits its scribes.
