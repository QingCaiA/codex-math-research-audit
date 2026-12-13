# Autonomy, proof reuse and correction in Codex-assisted mathematics

**QingCaiA** · Preprint · Author version 5 (Attribution-calibrated) · 13 December 2026

**[Zenodo · Version 5 DOI 10.5281/zenodo.25152807](https://doi.org/10.5281/zenodo.25152807)** · **[All-versions DOI 10.5281/zenodo.25150426](https://doi.org/10.5281/zenodo.25150426)** · **[ESM_2 Restricted Dataset DOI 10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686)** · [Zenodo v5 Git snapshot (`d61034d`)](https://github.com/QingCaiA/codex-math-research-audit/tree/d61034d5858a454b23b0856fc72dc182daab8611) · [Archived v4 DOI](https://doi.org/10.5281/zenodo.25150427)

[English paper (v5)](paper/codex-math-v5-en.pdf) · [中文全文 (v5)](paper/codex-math-v5-zh.pdf) · [LaTeX](src/) · [Proof evidence](supplements/ESM_1.zip) · [De-identified interactions](supplements/ESM_2.zip) · [Reuse terms](LICENSE.md)

A checked proof can establish what a formal statement follows from. How much can it tell us about the decisions behind the investigation? This study connects the opening assignments of 100 public research projects to human decisions, relayed messages, agent reports and Lean proof dependencies. The cases include a change of priority and its reversal 103 seconds later. Neither event can be read off the final theorem.

Of 533 reached module occurrences, 194 have a single earlier holder under the study's matching rule. The opening names that holder in 124 cases. Some of those names appear in instructions to avoid duplicating prior work. The distinction matters when assessing apparent evidence of knowledge transfer.

This is a retrospective study of one human-initiated, Codex-executed campaign. The evidence cannot establish an unaided discovery rate, causal effects of instructions, or priority for each idea. This preprint has not been peer reviewed.

## Scope and Human–AI Division of Labor

- **QingCaiA (Human Initiator — Governance, Quality Control & Dissemination):** Initiated the open-ended search for unresolved questions and this audit study; mandated formal verification and prior-art checks (adopting and curating technical and topic-selection specifications proposed by Codex, including Lean 4 + Mathlib with no `sorry`, five-year problem-age/generality preferences, and a five-item integration checklist); governed concurrency and overruled an initial split to concentrate all four streams on the rainbow-graph series; requested thematic archiving and paused routine launches; introduced an external critique from an independent model (Gemini) on Version 1; prompted iterative self-audits (Versions 2–4) and integration of `ESM_2`; and made final release and licensing decisions. **The human initiator (QingCaiA) did not write the Lean or Python code, derive the formal proofs, or independently verify the underlying mathematical theorems.**
- **OpenAI Codex (GPT-6.3 Astra — Full Technical Execution & Drafting):** Autonomously executed the underlying mathematical investigations, Lean 4 formalizations, axiom audits, kernel replays, and R2–R111 scheduling prompts; and under the author's high-level directives, external-review input, and revision prompts, **designed, implemented, and drafted** the retrospective audit metrics, Propositions 1–5 and their Lean witnesses, analysis scripts, single-pass human-event coding, sensitivity checks (including the expanded-list check that overturned Version 3's ranking reversal), figures, and bilingual manuscripts.
- **Additional Scope Notes:** One earlier single-task exploratory run (`lotto-covering-thresholds`, launched 18 minutes before R1 on 12 December with the same opening prompt and later formalized in Lean) took place outside the coordinator register and is excluded from the 111-round denominator. Rounds R110–R111, pending integration at the 15:34 CST register freeze, were subsequently released in `rainbow-quota-atlas` and Zenodo (`10.5281/zenodo.25149212`) at 17:04 CST on 13 December.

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

- **Preprint (Version 5):** *Autonomy, proof reuse and correction in Codex-assisted mathematics* (Version 5, 2026). Zenodo. [https://doi.org/10.5281/zenodo.25152807](https://doi.org/10.5281/zenodo.25152807) *(see the Zenodo record for the formal bibliographic author citation)*.
- **Restricted interaction dataset (`ESM_2`):** *De-identified research interaction records (ESM_2) for "Autonomy, proof reuse and correction in Codex-assisted mathematics"* (Version 4, public de-identified edition, 2026). Zenodo. [https://doi.org/10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686).

Use `10.5281/zenodo.25152807` (or the [all-versions DOI `10.5281/zenodo.25150426`](https://doi.org/10.5281/zenodo.25150426)) to cite the open Version 5 preprint archive, which hosts the two PDFs, the LaTeX source ZIP (`codex-math-v5-source.zip`), and `ESM_1.zip` (prior Version 4 remains archived at [10.5281/zenodo.25150427](https://doi.org/10.5281/zenodo.25150427)). The de-identified interaction records (`ESM_2.zip`) are archived separately under restricted file access at [10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686) (all-versions DOI `10.5281/zenodo.25152685`). To use the offline verification commands above from Zenodo downloads, extract the source ZIP and place `ESM_1.zip` and `ESM_2.zip` in a `supplements` directory beside its `README.md`.

[CC BY 4.0 for the papers and documentation, MIT for original code, separate terms for interaction records](LICENSE.md). The records are available for reading and verification. Further distribution requires permission. Third-party materials keep their existing terms. *(Note: Zenodo Version 4 carried a top-level `cc-by-4.0` metadata tag alongside `ESM_2.zip`; Version 5 resolves this mismatch by hosting only the four open files under `cc-by-4.0` and archiving `ESM_2.zip` separately under restricted access at [10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686).)*

## 中文导读（含研究定位与人机分工说明）

**Codex 辅助数学研究中的自主性、证明复用与纠错（第五版 · 归因校准）**

已公开第五版预印本（开放 4 文件）请引用 [10.5281/zenodo.25152807](https://doi.org/10.5281/zenodo.25152807)（[跨版本 DOI `10.5281/zenodo.25150426`](https://doi.org/10.5281/zenodo.25150426) 已解析至第五版）；受限脱敏交互数据集 `ESM_2` 独立存档于 [10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686)（历史第四版存档仍保留于 [10.5281/zenodo.25150427](https://doi.org/10.5281/zenodo.25150427)）。

- **研究定位与人机分工**：本文是对 2026 年 12 月 12–13 日一次由人发起、Codex 执行的数学研究工作流的探索性案例研究与实证审计。**QingCaiA** 发起了底层研究与本次审计课题，负责全程治理与质量把关（提出形式化验证与文献查新要求并采纳/筛选 Codex 提出的具体细则，决策并行规模并拍板将四路全部集中于彩虹图专题，改用专题归档并暂停常规续开，为初稿引入独立模型 Gemini 批评，推动第二至第四版迭代自查与脱敏记录融入，并作出最终发布与授权决定；**作者未编写 Lean 或 Python 代码、未推导形式化证明，亦未对底层数学定理作个人独立核验**）。**OpenAI Codex（GPT-6.3 Astra）** 自主执行了底层数学研究、Lean 4 形式化证明及第 2–111 轮调度指令生成，并在人类高层指令与审阅追问下，**设计、实现并起草了**本次回顾性审计的统计指标、命题 1–5 及其 Lean 见证、分析代码、单轮事件编码、敏感性检验（包括推翻第三版排名反转结论的扩展列表检验）、图表及中英文全文。
- **样本边界补充说明**：12 月 12 日比第 1 轮早 18 分钟由作者以相同开场指令发起的单题探索（`lotto-covering-thresholds`，后补作 Lean 形式化）未进入协调登记表，故不计入 111 轮分母；第 110、111 轮已于 15:34 冻结窗口之后的 17:04 并入 `rainbow-quota-atlas` 与 Zenodo（`10.5281/zenodo.25149212`）公开。

在仓库根目录执行上方三条命令即可离线复算主要结果。ESM_2 公开版进一步遮蔽了三处内部任务题名。脱敏记录仍可能与公开成果关联，仅供阅读与复核，另行传播须获作者许可（Zenodo 第五版已通过将开放 4 文件与受限数据集 `ESM_2` 分拆至独立 DOI [10.5281/zenodo.25152686](https://doi.org/10.5281/zenodo.25152686) 修复了第四版顶层许可元数据冲突）。
