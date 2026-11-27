# ilyenkov-translation-workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

中文 | [English](README.en.md)

面向哲学文献的 Agent 辅助翻译与成书工作流，将外文底本逐步处理为中文定稿与成书 PDF。本工作流由中文伊里因科夫小组在俄译中实践中整理而成。

仓库提供文本规范、角色分工与辅助脚本，**不内置翻译模型或自动调度器**。使用者在本地通过 Claude Code、Codex 等 Agent 逐步执行任务；底本、译文、术语表与审校记录保存在各自独立的翻译项目中，不存放在本仓库内。

## 处理流程与角色

| 阶段 | 做什么 | 主要产出 |
| --- | --- | --- |
| 1. 数字化 | 将电子文本、数字 PDF、扫描 PDF 或 DJVU 整理为 Markdown 并核验 | 核验过的原文 |
| 2. 预处理 | 书籍拆分单元、编排 `block-id`，划分翻译分组与批次 | 单元文件、批次表 |
| 3. 翻译与审校 | Operator 翻译并交接 → Reviewer 独立盲审与明审 → Owner 裁决 → 定稿 | 定稿译文、交接与裁决记录 |
| 4. 统稿 | 书籍各批次完成后，核对全书术语与体例一致性 | 统稿记录 |
| 5. 成书排版 | 定稿译文转为 LaTeX，编译并检查校样 | 成书 PDF |

单篇文章跳过第 2、4 步，不建批次和分支，全流程记录在一份 `handoff.md` 中；书籍按批次在 Git 分支上协作。

全流程遵循**一次一步、审校独立、人做决定**的原则：

- **Operator（Agent）**：整理底本、翻译、自查，把疑难与候选术语写入交接。
- **Reviewer（独立 Agent 会话）**：由未参与本次翻译的新会话担任，先不看交接独立盲审，再读交接定向明审；落实裁决后定稿。
- **Owner（人）**：交办与授权，裁决疑难译法、原文问题与权威术语（`approved`），决定最终文本。

## 快速开始

需要本地 Agent（如 Claude Code 或 Codex）、Git 和 Python 3。各脚本的版本与可选外部依赖（XeLaTeX、Poppler、DjVuLibre、uv 等）见[工具说明](scripts/README.md)。

1. **下载工作流并启动 Agent**

```bash
git clone https://github.com/hoshF/ilyenkov-translation-workflow.git
cd ilyenkov-translation-workflow
claude    # 或 codex
```

2. **让 Agent 介绍流程并规划步骤**

```text
按 AGENTS.md 介绍这套工作流，并为我要处理的〈底本：文件或格式〉建议从数字化到成书的步骤。先不建立文件。
```

3. **建立独立翻译项目并逐步交办**

在工作流仓库外初始化项目（建项工具会将当前规范副本固化到新项目的 `workflow/`，不受后续更新影响），再进入新项目按 [AGENT_TASKS.md](AGENT_TASKS.md) 一次交办一步；审校时另开新会话。

如需先用教学材料走一遍流程，见[文章教学示例](examples/article/README.md)与[书籍教学示例](examples/minimal/README.md)。

## 文档

| 类别 | 文档 |
| --- | --- |
| 入口与示例 | [任务指令](AGENT_TASKS.md) · [文章示例](examples/article/README.md) · [书籍示例](examples/minimal/README.md) |
| 数字化 | [电子文本](digitization/EXISTING_DIGITAL_TEXT_WORKFLOW.md) · [数字 PDF](digitization/DIGITAL_PDF_RECONSTRUCTION_WORKFLOW.md) · [扫描 PDF](digitization/SCAN_DIGITIZATION_WORKFLOW.md) · [DJVU](digitization/DJVU_TEXT_LAYER_WORKFLOW.md) |
| 预处理 | [成书预处理](digitization/BOOK_PREPROCESSING.md) · [翻译预处理](digitization/TRANSLATION_PREPROCESSING.md) |
| 翻译与审校 | [文章流程](translation/ARTICLE_TRANSLATION_WORKFLOW.md) · [书籍流程](translation/TRANSLATION_WORKFLOW.md) · [Operator](translation/TRANSLATION_STYLE.md) · [Reviewer](translation/REVIEW_STYLE.md) · [标点](translation/PUNCTUATION.md) · [术语规则](glossary/GLOSSARY_RULES.md) · [英译中](translation/EN_ZH_PATCH.md) |
| 统稿与成书 | [统稿](translation/CONSOLIDATION.md) · [审阅记录](translation/REVIEW_NOTES.md) · [成书规范](book/TYPESETTING.md) |
| 规则与工具 | [AGENTS.md](AGENTS.md)（权限与 Git） · [STRUCTURE.md](STRUCTURE.md)（项目文件） · [scripts/README.md](scripts/README.md)（脚本与术语导入导出） |

## 许可与维护

本仓库是经过审核、可独立使用的公开工作流版本，由中文伊里因科夫小组根据实际项目经验持续维护。规范的来源、更新与同步机制见 [SOURCE_MAP.md](SOURCE_MAP.md)，版本变化见 [CHANGELOG.md](CHANGELOG.md)。欢迎通过 Issue 提出问题和改进建议。

以 [MIT License](LICENSE) 发布。许可不涵盖使用者的底本、译文、第三方依赖和字体。
