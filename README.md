# MPN Detector demo

The interactive demo of the MPN decision-support tool, served at <https://mpndetector.github.io/demo/>. The project page is at <https://mpndetector.github.io/> (repo `mpndetector/mpndetector.github.io`).

- `index.html`: overview.
- `omics.html`: multi-omics tool. Pick a fake patient or drop a one-row CSV; the page calls the demo API on Hugging Face (`dhairyab0069/mpn-detector-demo`), which answers yes, no or insufficient evidence and, after a yes, a subtype.
- `images.html`: redirects to the overview. The experimental image tool is hidden for now; its last version is in commit 2038e6b.
- `method.html`: how it works and its limits.
- `assets/site.css`: styles.

The demo models are trained on fake (synthetic) data only. Nothing uploaded is saved. Research prototype for BIOT6900 at Northeastern University; not for clinical use.

Static HTML, CSS and JavaScript, no build step. Run locally with `python3 -m http.server 8000` (the API allows `localhost:8000`).
