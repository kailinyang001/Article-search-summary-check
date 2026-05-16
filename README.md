# Article Search Summary Check

A lightweight research workbench for literature searching, paper summaries, project proposal review, and academic writing checks.

This repository is designed for researchers who do not need to write code. Put files into the folders, then ask Codex to help summarize, classify, check, or improve the materials.

## What This Repository Is For

- Record literature search strategies and search results.
- Summarize articles in a consistent format.
- Classify papers by topic, method, dataset, disease, material, model, or research question.
- Review long project proposals for typos, repeated wording, unclear logic, weak structure, and inconsistent terminology.
- Keep versions of drafts and review notes.

## Folder Guide

```text
papers/
  raw-pdf/              Original PDF files.
  bibliographic-info/   DOI, BibTeX, RIS, EndNote, or citation exports.
  notes/                One summary note per paper.

literature-review/
  search-records/       Search terms, databases, dates, and inclusion criteria.
  topic-groups/         Papers grouped by topic or research direction.
  summary-tables/       Structured summary tables.

project-proposals/
  drafts/               Original project proposal drafts.
  reviewed/             Reviewed versions and suggested revisions.
  check-reports/        Typo, logic, structure, and terminology reports.

templates/
  paper-summary-template.md
  literature-search-record-template.md
  project-proposal-check-template.md
```

## How To Use With Codex

You can ask Codex in plain language, for example:

- "Please summarize all papers in `papers/raw-pdf/` using the paper summary template."
- "Please classify these papers by research topic and make a summary table."
- "Please check the project proposal in `project-proposals/drafts/` for typos, unclear sentences, repeated expressions, and logical problems."
- "Please compare two proposal versions and tell me what changed."

## Suggested Workflow

1. Upload papers, citations, or project drafts into the matching folders.
2. Ask Codex to process them.
3. Save the generated summaries, tables, and review reports back into this repository.
4. Use GitHub history to track different versions over time.
