# ilyenkov-translation-workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](README.md) | English

An agent-assisted workflow for publication- and research-grade translation and typesetting of philosophical and humanities texts, distilled from the Chinese Ilyenkov Group's Russian-to-Chinese practice. Using plain-text specifications, isolated agent sessions, and small single-purpose CLI tools, it takes foreign-language sources (web pages, e-books, native PDFs, scanned PDFs, DJVU) to traceable, camera-ready Chinese translations and PDFs.

Passing a long philosophical work straight to an LLM breaks down quickly: terminology drifts, OCR or layout errors leak into the translation, passages get skipped, and an AI reviewing its own draft misses its own blind spots. This workflow splits the pipeline along Unix lines—**one job per step, plain-text interfaces, composable tools**:

- **Who it is for**: Translators, researchers, and reading groups who need reproducible, auditable, publication-grade output (built for Russian-to-Chinese, with an English-to-Chinese patch included, and a core workflow adaptable to other language pairs).
- **Who it is not for**: If you only want a five-minute gist of an article, a direct chat prompt is faster.
- **Boundaries**: Specifications and standalone scripts only—no bundled model, no vendor lock-in, and no automated orchestrator. The detailed specs are meant for your local agent to read on demand; humans assign steps and make decisions.

> [!NOTE]
> The detailed specification files and examples in this repository are currently written in Chinese. Local agents can read them directly and collaborate with you in English.

## Design & How It Works

### 1. Template Repo vs. Standalone Project

This repository is a read-only **specification and tool template**. Each translation lives in its own directory outside this repo, holding its own sources, translations, glossaries, and Git history. Project initialization copies a fixed snapshot of the workflow into the project, so later updates here never break work in progress.

### 2. Plain-Text Pipeline: Blind Review & Human Adjudication

Each step does one thing and stops:

1. **Translate (Operator)**: The agent translates, self-checks, logs open questions, source anomalies, and candidate terms in a plain-text handoff file, and stops.
2. **Review (separate Reviewer session)**: Open a fresh session that never participated in translation. It blind-reviews the source and translation before reading the handoff, then does a targeted pass—eliminating self-confirmation bias.
3. **Adjudicate & finalize (Owner)**: Only the human Owner decides contested renderings, source issues, and authoritative terminology; the reviewer then applies those decisions and finalizes.

Sources, translations, handoffs, review notes, and glossaries are all plain Markdown or JSON tracked in Git.

### 3. Two Tracks

| Aspect | Single Article (Light track — start here) | Full Book (Five-stage track) |
| --- | --- | --- |
| Scope | Papers, essays, standalone articles | Monographs, collections, multi-chapter books |
| Pipeline | Digitization (if needed) → Translation → Independent Review → Finalization | 1. Digitization → 2. Unit splitting & batching → 3. Batch translation & review → 4. Consolidation → 5. LaTeX typesetting |
| Workflow | No unit splitting or branches; one handoff file covers the whole run | Batch-by-batch Git branches with stable paragraph IDs and book-wide terminology consistency |

## What's Included

- **Specifications**: Rules for digitization, preprocessing, translation, review, punctuation, terminology, consolidation, and typesetting—indexed by [AGENTS.md](AGENTS.md) for agents to load per step.
- **Small Python tools** (single-purpose and independently runnable; see [scripts/README.md](scripts/README.md)):
  - `new_project.py`: Scaffolds a standalone article or book project outside this repository;
  - `glossary_io.py`: Converts glossaries to and from a standard exchange format;
  - `pdf_object_audit.py` / `djvu_text_layer.py`: Object-level native PDF auditing and DJVU text-layer extraction/reconstruction;
  - `md_to_latex.py` / `build_book.py`: Converts a defined Markdown subset to LaTeX and checks XeLaTeX proofs.

## Quick Start

Minimum requirements: **any local agent with file and shell access, Git, and Python 3**. Optional tools (XeLaTeX, Poppler, DjVuLibre, uv) are only needed when handling DJVU files, auditing native PDFs, or typesetting books.

1. **Clone the repository and start your local agent**

```bash
git clone https://github.com/hoshF/ilyenkov-translation-workflow.git
cd ilyenkov-translation-workflow
```

Launch your local agent in the repository root.

2. **Inspect the workflow and plan your steps**

Send this prompt (replacing the placeholder):

```text
Read AGENTS.md and explain this workflow in English, then suggest the steps from digitization to typesetting for <my source: file or format>. Do not create any files yet.
```

3. **Create a standalone project and run one step at a time**

Initialize your project outside this repository using [AGENT_TASKS.md](AGENT_TASKS.md), then work inside the new project one prompt per step (opening a fresh session for review).

To test the workflow without bringing your own source, try the [article example](examples/article/README.md) or the [minimal book example](examples/minimal/README.md).

## Further Reading

**Start here** (linked documents are in Chinese):

- [AGENT_TASKS.md](AGENT_TASKS.md) — One-line prompts for each stage
- [examples/article/README.md](examples/article/README.md) · [examples/minimal/README.md](examples/minimal/README.md) — Single-article and two-batch book walkthroughs
- [STRUCTURE.md](STRUCTURE.md) — Project layout, file roles, and source-to-translation mapping
- [scripts/README.md](scripts/README.md) — CLI tools, glossary import/export, and external dependencies
- [AGENTS.md](AGENTS.md) — Agent boundaries, spec index, and Git rules

<details>
<summary>Full stage-by-stage specifications (loaded by agents on demand)</summary>

| Stage | Specifications |
| --- | --- |
| Digitization | [Digital Text](digitization/EXISTING_DIGITAL_TEXT_WORKFLOW.md) · [Native PDF](digitization/DIGITAL_PDF_RECONSTRUCTION_WORKFLOW.md) · [Scanned PDF](digitization/SCAN_DIGITIZATION_WORKFLOW.md) · [DJVU](digitization/DJVU_TEXT_LAYER_WORKFLOW.md) |
| Preprocessing | [Book Preprocessing](digitization/BOOK_PREPROCESSING.md) · [Translation Preprocessing](digitization/TRANSLATION_PREPROCESSING.md) |
| Translation & Review | [Article Workflow](translation/ARTICLE_TRANSLATION_WORKFLOW.md) · [Book Workflow](translation/TRANSLATION_WORKFLOW.md) · [Operator Guide](translation/TRANSLATION_STYLE.md) · [Reviewer Guide](translation/REVIEW_STYLE.md) · [Punctuation](translation/PUNCTUATION.md) · [Glossary Rules](glossary/GLOSSARY_RULES.md) · [EN→ZH Patch](translation/EN_ZH_PATCH.md) |
| Consolidation & Typesetting | [Consolidation](translation/CONSOLIDATION.md) · [Review Notes](translation/REVIEW_NOTES.md) · [Typesetting Guide](book/TYPESETTING.md) |

</details>

## License & Maintenance

Maintained by the Chinese Ilyenkov Group. See [SOURCE_MAP.md](SOURCE_MAP.md) for provenance and sync rules, and [CHANGELOG.md](CHANGELOG.md) for release history.

Released under the [MIT License](LICENSE). The license does not cover users' source texts, translations, third-party dependencies, or fonts.
