# IberoPrint3D: Information Security Risk Assessment and Treatment

An information security risk assessment and treatment plan for IberoPrint3D, a 3D-printing company case study. The work follows the ISO/IEC 27005:2022 risk management process: it ranks nine risk scenarios, evaluates additional controls and three recommendations with cost-benefit analysis and a 5-year NPV, and assesses the company's cybersecurity capability with the CNCS CiberCheckUp and the Portuguese National Cybersecurity Framework (QNRCS).

The deliverables are the report (`report/`, built to `Report.pdf`), the calculations workbook (`workbook/Calculations.xlsx`) and the CiberCheckUp export (`cibercheckup/CiberCheckUp_Resultados.pdf`).

## Repository layout

| Folder | Contents |
|---|---|
| `report/` | The LaTeX report: the main work (see below). |
| `workbook/` | `Calculations.xlsx` (the main calculations workbook) and the supporting workbooks `Additional_info.xlsx`, `Part1_Risk_Register.xlsx` and `Part3_Recommendations.xlsx`. |
| `cibercheckup/` | The CiberCheckUp export (`CiberCheckUp_Resultados.pdf`), the full result image and the evidence for each answer. |
| `course-material/` | The case brief, the QNRCS (English edition) and the CNCS capability assessment framework (QACC). |
| `drafts/` | The Markdown and Word drafts of each part, written before the LaTeX report. Kept for reference; the report is now the source. |
| `archive/` | Old notes, sources and scripts that are no longer used, kept for reference only (see `archive/README.md`). |

`TODO.md` lists possible further improvements.

## Report

The report source is in `report/`:

- `Report.tex`: the main file; it only lists the sections in order.
- `style.tex`: the shared look (fonts, colours, headings, header and footer, tables). Change the style here, not in the section files.
- `sections/`: one file per section and appendix. Edit these.
- `figures/`: images used by the report.

### Compiling the report

The report must be built with **XeLaTeX** (not pdfLaTeX): it uses `fontspec` for system fonts and has Unicode characters (`€`, `→`, `−`) in the source. No BibTeX step is needed; the references are written by hand.

From the `report/` folder:

```bash
cd report
latexmk -xelatex Report.tex
```

Without `latexmk`, run XeLaTeX twice (the second run settles the PDF bookmarks and links):

```bash
cd report
xelatex Report.tex
xelatex Report.tex
```

The output is `report/Report.pdf`.

**Fonts.** The report uses Cambria and Calibri where they are installed (Windows), and otherwise falls back to Caladea and Carlito, which have the same metrics, so the layout does not change. On Fedora these come from the `google-crosextra-caladea-fonts` and `google-carlito-fonts` packages; on Debian/Ubuntu from `fonts-crosextra-caladea` and `fonts-crosextra-carlito`.

**VS Code (LaTeX Workshop).** Choose the "latexmk (xelatex)" recipe; the default pdfLaTeX recipe fails on `fontspec`.
