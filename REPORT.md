# Iqbal Literature — Google Indexing Setup Report
Date: 2026-12-07

## Built
Landing site modelled on the IUST Student App site (`~/workspace/iust-student-app-site/`), in `~/workspace/iqbal-literature-site/`:

- `index.html` — Title "Iqbal Literature — Download APK | Complete Works of Allama Iqbal", meta description with the verified short description "Complete Iqbal poetry with English translation, Roman text and audio.", robots `index, follow`, canonical `https://aazimameen1122.github.io/iqbal-literature/`, Open Graph tags, and SoftwareApplication JSON-LD (applicationCategory BookApplication, softwareVersion 3.5.1, author Aazim Ameen, offers price 0 USD). Facts used only from LISTING.txt / verified record: 14 books, 1,728 entries (1,585 poetry poems + 143 prose), verified line-by-line English translations, Roman below each original line (auto-generated, labelled), Zia Mohyeddin audio for 620 poems, light/dark themes, Poem of the Day, Continue Reading, Share as Image, full-text search, permissions INTERNET + ACCESS_NETWORK_STATE only, no accounts/ads/data collection. Privacy section links the existing live policy at https://aazimameen1122.github.io/iqbal-literature-privacy/ (that repo was not changed).
- `icon-512.png` — copied from `~/workspace/apkpure-iqbal/icon/icon-rebuilt-512.png` (the sharp rebuilt 512 icon supplied for the APKPure listing).
- Screenshots (copied from `~/workspace/apkpure-iqbal/screenshots/`, descriptive names + alt text): `screenshot-home.png`, `screenshot-audio-reader.png`, `screenshot-bilingual-reader.png`, `screenshot-book.png`, `screenshot-library.png`, `screenshot-search.png`.
- `robots.txt` — Allow: / + Sitemap: https://aazimameen1122.github.io/iqbal-literature/sitemap.xml
- `sitemap.xml` — single URL, lastmod 2026-12-07.
- `README.md`

No APKPure download URL was linked: no canonical APKPure URL for package `aazim.iqbal.literature` is verified yet (Aazim filed the listing manually on 2026-12-06; publish/submit unconfirmed). The page states "Available on APKPure — Iqbal Literature (aazim.iqbal.literature)" as plain text only.

## Repo / Pages
- Repo (new, public): https://github.com/aazimameen1122/iqbal-literature — initial commit bad2ba3, 11 files.
- GitHub Pages enabled via API: source main branch, root path; status `built`, https enforced.

## Live verification (curl, 2026-12-07)
- https://aazimameen1122.github.io/iqbal-literature/ — 200, correct title confirmed in served HTML.
- https://aazimameen1122.github.io/iqbal-literature/sitemap.xml — 200, correct content.
- https://aazimameen1122.github.io/iqbal-literature/robots.txt — 200, correct content.
- https://aazimameen1122.github.io/iqbal-literature/icon-512.png — 200.

## Remaining — Search Console (NOT done here, separate browser task)
1. Open Google Search Console under aazimameen1122@gmail.com.
2. Add a URL-prefix property: https://aazimameen1122.github.io/iqbal-literature/
3. Verify ownership with the HTML file method: download the `google*.html` verification file Google provides, push it to the root of repo aazimameen1122/iqbal-literature, confirm it serves 200, then click Verify.
4. Submit sitemap: `sitemap.xml` (full URL https://aazimameen1122.github.io/iqbal-literature/sitemap.xml).
5. URL Inspection for https://aazimameen1122.github.io/iqbal-literature/ → Request Indexing.
