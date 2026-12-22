# Project Context: Academic Website for Alexander Ross

## Overview
Personal academic website built with Quarto, deployed to GitHub Pages.

## Status: LIVE (updated August 2026)

**Live URL:** https://alexrosspolisci.com

---

## Completed Setup
- [x] Quarto website built
- [x] Content migrated from WordPress
- [x] Headshot and CV PDF added
- [x] Pushed to GitHub: https://github.com/aross005/alexrosspolisci.github.io
- [x] GitHub Pages enabled (main branch, /docs folder)
- [x] Custom domain connected (DNS via WordPress.com)
- [x] HTTPS enabled

---

## File Structure
```
/Users/alexanderross/Desktop/website/
├── _quarto.yml          # Site config (nav, theme, footer, render list)
├── index.qmd            # Homepage with bio
├── cv.qmd               # Embeds CV PDF (academic)
├── resume.qmd           # Embeds resume PDF (unlisted, noindex)
├── projects.qmd         # Research & publications
├── teaching.qmd         # Teaching experience (own navbar tab)
├── contact.qmd          # Contact info
├── custom.scss          # Theme styling (typography, layout - no color overrides)
├── custom.css           # Additional CSS
├── website_helpers.Rmd  # R helper functions for updating site (local only, not in repo)
├── images/
│   └── headshot.jpeg    # Professional photo
├── files/
│   ├── Alex_CV.pdf      # Academic CV PDF
│   └── Alex_Ross_Resume.pdf  # Professional resume PDF
├── docs/                # Rendered site (deployed to GitHub Pages)
├── CNAME                # Custom domain file
├── CHEAT_SHEET.md       # Quick reference for updates
└── README.md            # Deployment instructions
```

---

## Key Info
- **GitHub username:** aross005
- **GitHub repo:** alexrosspolisci.github.io
- **Domain registrar:** WordPress.com
- **Live domain:** alexrosspolisci.com
- **Quarto version:** 1.3.450
- **Theme:** Solar (Bootswatch dark theme)
- **Unlisted resume:** alexrosspolisci.com/resume.html (not linked, has noindex)

---

## Current Site Content
- **Bio:** Currently on the job market. PhD from UC Riverside 2024 (dissertation on politics of student loan debt). Most recently postdoctoral researcher at Université Laval (ended March 2026), working on PASI immigrant integration study. MPP from UC Riverside School of Public Policy. Bio also mentions naturalistic data research (Yelp/Google Reviews). AmeriCorps alum (South-Central LA), taught English in Beijing. News section commented out (infrastructure kept).
- **Research interests:**
  - Personal debt and political behavior (American)
  - Immigration and immigrant political attitudes (American and comparative)
  - Political behavior (comparative)
  - Inequality
  - Online political behavior
  - Text as data, social media data, and survey methodology
- **Publication:** "Strategic Considerations and Support for Direct Democracy" in *Electoral Studies*
- **Conditionally accepted:** Group Threat & Solidarity (Yelp/Mexican restaurants, with Hobbs and Collingwood), conditionally accepted at Public Opinion Quarterly (2026-12-22); listed under Publications
- **Under review:** 4 papers (Deserving Debtors, Buying Love? How Government Benefits Shape Immigrant Political Attachment, Home Sweet Home/FREI, Home is Where the... Immigration Attitudes Are?)
- **Current projects:** Naturalistic data and political attitudes (Yelp/Google Reviews), PASI (immigrant integration panel study, data from Université Laval postdoc)
- **Working papers:** 9 papers listed, including Enforcement on the Ground (ICE detentions x Yelp/Google reviews of Mexican restaurants, solo, source project at `~/Desktop/ICE project`), BLM Protests and Online Reviews of Black-Owned Businesses (with Hobbs, Onursal, and Garnett), In the Line of Fire (gun retailers/mass shootings, with Oklobdzija), Rating the Reckoning (#MeToo/Kavanaugh, women-led businesses, with Hobbs), and Race, Party, or Both? (racially polarized voting after Callais, with Collingwood, Lajevardi, and Walker)
- **Teaching:** Separate page; 4 courses as instructor of record, TA for Political Science and Public Policy at UC Riverside
- **Grants:** 3 from UC Riverside + CSDC Conference Travel Grant (2025)

---

## What to Edit for Common Updates

| Task | File to Edit |
|------|--------------|
| Update bio/intro | `index.qmd` |
| Update CV | Edit `~/Desktop/Jobs_actual/templates_actual/Alex_CV.tex` (live CV source), compile with pdflatex, copy PDF to `files/Alex_CV.pdf` |
| Update resume | Replace `files/Alex_Ross_Resume.pdf` |
| Add publication/paper | `projects.qmd` |
| Update teaching info | `teaching.qmd` |
| Update contact info | `contact.qmd` |
| Change site styling | `custom.scss` or `custom.css` |
| Change nav/footer | `_quarto.yml` |
| Change theme | `_quarto.yml` (format > html > theme) - avoid color overrides in custom.scss |

---

## Update Workflow
```bash
cd /Users/alexanderross/Desktop/website
# 1. Edit .qmd files
# 2. Render
quarto render
# 3. Stage, commit, push
git add .
git commit -m "Description of changes"
git push
```

**Note:** `_quarto.yml` has a render list that only includes the main site pages (index, cv, resume, projects, teaching, contact). The Projects folder is excluded from rendering.

See `CHEAT_SHEET.md` for detailed instructions.

---

## R Helper Functions

The `website_helpers.Rmd` file contains R functions for updating the site. Open it in RStudio and run the setup chunk to load the functions.

| Function | Purpose |
|----------|---------|
| `update_cv(path)` | Copy new CV PDF to website |
| `update_resume(path)` | Copy new resume PDF to website |
| `render_site()` | Render Quarto site to HTML |
| `preview_site()` | Open local preview in browser |
| `open_live_site()` | Open live site in browser |
| `git_status()` | Show git status |
| `push_changes(message)` | Commit and push to GitHub |
| `quick_cv_update(path)` | All-in-one CV update |

**Quick CV update from R:**
```r
quick_cv_update("~/Downloads/My_New_CV.pdf")
```

---

## Change Log

**2026-12-22**
- *Group Threat and Solidarity* (with Hobbs and Collingwood) conditionally accepted at *Public Opinion Quarterly*. Moved it from "Revise and Resubmit" to Publications (listed first, as "Conditionally accepted at") on the CV and in `projects.qmd`, removed the now-empty Revise and Resubmit section from both, and updated its Current Projects blurb status. Recompiled CV, re-rendered, pushed.
- Resume: changed the same paper's status to "Conditionally accepted at *Public Opinion Quarterly*" in the source `~/Desktop/Non academic jobs/Alex_Ross_Resume_with_pubs.tex`, recompiled with pdflatex (one page, no other text change), and replaced `files/Alex_Ross_Resume.pdf` and `docs/files/Alex_Ross_Resume.pdf`. Pushed.

**2026-12-15**
- Added *The Introduction and Passage of Pro- and Anti-Vaccine Legislation in the U.S. States, 2019-2023* (with Shaun Bowler, Adam Hobbs, and Richard Carpiano) to Working Papers on the CV and `projects.qmd`. Working title assigned for the listing (the drafts are untitled); no Current Projects blurb. Source project at `~/Desktop/Vaccine project`. Recompiled CV, re-rendered, pushed.

**2026-09-06**
- Added Nazita Lajevardi and Hannah Walker as coauthors on *Race, Party, or Both?* (CV + both mentions in `projects.qmd`).
- Added the ICE detentions project to the site and CV as *Enforcement on the Ground: ICE Detentions and Online Reviews of Mexican Restaurants* (working title assigned for the listing; no coauthors listed). Current Projects blurb under Naturalistic Data describes the pipeline (DDP FOIA detention records FY12-23, facility geocoding, Yelp + Google AZ review panels, reviewer-composition and sentiment outcomes) without claiming findings, since results are still exploratory. Added to Working Papers on both.
- Moved *Home is Where the... Immigration Attitudes Are?* (with Hobbs) from Working Papers to Under Review on the CV and `projects.qmd`; updated its blurb status and the Housing intro. Recompiled CV, re-rendered, pushed.

**2026-08-24 (later)**
- Reorganized Current Projects on `projects.qmd`: split "Housing, Race, and Voting" into a "Housing" subsection (through-line intro + both Hobbs housing papers, adding a blurb for *Home Sweet Home?*/FREI, under review) and a "Voting Rights" subsection (*Race, Party, or Both?* with Collingwood).

**2026-08-24**
- Moved *Group Threat and Solidarity* (with Hobbs and Collingwood) from Under Review to a new "Revise and Resubmit" section (R&R at *Public Opinion Quarterly*) on the CV and in `projects.qmd`; updated its Current Projects blurb status. Recompiled CV, re-rendered, pushed.

**2026-08-20**
- CV source folder was renamed: the live CV source is now `~/Desktop/Jobs_actual/templates_actual/Alex_CV.tex` (was `Templates/`).
- Added Adam Hobbs as co-author on *Rating the Reckoning* (CV + both mentions in `projects.qmd`).
- Added two new in-progress papers to the CV (Working Papers) and `projects.qmd` (new "Housing, Race, and Voting" subsection under Current Projects + Working Papers list):
  - *Home is Where the... Immigration Attitudes Are?* (with Adam Hobbs; housing affordability and immigration attitudes, CES + pre-registered survey experiment)
  - *Race, Party, or Both? Racially Polarized Voting After Callais* (with Loren Collingwood; RPV with party registration controls across CA/FL/NC)
- Recompiled CV, copied to `files/Alex_CV.pdf`, re-rendered site, pushed live.

**2026-08-12**
- Added Tre Garnett as co-author on the BLM Protests paper (CV + both mentions in `projects.qmd`).
- Added two new in-progress naturalistic data papers to the CV (Working Papers) and `projects.qmd` (Current Projects blurbs + Working Papers list):
  - *In the Line of Fire: Evidence of Political Shocks in Gun Retailer Online Consumer Behavior* (with Stan Oklobdzija)
  - *Rating the Reckoning: Gender-Salience Shocks and Online Reviews of Women-Led Businesses* (solo)
- Recompiled CV from `~/Desktop/Jobs_actual/Templates/Alex_CV.tex` (the live CV source), copied to `files/Alex_CV.pdf`, re-rendered site, pushed live.
- Repo cleanup: index had all files staged as deleted from an earlier reset; resolved via `git add -A`. `.claude/settings.local.json` and `Screenshot*.png` untracked (now gitignored), files remain on disk.

---

## Contact Info (for reference)
- Email (preferred): alex.frederick.ross@gmail.com
- Université Laval: alexander-frederick.ross.1@ulaval.ca
- Twitter: @aross005
- GitHub: aross005
- Google Scholar: https://scholar.google.com/citations?user=n7m5UVcAAAAJ&hl=en
