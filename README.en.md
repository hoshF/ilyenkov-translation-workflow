# ilyenkov-translation-workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](README.md) | English

An agent-assisted workflow for translating and typesetting philosophical works—taking foreign-language source texts through digitization, translation, independent review, consolidation, and camera-ready PDF production. Developed by the Chinese Ilyenkov Group from Russian-to-Chinese philosophical translation practice.

This repository provides specifications, role boundaries, and helper scripts. **It does not bundle translation models or an automated orchestrator.** You run tasks step by step with a local agent (such as Claude Code or Codex), keeping source texts, translations, glossaries, and review records in your own separate project directory.

> [!NOTE]
> The detailed workflow specifications and example texts in this repository are currently written in Chinese. Local agents can read them directly and collaborate with you in English.

## Workflow & Roles

| Stage | What happens | Output |
| --- | --- | --- |
| 1. Digitization | Convert digital text, native PDF, scanned PDF, or DJVU into verified Markdown | Verified source text |
| 2. Preprocessing | Split books into units, assign `block-id`s, and organize translation groups/batches | Unit files, batch plan |
| 3. Translation & Review | Operator translates & hands off → Reviewer blind-reviews & targeted-reviews → Owner adjudicates → Finalization | Finalized translation, handoff & adjudication records |
| 4. Consolidation | After all book batches finish, check terminology and style consistency across the whole book | Consolidation record |
| 5. Typesetting | Convert finalized Markdown to LaTeX, compile, and inspect proofs | Typeset PDF |

Single articles skip stages 2 and 4, using a single `handoff.md` without branches or batches. Books are translated and reviewed batch by batch on Git branches.

The workflow follows three core principles—**one step at a time, independent review, and human decisions**:

- **Operator (Agent)**: Prepares sources, translates, self-checks, and logs open questions and provisional terms in the handoff.
- **Reviewer (Separate Agent Session)**: Runs in a fresh session that did not participate in translation; completes a blind review before reading the handoff, then runs a targeted review and finalizes after adjudication.
- **Owner (Human)**: Assigns and authorizes each step, adjudicates difficult renderings, source issues, and authoritative (`approved`) terminology, and approves final text.

## Quick Start

Requires a local agent (such as Claude Code or Codex), Git, and Python 3. Version details and optional external dependencies (XeLaTeX, Poppler, DjVuLibre, uv, etc.) are listed in [scripts/README.md](scripts/README.md).

1. **Clone the workflow and start your agent**

```bash
git clone https://github.com/hoshF/ilyenkov-translation-workflow.git
cd ilyenkov-translation-workflow
claude    # or codex
```

2. **Ask the agent to explain the workflow and plan your steps**

```text
Read AGENTS.md and explain this workflow in English, then suggest the steps from digitization to typesetting for <my source: file or format>. Do not create any files yet.
```

3. **Create a standalone translation project and assign one step at a time**

Initialize a project outside this repository (the setup script copies a fixed snapshot of the workflow into `workflow/` so later updates do not affect in-progress projects), then work inside the new project using [AGENT_TASKS.md](AGENT_TASKS.md) one step per turn. Open a separate session for review.

To try the workflow on sample materials first, see the [article example](examples/article/README.md) and the [minimal book example](examples/minimal/README.md).

## Documentation

All linked specification files below are in Chinese.

| Area | Documents |
| --- | --- |
| Entry & Examples | [Task Prompts](AGENT_TASKS.md) · [Article Example](examples/article/README.md) · [Book Example](examples/minimal/README.md) |
| Digitization | [Digital Text](digitization/EXISTING_DIGITAL_TEXT_WORKFLOW.md) · [Native PDF](digitization/DIGITAL_PDF_RECONSTRUCTION_WORKFLOW.md) · [Scanned PDF](digitization/SCAN_DIGITIZATION_WORKFLOW.md) · [DJVU](digitization/DJVU_TEXT_LAYER_WORKFLOW.md) |
| Preprocessing | [Book Preprocessing](digitization/BOOK_PREPROCESSING.md) · [Translation Preprocessing](digitization/TRANSLATION_PREPROCESSING.md) |
| Translation & Review | [Article Workflow](translation/ARTICLE_TRANSLATION_WORKFLOW.md) · [Book Workflow](translation/TRANSLATION_WORKFLOW.md) · [Operator Guide](translation/TRANSLATION_STYLE.md) · [Reviewer Guide](translation/REVIEW_STYLE.md) · [Punctuation](translation/PUNCTUATION.md) · [Glossary Rules](glossary/GLOSSARY_RULES.md) · [EN→ZH Patch](translation/EN_ZH_PATCH.md) |
| Consolidation & Typesetting | [Consolidation](translation/CONSOLIDATION.md) · [Review Notes](translation/REVIEW_NOTES.md) · [Typesetting Guide](book/TYPESETTING.md) |
| Core Rules & Tools | [AGENTS.md](AGENTS.md) (permissions & Git) · [STRUCTURE.md](STRUCTURE.md) (project layout) · [scripts/README.md](scripts/README.md) (scripts & glossary import/export) |

## License & Maintenance

This repository is a curated, standalone public release maintained by the Chinese Ilyenkov Group based on ongoing translation projects. See [SOURCE_MAP.md](SOURCE_MAP.md) for provenance and sync rules, and [CHANGELOG.md](CHANGELOG.md) for release history. Issues and suggestions are welcome.

Released under the [MIT License](LICENSE). The license does not cover users' source texts, translations, third-party dependencies, or fonts.
