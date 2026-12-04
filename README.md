# nsram.github.io

This repository is the root GitHub Pages site at [https://nsram.github.io/](https://nsram.github.io/). It is a short directory of public tools, learning pages, and research repositories.

The page is static: `index.html`, `style.css`, and `favicon.svg`. There is no JavaScript and no tracking. Light and dark colors follow the system `prefers-color-scheme` setting, in a style close to [Grade Curve](https://nsram.github.io/grade-curve/).

## What is listed

- **Tools:** [Grade Curve](/grade-curve/), [Constrained Sorting](/constrained-sorting/), [Prime Factor 64](/prime-factor-64/)
- **Learning:** [NPTEL Learning](/nptel-learning/), [Podcast courses](/podcast-courses/), [A New Foundation for the University](/university-after-ai/)
- **Other:** [India-origin faiths in the US](/india-faiths-us/), [Sleep Nidra](/sleep-nidra/)
- **Code and papers** (GitHub repos, not Pages sites): [lex1dx](https://github.com/nsram/lex1dx), [lex1dx-paper](https://github.com/nsram/lex1dx-paper), [lex1dx-parallel-paper](https://github.com/nsram/lex1dx-parallel-paper), [lex1d](https://github.com/nsram/lex1d), [lex1d-paper](https://github.com/nsram/lex1d-paper), [CLOPT](https://github.com/nsram/CLOPT)

lex1dx and lex1dx-paper link to the LEX paper DOI, [10.5281/zenodo.24543220](https://doi.org/10.5281/zenodo.24543220). lex1dx-parallel-paper links to its Zenodo concept DOI, [10.5281/zenodo.24667213](https://doi.org/10.5281/zenodo.24667213).

## What is left out

These public repositories are not on the page, because they are smaller utilities or personal practice notes rather than a tool, learning page, or research artifact:

- [df-diff](https://github.com/nsram/df-diff) — compare two dataframes
- [neetcode-submissions](https://github.com/nsram/neetcode-submissions) — NeetCode.io problem submissions
- [scala-fp-foundations](https://github.com/nsram/scala-fp-foundations) — notes from the FP Tower Foundations course

They remain available on [github.com/nsram](https://github.com/nsram).

## Local preview

From this directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Publish

Create an empty GitHub repository named exactly `nsram.github.io`, push `main`, and set GitHub Pages to deploy from `main` at the repository root. The site will appear at `https://nsram.github.io/`. Existing project sites such as `/grade-curve/` keep their own repositories and URLs.
