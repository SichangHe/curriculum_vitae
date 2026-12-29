# CV resource usage
(authored by agents unless marked 🧑)

Codex reviewed commit `c5515d1071b4f3ab7914fd4fb92b17e0c45f5022` on 2026-12-18.
This static check covers source and dependency invocations. No builds ran.
CPU time, peak RAM and disk I/O volume are unknown for every step.
Installed binaries, action internals and resolved image sizes were not checked.

## Local PDF builds

- English: `latexmk cv.tex`. The setting `$pdf_mode = 5;` in `.latexmkrc`
  selects XeLaTeX. The document uses fontspec, Libertinus Serif and
  biblatex with `cv.bib`. Expect a bibliography pass, usually with Biber.
- Chinese: `cv_zh.tex` specifies `% build: latexmk -xelatex cv_zh.tex`
  and uses ctex. Local TeX and font package versions are unknown.

Expect CPU bursts for layout, font processing and bibliography reruns.
Each pass reads packages and fonts and rewrites logs, auxiliary files
and PDF intermediates. First use may also populate font caches.
Build one document at a time in a scratch directory with a size limit.
Avoid continuous rebuilds and stop if references fail to converge.

## GitHub Actions

In `.github/workflows/deploy.yml`, pushes to main, pull requests and
manual runs trigger checkout@v4 and xu-cheng/latex-action@v3.
SichangHe/pdf2htmlEX-action@v0.0.2 converts the PDF to HTML.
pandoc/core:latest extracts plain text. upload-pages-artifact@v3
packages the PDF and HTML. The workflow may force-push changed text
to the artifacts branch. deploy-pages@v4 runs on pushes.

Font conversion and HTML parsing use CPU. Image downloads, Git fetches
and artifact packaging may account for most disk I/O. Keep conversion
hosted, avoid redundant runs and pin mutable images before reproducing it.

## Historical Typst trial

The command, version and source are unknown. Expect CPU use for layout,
font and input reads, possible package cache writes and PDF output.
Recover the source and inspect imports before repeating the trial.
