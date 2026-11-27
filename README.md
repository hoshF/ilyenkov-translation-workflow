# ilyenkov-translation-workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

中文 | [English](README.en.md)

一套面向严肃哲学与人文社科文献的 Agent 辅助翻译与成书工作流，源自中文伊里因科夫小组的俄译中实践。用纯文本规范、独立会话与小型命令行工具，将外文底本（网页、电子书、数字 PDF、扫描 PDF、DJVU）逐步处理为可追溯、可出版的中文定稿与 PDF。

直接把长篇文献交给 AI 翻译，往往会在数千字后出现术语漂移、底本错漏混入译文、长文漏段，以及“自审盲区”。本工作流按 **单一职责、纯文本接口、可组合** 的原则拆分全流程：

- **适合谁**：追求出版级或研究级精度、要求原文/译文/术语/修改依据全程留痕的译者、研究者与文献整理小组（原生面向俄译中，内置英译中补充规则，核心框架适用于其他外译中语种）。
- **不适合谁**：只需要几分钟粗读大意时，直接对话翻译即可，不必使用本工作流。
- **边界**：只提供规范文档与独立辅助脚本，不内置模型、不绑定特定 Agent 工具、不提供自动调度器。规范供本地 Agent 按需读取，人只负责交办与裁决。

## 设计与运作方式

### 1. 仓库与项目分离

本仓库是只读的**规范与工具母版**。每部待处理作品都在仓库之外建立独立项目目录，保存自己的底本、原文、译文、术语表与 Git 历史。初始化时会把当前规范快照复制到新项目中，本仓库后续更新不影响进行中的工作。

### 2. 纯文本协作：独立盲审与人工裁决

每个步骤只做一件事，完成后停止，交由下一步接力：

1. **翻译（Operator）**：Agent 按规范翻译、自查，将疑难译法、底本问题与候选术语写入纯文本交接单后停止。
2. **审校（独立 Reviewer 会话）**：另开一个未参与翻译的新会话。先在不读取交接单的情况下独立盲审原文与译文，再读交接单逐项复核，避免 AI 顺着译者思路自圆其说。
3. **裁决与定稿（Owner）**：人类 Owner 裁决疑难译法、底本疑点与权威术语，再交由 Reviewer 落实定稿。

原文、译文、交接单、审校记录与术语表全部是 Markdown / JSON 纯文本，由 Git 追踪变更，任何决定均可回溯。

### 3. 两种路径

| 维度 | 单篇文章（轻流程，推荐由此开始） | 整本书籍（完整五阶段） |
| --- | --- | --- |
| 适用对象 | 论文、短文、单篇文献 | 专著、文集、多章节长书 |
| 流程 | 数字化（如需）→ 翻译 → 独立审校 → 裁决定稿 | 1. 数字化核验 → 2. 拆单元分批 → 3. 分批翻译与审校 → 4. 全书统稿 → 5. LaTeX 成书 |
| 协作形态 | 不拆单元、不建分支，全流程记录在一份交接单中 | 按批次在独立 Git 分支上翻译与审校，跨章保持段落对应与全书术语一致 |

## 仓库组成

- **规范文档**：覆盖数字化、预处理、翻译与审校、标点、术语、统稿与排版。由 [AGENTS.md](AGENTS.md) 统一索引，Agent 按当前步骤读取。
- **独立 Python 工具**（单一职责、可单独调用，详见 [scripts/README.md](scripts/README.md)）：
  - `new_project.py`：在仓库外初始化文章或书籍项目；
  - `glossary_io.py`：术语表与标准交换格式互转（支持导入公开术语）；
  - `pdf_object_audit.py` / `djvu_text_layer.py`：数字原生 PDF 对象级审计、DJVU 文本层提取与重建；
  - `md_to_latex.py` / `build_book.py`：约定 Markdown 子集转 LaTeX 与 XeLaTeX 编译校样检查。

## 快速开始

最低依赖：**任意支持读写本地文件与命令行的本地 Agent + Git + Python 3**。其余工具（XeLaTeX、Poppler、DjVuLibre、uv）仅在处理 DJVU、数字 PDF 审计或排版成书时按需安装。

1. **获取仓库并启动本地 Agent**

```bash
git clone https://github.com/hoshF/ilyenkov-translation-workflow.git
cd ilyenkov-translation-workflow
```

在仓库根目录启动你的本地 Agent。

2. **了解流程并规划步骤**

向 Agent 发送以下指令（替换尖括号内容）：

```text
按 AGENTS.md 介绍这套工作流，并为我要处理的〈底本：文件或格式〉建议从数字化到成书的步骤。先不建立文件。
```

3. **建立独立项目，一次交办一步**

按 [AGENT_TASKS.md](AGENT_TASKS.md) 在本仓库外初始化项目，进入新项目目录后每次只交办一个步骤；审校时另开新会话。

如需直接用示例材料走一遍流程，见[文章教学示例](examples/article/README.md)或[书籍教学示例](examples/minimal/README.md)。

## 延伸阅读

**推荐查阅：**

- [AGENT_TASKS.md](AGENT_TASKS.md) — 从建项到成书，各步骤直接发给 Agent 的一句话指令
- [examples/article/README.md](examples/article/README.md) · [examples/minimal/README.md](examples/minimal/README.md) — 单篇文章与双批次书籍教学示例
- [STRUCTURE.md](STRUCTURE.md) — 项目目录布局、文件职责与原译对应规则
- [scripts/README.md](scripts/README.md) — 工具用法、术语导入导出与外部依赖
- [AGENTS.md](AGENTS.md) — Agent 边界、规范入口与 Git 规则

<details>
<summary>按阶段查看全量规范（主要由 Agent 按需读取）</summary>

| 阶段 | 规范文件 |
| --- | --- |
| 数字化 | [电子文本](digitization/EXISTING_DIGITAL_TEXT_WORKFLOW.md) · [数字 PDF](digitization/DIGITAL_PDF_RECONSTRUCTION_WORKFLOW.md) · [扫描 PDF](digitization/SCAN_DIGITIZATION_WORKFLOW.md) · [DJVU](digitization/DJVU_TEXT_LAYER_WORKFLOW.md) |
| 预处理 | [成书预处理](digitization/BOOK_PREPROCESSING.md) · [翻译预处理](digitization/TRANSLATION_PREPROCESSING.md) |
| 翻译与审校 | [文章流程](translation/ARTICLE_TRANSLATION_WORKFLOW.md) · [书籍流程](translation/TRANSLATION_WORKFLOW.md) · [Operator 规范](translation/TRANSLATION_STYLE.md) · [Reviewer 规范](translation/REVIEW_STYLE.md) · [标点规范](translation/PUNCTUATION.md) · [术语规则](glossary/GLOSSARY_RULES.md) · [英译中补充](translation/EN_ZH_PATCH.md) |
| 统稿与成书 | [全书统稿](translation/CONSOLIDATION.md) · [审阅记录](translation/REVIEW_NOTES.md) · [成书排版规范](book/TYPESETTING.md) |

</details>

## 许可与维护

由中文伊里因科夫小组维护；规范来源与同步机制见 [SOURCE_MAP.md](SOURCE_MAP.md)，变更记录见 [CHANGELOG.md](CHANGELOG.md)。

以 [MIT License](LICENSE) 发布。许可不涵盖使用者的底本、译文、第三方依赖与字体。
