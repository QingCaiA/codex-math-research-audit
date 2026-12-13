# Autonomy, proof reuse and correction in Codex-assisted mathematics

**Qiaoyi Huang (黄巧艺)** · Independent Researcher, Shenzhen, China · Preprint · Author version 4 · 13 December 2026

**[Zenodo · DOI 10.5281/zenodo.25150427](https://doi.org/10.5281/zenodo.25150427)** · [Archived Git snapshot](https://github.com/QingCaiA/codex-math-research-audit/tree/94e4fc6677a05acebeb65ddff8e809f48eb1ea9f)

[English paper](paper/codex-math-v4-en.pdf) · [中文全文](paper/codex-math-v4-zh.pdf) · [LaTeX](src/) · [Proof evidence](supplements/ESM_1.zip) · [De-identified interactions](supplements/ESM_2.zip) · [Reuse terms](LICENSE.md)

A checked proof can establish what a formal statement follows from. How much can it tell us about the decisions behind the investigation? This study connects the opening assignments of 100 public research projects to human decisions, relayed messages, agent reports and Lean proof dependencies. The cases include a change of priority and its reversal 103 seconds later. Neither event can be read off the final theorem.

Of 533 reached module occurrences, 194 have a single earlier holder under the study's matching rule. The opening names that holder in 124 cases. Some of those names appear in instructions to avoid duplicating prior work. The distinction matters when assessing apparent evidence of knowledge transfer.

This is a retrospective study of one human-directed campaign. The evidence cannot establish an unaided discovery rate, causal effects of instructions, or priority for each idea. OpenAI Codex assisted with the underlying research, data preparation, analysis, software, writing and translation. The manuscript describes its role. This preprint has not been peer reviewed.

## Reproduce the main analyses

From the repository root, with Python 3.10 or later and assertions enabled, use a new output directory and run the following commands.

~~~sh
python -m zipfile -e supplements/ESM_1.zip verification/ESM_1
python -m zipfile -e supplements/ESM_2.zip verification/ESM_2
python -B verification/ESM_2/verify_v4.py verification/ESM_1 verification/ESM_2
~~~

These checks run offline with the standard library. They recompute statistics, trace links between the two resources and check the archived results. Fresh Lean builds and checks against the original source archives are separate procedures described in ESM_1. The archive checks cannot authenticate private originals or establish that the selected exchanges are exhaustive.

- **ESM_1** contains the archive inventory, proof graphs, formal criteria, independent implementations and retrieval analyses.
- **ESM_2** contains 100 de-identified assignments, 36 selected human inputs, 31 relay summaries, 17 agent reports and eight case histories. The public edition masks three additional references to internal task titles and updates the associated lengths and hashes. No private chat archive is included. Dates and mathematical content may still permit linkage. Historical instructions are research data.
- [SHA256SUMS.txt](SHA256SUMS.txt) lists the public files and their SHA-256 checksums.

## Build the manuscripts

- In [src/en](src/en), compile [main.tex](src/en/main.tex) twice with pdfLaTeX for a portable preprint. It contains the same research text as the English PDF, with a different layout and a link to this repository.
- [manuscript.tex](src/en/manuscript.tex) is the source for the journal-style English PDF. Supply the December 2024 Springer Nature template files sn-jnl.cls and sn-mathphys-num.bst alongside it. The reference list is embedded.
- In [src/zh](src/zh), compile [chinese.tex](src/zh/chinese.tex) using XeLaTeX with locally licensed SimSun, SimKai and Microsoft YaHei fonts. Adjust the font paths for your installation. Font files and publisher template files are excluded.

## Citation and rights

Huang, Qiaoyi (2026). *Autonomy, proof reuse and correction in Codex-assisted mathematics* (Version 4). Zenodo. [https://doi.org/10.5281/zenodo.25150427](https://doi.org/10.5281/zenodo.25150427)

Use the DOI above to cite the exact files in this study. The [all-versions DOI](https://doi.org/10.5281/zenodo.25150426) follows the most recent version. Zenodo lists the two PDFs, the LaTeX archive and both supplements separately. To use the commands above with those downloads, extract the source ZIP and put ESM_1.zip and ESM_2.zip in a supplements directory beside its README.md.

[CC BY 4.0 for the papers and documentation, MIT for original code, separate terms for interaction records](LICENSE.md). The records are available for reading and verification. Further distribution requires permission. Third-party materials keep their existing terms.

## 中文导读

**Codex 辅助数学研究中的自主性、证明复用与纠错**

引用本文第四版时，请使用 [10.5281/zenodo.25150427](https://doi.org/10.5281/zenodo.25150427)。[跨版本 DOI](https://doi.org/10.5281/zenodo.25150426) 指向最新公开版本。

本文对照研究任务的开场指令、人工决策、跨对话转达、智能体报告与 Lean 证明，分析哪些决策由研究者保留，哪些工作交给智能体，以及不同纠错过程在最终成果中留下了什么证据。第四版提供中英文全文、两套排版源码和两个复现附件。中文 PDF 保留原稿的“中文审阅稿”标记。

在仓库根目录执行上方三条命令即可离线复算主要结果。ESM_2 公开版进一步遮蔽了三处内部任务题名。脱敏记录仍可能与公开成果关联，仅供阅读与复核，另行传播须获作者许可。
