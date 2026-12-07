# Stock market prediction project website

Michael Wisoff · ECON 3015A · December 7, 2026

This folder contains a static, single-page website for GitHub Pages. The website files are complete when this folder includes the notebook, its readable HTML version, the two result CSVs, package requirements, data notes and the figure under `assets/`.

## Publish with GitHub Pages

1. Sign in to GitHub and create a repository, for example `econ3015-stock-market`. Use a public repository if you use GitHub Free.
2. Open this website folder on your computer. Upload **its contents** to the repository's top level, keeping the `assets` folder and its contents together. `index.html` must be at the repository root; do not upload the ZIP itself or an extra enclosing `website` folder. Do not upload the raw `sp500.csv` from the separate course submission package.
3. Commit the uploaded files to the `main` branch.
4. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose **main** and **/(root)**, then click **Save**.
5. Wait for GitHub Pages to finish deploying. Open the exact website URL shown in the Pages settings. For this repository type the URL usually has the form `https://YOUR-USERNAME.github.io/econ3015-stock-market/`; use the actual URL GitHub shows you.
6. Verify the site loads, the chart appears, the section links work, the readable notebook opens, and the notebook, results and resource links open or download correctly. Check once on a narrow/mobile window as well.
7. Submit the **published website URL** for the December 7 Project Website assignment. A local `index.html`, a ZIP file or a repository URL alone does not meet the published-website requirement.

GitHub may take up to 10 minutes to publish changes. If the page returns 404, check that `index.html` is at the selected root, the source is `main` and `/(root)`, and deployment has completed.

Official instructions:

- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
- [Configure a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Reproducibility

Read `DATA_README.md` for the exact input dataset identity and source, and `requirements.txt` for the analysis environment. The public folder intentionally identifies rather than redistributes the raw classroom CSV. The separate final-program submission package includes that CSV so the submitted notebook can run without downloading data.

Publishing is a remaining account action: this folder does not itself create or verify a live GitHub Pages URL.
