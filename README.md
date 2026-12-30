# Cognitive Core Project Website

Source repository for **[cogcore-org.github.io](https://cogcore-org.github.io)** — the project landing page for **Cognitive Core** (*"Reasoning in the core. Knowledge in cartridges."*).

## Project Links

- **Live Website:** https://cogcore-org.github.io
- **Main Code & Runtime Repository:** https://github.com/cogcore-org/cognitive-core
- **Project Roadmap:** https://github.com/cogcore-org/cognitive-core/blob/main/ROADMAP.md
- **Latest Technical Report (v2.0 PDF):** https://github.com/cogcore-org/cognitive-core/blob/main/docs/Cognitive_Core_v2.0_Technical_Report.pdf
- **Open-Weight Model Zoo (`4` Apache-2.0 Models):** https://huggingface.co/cogcore

## Contents

- `index.html` — Single-file static page (zero build step, zero external JS frameworks, full light/dark theme support, synchronized 3-act animation, exact-Bezier recorded router trace, and interactive `N = 30 → 1,000` KV scaling explorer).
- `og-banner.png` — OpenGraph / social preview card (`1200×630`).

## Local Preview

```bash
python3 -m http.server 8080
# Open http://127.0.0.1:8080
```
