# Contributing to Awesome Reliable Self-Evolving Agents

Thanks for helping maintain this companion list for **_Diving into Reliable
Self-Evolving Agents: A Survey_**.

## What belongs here

This repository is a living companion to the survey. It includes the works
cited in the manuscript and selected subsequent research. Catalog additions
may precede manuscript revisions.

Prioritize work that directly advances understanding of self-evolution,
reliability, or recursive self-improvement and adds a distinct contribution
to the catalog. Papers, official research reports, and research projects are
eligible when their primary sources and supporting evidence can be checked.
Institutional affiliation or a title mentioning RSI is not sufficient.

Assess evidence in relation to the contribution: methods need appropriate
comparisons; diagnostic studies need clearly bounded observations; theory
and evaluation protocols need explicit assumptions and scope. Keep claims
within those limits. Place each work once in its primary L0–L4 section or
the relevant positioning, cross-level reliability, or outlook section.

## Entry format

Match the surrounding entries:

```markdown
- **`Venue Year`** Title. [[paper](URL)] [[code](URL)]
```

- Use the canonical paper page, preferring arXiv `abs/`, DOI, OpenReview, or
  official proceedings pages.
- Label preprints as `arXiv Year` unless a venue is verified. For official
  research reports, use `Organization Year` and a `report` link to the source.
- Include only official artifact links. Use `code` for implementations,
  `framework` for partial reusable infrastructure, `weights` for released
  models, `project` for project pages, and `companion` for literature lists.
  A project page or framework does not imply a complete experimental release.
- Preserve the existing section structure and chronological ordering.

## How to contribute

1. Fork the repository and create a branch.
2. Edit `README.md` directly and update affected totals and subsection counts
   in both `README.md` and `index.html`.
3. Open a pull request explaining the work's contribution, evidence, primary
   sources, and section placement.

For taxonomy changes or major restructuring, open an issue first.

## Pull request checklist

- [ ] The work is directly relevant and adds a distinct contribution.
- [ ] Its sources, publication status, and available artifacts are accurately labeled.
- [ ] The entry is in the correct section and follows the required format.
- [ ] The work is not already listed, and affected catalog counts are synchronized.
- [ ] All paper, code, project, image, and anchor links work.

## License

By contributing, you agree that your contribution is licensed under the
repository's [MIT License](LICENSE).
