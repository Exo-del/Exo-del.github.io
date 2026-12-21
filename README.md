# Mohamed Alouhmy — Portfolio

> Personal portfolio of Mohamed Alouhmy (Exo-del): biology student at FSAC Casablanca, editor and publisher of SiliconPost, and builder of Python, machine-learning and local-AI projects.

## Who

Mohamed Alouhmy is a biology undergraduate at the Faculté des Sciences Aïn Chock (FSAC) in Casablanca, Morocco. He publishes SiliconPost, an independent technology publication, and builds open-source tools that use real data and local language models.

## Selected work

- [SeedBrain-CRS](https://github.com/Exo-del/SeedBrain-CRS): crop-recommendation desktop app with XGBoost trained on 2,900 FAO soil and climate samples across 29 crops (83% accuracy), plus offline explanations through llama.cpp.
- [fsac-wrapper](https://github.com/Exo-del/fsac-wrapper): FastAPI and vanilla JavaScript local mirror of the FSAC faculty website, with live announcements, department pages, statistics and attachments.
- [neuro-evo-sim](https://github.com/Exo-del/neuro-evo-sim): small-scale neuroevolution ecosystem where LIF spiking agents evolve on a 100×100 torus; hidden-neuron counts and vision/smell ranges are heritable and paid for by metabolic upkeep. Live tkinter GUI, behaviour assays and 16-seed 10,000-tick benchmarks; MIT, v0.1.0.
- [Exo-del.github.io](https://github.com/Exo-del/Exo-del.github.io): source of this static portfolio — hand-written HTML, CSS and JS, no build step, served from GitHub Pages.
- [SiliconPost](https://siliconpost.tech/): independent, non-monetized technology publication covering AI, hardware and software. Every claim links to a primary source.
- [SiliconPost Shop](https://siliconpost.tech/shop/): static price-comparison pages for tracked hardware, with affiliate links disclosed and no invented prices.
- [GitHub profile](https://github.com/Exo-del): public repositories, releases and profile README.

## Profiles

- GitHub: <https://github.com/Exo-del>
- LinkedIn: <https://www.linkedin.com/in/mohamed-alouhmy-20a148266/>
- ORCID: <https://orcid.org/0009-0000-4305-4154>
- Weekly briefing: <https://buttondown.com/alouhmi_was_lost>

## This site

Static HTML, CSS and JavaScript — no build step and no dependencies. Black canvas, phosphor-green signal, hairline rules and a monospace grid.

- Homepage: <https://exo-del.github.io/>
- Sitemap: <https://exo-del.github.io/sitemap.xml>
- Structured data: `ProfilePage`, `Person` and `WebSite` JSON-LD
- Social preview: 1200×630 `og-image.png`

## Local preview

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory .
```

Then open <http://127.0.0.1:8080/>.

## Deploy

Push to `main`; GitHub Pages serves the repository root. `.nojekyll` keeps the site served as static files.

## License

MIT — see [LICENSE](LICENSE).
