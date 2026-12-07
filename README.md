# Mai Dubai — Digital Transformation Pitch

A responsive, single-page executive-style microsite presenting Raina's Master's Digital Transformation consulting case study on Mai Dubai.

## Files

- `index.html` — complete website (Tailwind CDN + vanilla CSS/JavaScript; no build step).
- `Raina_CV.pdf` — add your CV to the repository root.
- `Mai_Dubai_Consultation_Report.pdf` — optional full report download; add to the repository root if you want the link active.

## Before publishing

Open `index.html` and replace these placeholders:

- `[MY_EMAIL]`
- `[MY_LINKEDIN_URL]`
- `[PENPOT_PROTOTYPE_LINK]`
- `[POWERBI_DASHBOARD_LINK]`

The links are intentionally left as placeholders because the actual URLs were not supplied. Add `Raina_CV.pdf` to the root. Add the report PDF if you want its download link to work.

## Publish with GitHub Pages

1. Create a **public** repository named `mai-dubai-digital-transformation-pitch` under your GitHub account (`raina989`).
2. Upload `index.html` and this `README.md` to the repository root on the `main` branch. Add your CV and optional report PDF to the same root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Set branch to **main** and folder to **/(root)**, then save.
6. Wait for the Pages deployment to complete. The expected URL is:
   `https://raina989.github.io/mai-dubai-digital-transformation-pitch/`

## Important content notes

- This is an outside-in academic proposal, not a commissioned Mai Dubai project or an internal audit.
- The proposed AED 3.2M allocation is an illustrative planning split (AED 1.10M data/cloud; AED 1.30M ERP/integration; AED 0.80M pilots/change). Validate it with discovery and vendor estimates before presenting it as a cost estimate.
- Dashboard figures are illustrative only. The supporting Power BI workbook contains synthetic sample data and must not be represented as Mai Dubai-reported operational performance.
- ALE / EMV formulas are shown as risk-modelling methods; no loss estimates are invented.
- Blockchain is deliberately deferred until traceability requirements and data maturity justify it.

## Technology

HTML5, Tailwind CSS CDN, custom CSS, IntersectionObserver, requestAnimationFrame, and lightweight vanilla JavaScript. No package installation or build command is required.
