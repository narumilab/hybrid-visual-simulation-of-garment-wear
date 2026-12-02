# Hybrid Visual Simulation of Garment Wear — Project Page

Project page for the SCF 2026 paper **"Hybrid Visual Simulation of Garment Wear."**

Kaito Kikuchi<sup>1</sup>, Peizhuo Li<sup>2</sup>, Rin Ishiguro<sup>1</sup>, I-Chao Shen<sup>3</sup>,
Olga Sorkine-Hornung<sup>2</sup>, Koya Narumi<sup>1</sup>, Takeo Igarashi<sup>3</sup>

<sup>1</sup>Keio University · <sup>2</sup>ETH Zurich · <sup>3</sup>The University of Tokyo

*The 11th ACM Symposium on Computational Fabrication (SCF '26), December 6–8, 2026, Tokyo, Japan.*
DOI: [10.1145/3828611.3845642](https://doi.org/10.1145/3828611.3845642)

🔗 **Live page:** https://narumilab.github.io/hybrid-visual-simulation-of-garment-wear/
💻 **Code & dataset:** https://github.com/kaito0307/hybrid-visual-simulation-of-garment-wear
🎬 **Video:** [YouTube](https://youtu.be/UAYt9F0bQsI) · [Download MP4 (187 MB)](https://github.com/narumilab/hybrid-visual-simulation-of-garment-wear/releases/download/v1.0/HybridVisualSimulationofGarmentWear_SCF2026.mp4)

---

## Publishing

This repository is a static site served directly by GitHub Pages.

1. Go to **Settings → Pages**.
2. Under *Build and deployment*, set **Source** to `Deploy from a branch`.
3. Choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute or two, the page is live at
   `https://narumilab.github.io/<repository-name>/`.

`.nojekyll` is included so that GitHub Pages serves every file as-is instead of
running Jekyll over it.

**Editing `style.css`?** Bump the version in `index.html`
(e.g. `style.css?v=3` → `style.css?v=4`). GitHub Pages lets browsers cache files for
about 10 minutes, so without the bump returning visitors may keep seeing the old styles.

## Structure

```
.
├── index.html        # the project page
├── style.css         # styles (light, responsive)
├── images/           # figures exported from the paper
│                     #   (page uses fig01, fig10, fig11; the rest are kept for reuse)
│   ├── fig01_teaser.jpg
│   ├── fig02_overview.jpg
│   ├── fig03_device.jpg
│   ├── fig04_device_back.jpg
│   ├── fig05_fabrics.jpg
│   ├── fig06_denim_progression.jpg
│   ├── fig07_wearmaps.jpg
│   ├── fig08_nca_pipeline.jpg
│   ├── fig09_gaussian.jpg
│   ├── fig10_results_jumping.jpg
│   ├── fig11_results_running.jpg
│   ├── fig12_fullscale.jpg
│   ├── fig13_dataset_all.jpg
│   └── fig14_real_pants.jpg
├── .nojekyll
└── README.md
```

## To do after the first deployment

- [ ] Optionally host the **paper PDF** under `paper/` and repoint the "Paper" button
      in `index.html` (the paper is CC BY 4.0, so redistribution is allowed).
- [ ] Update `og:url` and `og:image` in `index.html` if the repository name differs
      from `hybrid-visual-simulation-of-garment-wear`.
- [ ] Link this page from the lab website and from the code repository's README.

## License

The paper is published under a
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/);
the figures on this page are reproduced from it under those terms.
