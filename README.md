# 行列式入门（重写本） / Enkonduko al Determinantoj (Reskribo) / An Introduction to Determinants (Rewritten)

[中文](#中文) · [English](#english) · [Esperanto](#esperanto)

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

> 一个纯属娱乐的重写项目：把 Determinantulo 的《行列式入门》改写成语言更自然、排版更清爽的 A4 中文读本。

---

## 中文

### 这是什么

本书是 **Determinantulo** 原著《行列式入门》（世界语书名 *Enkonduko al Determinantoj*，英文书名 *An Introduction to Determinants*）的**非官方中文自然语言重写本**。

重写保留了原书的数学内容、定义、定理、例子与证明主线，只调整叙述顺序、语言和版式，并加入章首问题、章末回收、TikZ 图、错误推理盒和习题解答等教学装置。正文按原书 §1.1–§1.32 重组为 7 章，附录 A 压缩原书附录 A、B 的预备知识，附录 B 给出原书 Afterstories 52 节的逐节阅读地图，附录 C 给出章节对照、编号索引、术语表和底本说明。

- **成品 PDF（A4，91 页）**：[dist/determinant-rewrite-a4.pdf](dist/determinant-rewrite-a4.pdf)
- **LaTeX 源码**：[book/](book/)
- **提示词优化记录**：[docs/prompt-optimized.md](docs/prompt-optimized.md)

### 致谢与引用

本书的源头是 Determinantulo 的《行列式入门》。感谢原作者写出这本亲切、克制、有自己坚持的入门书，并以 **0BSD** 许可开放原书与源码，让后来的重写和再发布成为可能。

如果引用原始项目，请使用：

> Determinantulo. *行列式入门*（*Enkonduko al Determinantoj* / *An Introduction to Determinants*）. GitHub 仓库：<https://github.com/septsea/det>，提交 `b582eceadb58da636cbd3d85b37e2d270fd48e5c`（2025-06-28）.

- 原书仓库：<https://github.com/septsea/det>
- 原书许可：0BSD。原始许可全文保存在 [LICENSES/0BSD.txt](LICENSES/0BSD.txt)，完整出处与改写说明见 [NOTICE.md](NOTICE.md)。
- **本重写本是非官方版本，不代表原作者或原仓库的认可。**

### 许可

- 本重写本及其源码采用 **MIT + No Capture License 1.1（MITNC-1.1）**，全文见 [LICENSE](LICENSE)。
- MITNC 项目地址：<https://github.com/the-shop/mitnc>。
- 请注意：MITNC 是 **source-available** 许可，并非 OSI 定义下的开源许可；使用前请阅读 [LICENSE](LICENSE) 全文。
- 原书及其源码的 0BSD 许可不因本重写而改变；原书内容仍可按 0BSD 使用。0BSD 全文见 [LICENSES/0BSD.txt](LICENSES/0BSD.txt)。

### 如何构建

需要能够使用 `xelatex` 的 TeX 环境（如 TeX Live 或 MiKTeX），并安装 `ctex`、`tcolorbox`、`tikz`、`longtable` 等宏包。

```bash
cd book
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

生成的 `main.pdf` 为 A4 成品。

### 娱乐项目声明

本项目纯属娱乐项目，由 deepseek v4.1 flash-1214 编写。它不是官方版本，也不承诺任何教学、出版或法律上的适用性；如需系统学习线性代数，请以正规教材和任课教师的课程为准。

---

## English

### What this is

This repository contains an **unofficial Chinese natural-language rewrite** of *Enkonduko al Determinantoj* (*An Introduction to Determinants*) by **Determinantulo**.

The rewrite preserves the original mathematical content, definitions, theorems, examples, and main line of proof. It changes the ordering, language, and layout, and adds chapter-opening questions, end-of-chapter recaps, TikZ diagrams, “bad reasoning” boxes, and worked exercises. The main text covers original §§1.1–1.32 in seven chapters. Appendix A condenses the prerequisite material from the original appendices A and B; Appendix B provides a section-by-section reading map of the 52 Afterstories; Appendix C contains the section concordance, numbering index, terminology table, and source notes.

- **Finished PDF (A4, 91 pages)**: [dist/determinant-rewrite-a4.pdf](dist/determinant-rewrite-a4.pdf)
- **LaTeX source**: [book/](book/)
- **Prompt optimization record**: [docs/prompt-optimized.md](docs/prompt-optimized.md)

### Acknowledgements and citation

This book exists because of Determinantulo’s *Enkonduko al Determinantoj*. Many thanks to the original author for writing such a friendly, restrained, and principled introduction — and for releasing the original book and source under the **0BSD** license, which made this rewrite and redistribution possible.

If you cite the original project, please use:

> Determinantulo. *行列式入门* (*Enkonduko al Determinantoj* / *An Introduction to Determinants*). GitHub repository: <https://github.com/septsea/det>, commit `b582eceadb58da636cbd3d85b37e2d270fd48e5c` (2025-06-28).

- Original repository: <https://github.com/septsea/det>
- Original license: 0BSD. A copy is kept in [LICENSES/0BSD.txt](LICENSES/0BSD.txt); see [NOTICE.md](NOTICE.md) for full provenance and modification notes.
- **This rewrite is unofficial and is not endorsed by the original author or the original repository.**

### License

- This rewrite and its source are licensed under the **MIT + No Capture License 1.1 (MITNC-1.1)**. See [LICENSE](LICENSE).
- MITNC project: <https://github.com/the-shop/mitnc>.
- Note that MITNC is **source-available**, not an OSI-approved open-source license. Please read [LICENSE](LICENSE) before use.
- The original work and its source remain available under 0BSD; the original is not relicensed by this repository. See [LICENSES/0BSD.txt](LICENSES/0BSD.txt).

### Building

Use a TeX distribution with `xelatex` support (TeX Live or MiKTeX) and the packages `ctex`, `tcolorbox`, `tikz`, `longtable`, etc.

```bash
cd book
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

The result is an A4 PDF.

### For-fun statement

This project is purely a for-fun project, written by deepseek v4.1 flash-1214. It is not an official edition and comes with no warranty of suitability for teaching, publishing, or any legal purpose. For a systematic course in linear algebra, please rely on a proper textbook and your instructor.

---

## Esperanto

### Kio estas ĉi tio

Ĉi tiu deponejo enhavas **neoficialan ĉinan reskribon** de *Enkonduko al Determinantoj* (*An Introduction to Determinants*) de **Determinantulo**.

La reskribo konservas la matematikan enhavon, difinojn, teoremojn, ekzemplojn kaj la ĉefan linion de la pruvoj. Ĝi ŝanĝas la ordon, la lingvon kaj la aranĝon, kaj aldonas demandojn komence de ĉiu ĉapitro, resumojn ĉe la fino de la ĉapitroj, TikZ-desegnaĵojn, skatolojn pri “erara rezono” kaj solvitajn ekzercojn. La ĉefa teksto traktas la originalajn §§1.1–1.32 en sep ĉapitroj. Aldono A kunpremas la antaŭsciaĵojn el la originalaj aldonoj A kaj B; Aldono B donas sekcio-post-sekcian legomapon de la 52 Afterstories; Aldono C enhavas la konfrontan tabelon, la numeran indekson, la terminologion kaj fontnotojn.

- **Pretiga PDF (A4, 91 paĝoj)**: [dist/determinant-rewrite-a4.pdf](dist/determinant-rewrite-a4.pdf)
- **LaTeX-fonto**: [book/](book/)
- **Protokolo de prompta optimumigado**: [docs/prompt-optimized.md](docs/prompt-optimized.md)

### Dankoj kaj citado

Ĉi tiu libro ekzistas danke al *Enkonduko al Determinantoj* de Determinantulo. Koran dankon al la origina aŭtoro pro tiel afabla, sindetenema kaj principa enkonduko — kaj pro tio, ke li eldonis la originalan libron kaj fonton sub la permesilo **0BSD**, kio ebligis ĉi tiun reskribon kaj redisdonadon.

Se vi citas la originan projekton, bonvolu uzi:

> Determinantulo. *行列式入门* (*Enkonduko al Determinantoj* / *An Introduction to Determinants*). GitHub-deponejo: <https://github.com/septsea/det>, komito `b582eceadb58da636cbd3d85b37e2d270fd48e5c` (2025-06-28).

- Originala deponejo: <https://github.com/septsea/det>
- Originala permesilo: 0BSD. Kopio troviĝas en [LICENSES/0BSD.txt](LICENSES/0BSD.txt); vidu [NOTICE.md](NOTICE.md) por la plena deveno kaj ŝanĝnotoj.
- **Ĉi tiu reskribo estas neoficiala kaj ne estas aprobita de la origina aŭtoro aŭ de la originala deponejo.**

### Permesilo

- Ĉi tiu reskribo kaj ĝia fonto estas sub la **MIT + No Capture License 1.1 (MITNC-1.1)**. Vidu [LICENSE](LICENSE).
- MITNC-projekto: <https://github.com/the-shop/mitnc>.
- Atentu: MITNC estas **fontdisponebla** permesilo, ne OSI-aprobita malfermitkoda permesilo. Bonvolu legi [LICENSE](LICENSE) antaŭ uzo.
- La originala verko kaj ĝia fonto restas sub 0BSD; la originalo ne estas relicencita de ĉi tiu deponejo. Vidu [LICENSES/0BSD.txt](LICENSES/0BSD.txt).

### Kiel konstrui

Uzu TeX-distribuaĵon kun `xelatex` (TeX Live aŭ MiKTeX) kaj la pakaĵojn `ctex`, `tcolorbox`, `tikz`, `longtable` ktp.

```bash
cd book
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

La rezulto estas A4-formata PDF.

### Pro-amuza deklaro

Ĉi tiu projekto estas tute amuza projekto, verkita de deepseek v4.1 flash-1214. Ĝi ne estas oficiala eldono kaj ne donas garantion pri taŭgeco por instruado, eldonado aŭ iu ajn jura celo. Por sistema studo de lineara algebro, bonvolu fidi je taŭga lernolibro kaj via instruisto.
