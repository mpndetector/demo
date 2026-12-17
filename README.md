# MPN Detector demo

The interactive demo of the MPN decision-support tool, served at <https://mpndetector.github.io/demo/>. The project page is at <https://mpndetector.github.io/> (repo `mpndetector/mpndetector.github.io`).

- `index.html`: overview.
- `omics.html`: multi-omics tool. One patient file holds all three data types: a CSV with a header row of marker names and one row of values (the page's template lists every marker). Each data type with values is sent to the demo API on Hugging Face (`dhairyab0069/mpn-detector-demo`), data types with no values are skipped, and the answers are combined. The example buttons load an example patient for every data type at once: all healthy, all MPN or all unclear, plus mixed examples where the data types disagree, one is unclear, a healthy patient has one data type saying MPN, only RNA is available, or one data type has too many missing values. The API answers yes, no or insufficient evidence and, after a yes, a subtype.
- `images.html`: redirects to the overview. The experimental image tool is hidden for now; its last version is in commit 2038e6b.
- `method.html`: how it works and its limits.
- `assets/site.css`: styles.

The demo models are trained on fake (synthetic) data only. Nothing uploaded is saved. Research prototype for BIOT6900 at Northeastern University; not for clinical use.

Static HTML, CSS and JavaScript, no build step. Run locally with `python3 -m http.server 8000` (the API allows `localhost:8000`).
