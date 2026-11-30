# Academic Website Update Plan — November 2026

Prepared November 30, 2026. Branch: `website-refresh-2026-11`.

## 1. Scope and current state

This document plans the November refresh; it does not implement it. The requested branch already existed and was checked out at inspection. The starting working tree was clean, at commit `209119e` (`Rename CV_Yufan_Aug2026.pdf to CV_Yufan.pdf`). Only this plan is to be added in the current task. No website content, application code, dependencies, deployment settings, commits, remote branches, or hosted resources are to be changed.

The future implementation should preserve the current design, architecture, and behavior. Prefer content changes using the existing page types. Do not migrate frameworks, introduce a CMS, add dependencies, redesign navigation or publication cards, enable translations or one-page mode, or change hosting.

Evidence levels used below:

- **Repository evidence:** existing content and implementation inspected locally.
- **User-confirmed:** the fellowship was completed August–November 2026; the two requested papers are published; the six requested research areas are in scope.
- **Publisher evidence:** linked public article records inspected or retrieved through publisher search results during planning.
- **Needs confirmation:** missing project details, new achievements, precise fellowship activities, and unresolved bibliographic date differences. These must not be filled with invented details.

## 2. Repository, reusable components, and deployment

### Active architecture

| Location | Purpose and implementation implications |
| --- | --- |
| `package.json`, `package-lock.json`, `.nvmrc` | PRISM template, Next.js 15.3.3, React 19, TypeScript, Tailwind CSS 4; Node 22 specified. Existing TOML, BibTeX, and Markdown dependencies cover this refresh. |
| `content/config.toml` | Site identity, footer update date, navigation, features, locale configuration. Current routes: About `/`, Publications `/publications`, Awards `/awards`, CV `/cv`. Last-updated value is July 20, 2026. |
| `content/about.toml`, `content/bio.md`, `content/news.toml` | Home page research interests and About → Selected Publications → News sections. Four selected publications can be displayed. News is rendered in file order. |
| `content/publications.toml`, `content/publications.bib` | Publication page configuration and canonical publication records. Currently two published records and two under-review records. |
| `content/awards.toml` | Ordered award and recognition cards. |
| `content/cv.toml`, `content/cv.md`, `public/CV_Yufan.pdf` | Online CV uses the text page renderer; the PDF is a separate downloadable asset. Updating Markdown does not update the PDF. |
| `src/lib/config.ts`, `src/lib/content.ts` | Read TOML, Markdown, and BibTeX at build time; support localized fallback. English is currently fixed and localization disabled. |
| `src/app/page.tsx`, `src/components/home/HomePageClient.tsx` | Load and render home sections. Selected records are filtered by `selected` and then limited by the About configuration. |
| `src/app/[slug]/page.tsx` | Generates static routes from navigation targets and dispatches `publication`, `card`, and `text` configurations. Adding a configured card page does not require a new route file. Also generates page metadata. |
| `src/components/pages/DynamicPageClient.tsx` | Shared `max-w-4xl` page container, responsive padding, and existing page renderers. |
| `src/components/pages/CardPage.tsx`, `TextPage.tsx` | Reusable cards and Markdown pages; already support the project and CV content needed here. |
| `src/components/publications/PublicationsList.tsx`, `FormattedBibTeXText.tsx` | Publication cards, highlighted author names, DOI links, search, year/type filters, abstract/BibTeX expansion, and citation copying. Existing groups are **Under Review**, then **Published**, each sorted newest first. |
| `src/lib/bibtexParser.ts`, `src/types/publication.ts` | Parse explicit publication status, full author lists, year/month, DOI, volume, issue, pages, descriptions, and selected flags. The parser defaults to published unless a recognized status or `journal = {Under review}` says otherwise. |
| `src/components/layout/Navigation.tsx`, `Footer.tsx`, `src/app/layout.tsx` | Shared desktop/mobile navigation, theme controls, footer date, layout, and metadata. Navigation comes from configuration. |
| `src/app/globals.css`, `tailwind.config.mjs` | Existing navy/gold palette, neutral surfaces, serif heading stack and Inter/system sans-serif body stack, spacing, dark theme, and effects. Preserve these definitions. |
| `public/images/`, `public/papers/` | Current portrait and publication previews. Reuse these; new previews are optional and require appropriate public assets. |
| `legacy-site/` | Archived standalone HTML and assets, including a different PDF. This is not the source used by the current Next.js export. Leave unchanged; its stale fellowship wording is archival, not a live reference. |

### Deployment configuration

- `next.config.ts` specifies `output: 'export'`, `trailingSlash: true`, empty `basePath`, and unoptimized images. The build produces `out/`; retain this configuration for the existing user-site architecture.
- `.github/workflows/deploy.yml` uses Ubuntu, Node 22, `npm ci`, `npm run build`, and GitHub Pages artifact/deploy actions. It builds pushes to `main`, pull requests targeting `main`, and manual runs.
- Pull-request runs build without uploading a Pages artifact or deploying. Pushes to `main`, and manual runs on `main`, upload `out/` and deploy to the `github-pages` environment. A manual run on another branch builds only.
- `docs/deployment.md` and its Chinese counterpart are generic template guidance. The English guide describes manual branch uploads and optional workflow activation, while the checked-in workflow already has automatic `main` deployment configured. Treat the workflow as the repository's executable configuration. Remote Pages settings and the last successful deployment were not inspected.
- No Sites hosting manifest or Sites migration is needed. Do not register, synchronize, or publish a new hosted site.
- No automated test suite is defined. `package.json` includes `dev`, `build`, `start`, and `lint`; the lint script is `next lint`. Do not assume that script works without checking the installed toolchain. The exported site should be previewed with a static server rather than relying on `next start`.

## 3. Proposed file changes for the later implementation

| File | Action | Proposed change |
| --- | --- | --- |
| `content/config.toml` | Modify | Add Research Projects navigation after Publications: `type = "page"`, `target = "research-projects"`, `href = "/research-projects"`. Set the footer update date to the actual refresh date once content is implemented; do not backdate a later release. |
| `content/research-projects.toml` | Create | A `type = "card"` page with title, short description, and six `[[items]]` entries using existing `CardItem` fields. See section 6. |
| `content/bio.md` | Modify | Add a concise completed fellowship sentence with institution and August–November 2026 dates. Add a short link to Research Projects where it fits the existing prose. Preserve current affiliation and degree status unless corrected by the user. |
| `content/news.toml` | Modify | Add November fellowship completion and publisher-dated publication announcements; revise the June fellowship selection entry to remove future wording while retaining its historical selection date. Add only confirmed new presentations, awards, or achievements. Keep newest first. |
| `content/awards.toml` | Modify | Describe the fellowship as completed; add confirmed recent awards and recognitions in existing card format and reverse chronological order. |
| `content/publications.bib` | Modify | Update the existing renewable-premiums manuscript to its published record; add the PAR article; verify all published records and remaining manuscript metadata. Use explicit statuses and verified dates. |
| `content/cv.md` | Modify | Add fellowship professional experience, verified publication citations, and confirmed recent presentations/awards/service updates. Review existing quantitative claims and synchronize chronology with the other pages. |
| `public/CV_Yufan.pdf` | Replace only when supplied or separately prepared | Publish a matching, current PDF under the existing URL. Prefer a user-supplied November CV; do not imply that the existing binary was refreshed by editing the online CV. |
| `content/about.toml` | Conditional | Keep existing section order and selected-publication limit. Adjust research-interest wording only if needed to reflect approved project descriptions. No new home section is required. |
| `content/publications.toml`, `content/cv.toml` | Expected unchanged | Existing configurations already support the proposed content. Change descriptions only if necessary for accuracy. |
| `public/papers/` | Optional | Add only approved publication preview assets if desired. Publication cards already support records without images. |
| `src/components/pages/CardPage.tsx` | Conditional, minimal | Only if visual/accessibility QA identifies a concrete need, such as correcting the project page's h1-to-h3 heading jump. Prefer a narrowly scoped solution; do not redesign shared cards. |
| `docs/deployment.md` | Optional documentation follow-up | Reconcile template instructions with the actual workflow if documentation cleanup is included in the later implementation. Not necessary to deliver the content refresh. |

Expected unchanged: application routing, content loaders, publication parser/types/components, navigation component, global CSS, Tailwind configuration, metadata plumbing, dependencies/lockfile, deployment workflow, and all archived files. Do not create `src/app/research-projects/page.tsx`, a new page type, or a second publication database.

## 4. Fellowship, news, awards, and CV content

### Completed Mirzayan Fellowship

Safe baseline wording based on the user's confirmation:

> Completed the Christine Mirzayan Science & Technology Policy Graduate Fellowship at the National Academies of Sciences, Engineering, and Medicine, August–November 2026.

Use this fact consistently in the biography, November news, Awards card, and CV experience entry. The June 2026 news item should remain a historical selection announcement; replace its bold “I will be in Washington…” sentence with a retrospective sentence giving the completed dates. The Awards card currently says “Selected for a 12-week…” and should be updated accordingly. Do not turn the June selection into a June completion.

The CV should identify the role as Christine Mirzayan Science & Technology Policy Graduate Fellow, name the institution, and show August–November 2026. Add one or two activity bullets only after receiving a public, approved description. Do not infer a host board, supervisor, committee work, report authorship, policy influence, recommendations, or internal deliverables. Washington, D.C. is already in the repository, but precise onsite dates and the “12-week” duration should be retained only if accurate for this appointment.

### News and awards

- Prepend a `2026-11` fellowship-completion entry. Add separate publication announcements using the verified online-publication months rather than the website refresh month.
- Preserve existing older announcements and their dates, including July 2026 travel support and the existing presentation and recognition records, except where verification establishes a correction.
- Request the missing August–November achievements list before adding new conference attendance, presentation titles, prizes, amounts, grants, or service roles. A conference program naming a coauthor does not establish that Yufan presented or attended.
- Keep the existing award card fields: title, awarding institution/event, date, public link where available, and concise description. Do not recast a media feature or fellowship as a competitive prize with an invented rank.
- News and card renderers preserve input order, so chronology must be maintained in the content files. For year-only awards, use known month-level information to order within the year; do not invent months.

### Online and downloadable CV

- Retain the current Markdown hierarchy and formatting. Add a Professional Experience section for the fellowship and a Publications section separated into published work and manuscripts under review, using the same citation facts as the bibliography.
- Retain Education, Research & Data Science Experience, Technical Skills, Selected Presentations, and Leadership & Service. Add a concise Awards & Honors section if needed to capture the confirmed recognitions. Use reverse chronological order within each section rather than globally mixing unlike entries.
- Research experiences are currently not fully reverse chronological. Reorder by most recent end date, with ongoing work first, after confirming date ranges. Do not silently extend research appointments into November.
- The CV currently includes a forecasting error percentage and data-center study details that may belong to unpublished work. It also contains renewable-premium figures that differ from the published article's public abstract. Review these passages against public sources and the user's disclosure preferences; replace unsupported results with methods-focused descriptions. Do not reproduce unpublished numerical performance or estimated effects on the new project page.
- The home news dates the ESWA publication to December 2025, while the bibliography says 2026. Reconcile first-online and issue dates before changing that historical announcement.
- The downloadable PDF and Markdown are independent sources; compare their final education, dates, experiences, publication statuses, presentations, and awards before release. The two PDFs in `public/` and `legacy-site/` have different sizes; the archived copy must not be substituted automatically. Their text was not extracted during this inspection.

## 5. Publication verification and update plan

### Energy Economics: update the existing record, not a duplicate

The publisher search record identifies **“An explainable machine learning analysis of retail renewable premiums”**, by **Yufan Ji; Noah Dormady; Abdollah Shafieezadeh; Kathryn Diana; Matthew Hoyt; Alberto J. Lamadrid L.; Samantha Fox**, DOI **10.1016/j.eneco.2026.109554**, article **109554**. It reports available online **August 19, 2026** and an in-press journal pre-proof snapshot. Direct retrieval returned HTTP 403, so final issue assignment remains to be checked. [Elsevier article record](https://www.sciencedirect.com/science/article/pii/S0140988326004342)

Proposed changes to `ji2026renewable`:

- Preserve the citation key to avoid breaking future references, even if verified dates differ from a key's year.
- Replace the provisional title and `and others` with the publisher's full title and complete author sequence above. Omit the publisher's footnote symbol from the title.
- Set `status = {published}`, `journal = {Energy Economics}`, and verified year/month, DOI, URL, and article/issue metadata where supported.
- Add `selected = {true}` to feature it on the home page. Use a brief methods-focused description of matched retail offers and explainable modeling; omit numerical findings unless deliberately included from the final public paper.
- Recheck the current publisher citation export/DOI metadata before freezing the date and volume. Secondary profiles show other dates; those do not override the publisher. Do not infer an October volume or September first-online date without confirmation.

### Public Administration Review: add a new published record

The publisher identifies **“Public Management of Deregulated Systems: Challenges and Opportunities in the Public Management of Retail Energy Markets”**, by **Noah Dormady; Jenya Kahn-Lang; Yiseon Choi; Yufan Ji; Samantha Fox; Alberto Lamadrid; Matthew Hoyt**, DOI **10.1111/puar.70210**, first published **September 29, 2026**, in Early View. [Wiley article record](https://onlinelibrary.wiley.com/doi/10.1111/puar.70210)

- Add a unique stable citation key, such as `dormady2026publicmanagement`, with `status = {published}`, the full verified title/author list, journal, year `2026`, month `sep`, DOI and publisher URL, and `selected = {true}`.
- Summarize the paper as research on public administration and oversight of deregulated electricity markets, consumer equity, and efficiency. Avoid adding claims about Yufan's individual contribution without confirmation.
- Use Early View metadata rather than inventing an issue number. Recheck final volume, issue, and pagination at implementation time.

### Existing publications and manuscripts

| Record | Inspection finding | Planned action |
| --- | --- | --- |
| `ji2026uncertainty` | Publisher search record lists Yufan Ji and Abdollah Shafieezadeh; ESWA volume 303, article 130578, dated March 25, 2026, DOI `10.1016/j.eswa.2025.130578`. News currently says December 2025. | Verify first-online versus issue dates; retain legitimate earlier news if supported. Add missing citation metadata and explicit published status. [Elsevier record](https://www.sciencedirect.com/science/article/pii/S0957417425041934) |
| `dormady2025electricity` | Repository uses year 2025; Wiley reports first published December 9, 2024. | Resolve the citation-year/issue-year distinction using publisher citation export and DOI metadata; retain the citation key and complete eight-author sequence. Do not substitute a profile's date. [Wiley record](https://onlinelibrary.wiley.com/doi/full/10.1002/jci3.12031) |
| `ji2026forecasting` | Explicitly under review; no DOI supplied. | Keep under review unless the user or a publisher supplies a status update. Confirm exact approved title and full authors; avoid exposing results or the submission venue without approval. |

For every record, cross-check title, full author order and spelling, publication status, online date versus issue date, year/month, DOI, publisher URL, volume/issue/pages or article number. Prefer publisher citation exports and DOI registry metadata; use ORCID or institutional records as corroboration. Record unresolved discrepancies rather than guessing. No event or publication dated after November 30, 2026 belongs in this refresh without being clearly labeled prospective.

Preserve the existing publication cards and group order. The current list already distinguishes Under Review from Published; no component rewrite is needed for the two status changes. Note that its Under Review group also includes submitted, in-preparation, and draft states, and accepted records currently enter Published. Do not introduce accepted-only entries into the Published group without addressing that distinction if such a case arises.

The parser reads year and month but does not populate `publishedDate`; the visible card shows journal and year. Use verified month values for existing sorting and keep exact dates in source notes/news where appropriate. Do not add an unused custom date field or alter the layout merely to show day-level dates.

With both new papers selected, the four-item home limit can accommodate all four published records. Retain `selected = {true}` for the two existing published papers and do not select under-review work. Confirm that the final ordering follows verified year/month values. Keep BibTeX as the canonical metadata source; project and CV citations must agree with it.

## 6. Research Projects page

### Route and visual structure

Add **Research Projects** between Publications and Awards, preserving all existing routes. Use `/research-projects/` as the exported route and `research-projects` as both the navigation target and content filename stem. The existing static-parameter generator will discover it through navigation.

Use `content/research-projects.toml` with this existing schema:

```toml
type = "card"
title = "Research Projects"
description = "[Approved short introduction connecting causal methods, energy markets, and infrastructure.]"

[[items]]
title = "Uncertainty-Aware Causal Machine Learning"
subtitle = "[Verified project status or research context]"
content = """
**Research overview:** [Approved overview.]

**Methodological contributions:** [Published contribution or approved methods description.]

**Practical implications:** [Supported application or intended use.]

**Relevant publications:** [Verified citation](https://doi.org/verified-doi)
"""
tags = ["Causal inference", "Uncertainty quantification"]
```

This is a schema illustration only; bracketed placeholders and the example DOI must never reach the website. Repeat `[[items]]` for all six areas in the requested order. Omit optional dates, subtitles, or tags when they are not supported.

Reuse `DynamicPageClient` and `CardPage`: a serif page heading and short introduction, followed by a single column of six rounded cards using existing borders, shadows, spacing, accent links, animations, and dark theme. Use four bold paragraph labels per card because the renderer already styles Markdown paragraphs and strong text. Target roughly 120–180 words per project, adjusted to the amount of verified information. No filters, tabs, custom graphics, new hero section, new font, or additional client state is needed.

Use inline publication links in the card content; omit the optional whole-card title link because each project may have several references. The current renderer opens Markdown links in a new tab; use verified external DOI/publisher links and check their accessible labels. Do not promise project anchors or publication anchors that the existing renderers do not generate. Where no publication is available, use an accurate approved status sentence instead of a dummy link or fabricated citation.

### Content outline and evidence boundaries

| Requested project | Research overview | Methodological contributions to describe | Practical implications | Relevant publications / missing inputs |
| --- | --- | --- | --- | --- |
| **Uncertainty-Aware Causal Machine Learning** | Treatment decisions when individual effects are heterogeneous and uncertain. | Explain the published causal-forest approach to joint accuracy and uncertainty optimization and decision rules at a high level. | More reliable treatment allocation under uncertainty; limit claims to the published evidence. | ESWA paper, DOI `10.1016/j.eswa.2025.130578`. Confirm the preferred description of individual research contributions. |
| **Dynamic Causal Discovery** | A user-requested area; the active content does not establish its specific research question. | Request an approved account of temporal structure learning, assumptions, and how this differs from forecasting. Do not assign a named algorithm, dataset, or novelty claim. | Describe intended applications only after receiving the project brief; do not assert causal identification or validated performance. | No matching bibliography entry. Need scope, status, public abstract, and any public paper/preprint links. |
| **Causal Graph-Informed Electricity Price Forecasting** | Interpretable forecasting of retail electricity prices using causal structure. | Existing content supports a causal graph-informed temporal convolutional model and market/contract covariates; use only approved, non-confidential methods detail. | Potential support for market analysis and interpretable forecasts; avoid unverified superiority claims. | Existing `ji2026forecasting` manuscript, explicitly under review. Need approved title/authors/status and any public preprint; omit the CV's error percentage unless already public and approved. |
| **AI Data Centers and Power Grid Resilience** | Investigate relationships between data-center infrastructure and resilience during severe weather. | CV mentions panel construction and difference-in-differences/event-study methods. Confirm these are appropriate to describe publicly; omit detailed sample construction if restricted. | Frame as assessing resilience and planning questions, without claiming that data centers improve or worsen outages. | No matching bibliography entry. Need public project summary, current status, and any approved publication link; no effects, coefficients, or confidential fellowship connections. |
| **Electricity Markets and Consumer Welfare** | Retail choice, pricing, market efficiency, consumer protection, and public oversight. | Distinguish the empirical retail-offer analysis from the public-management synthesis; include renewable-premium methods only where relevant. | Evidence to inform retail market design and public administration, within the papers' actual scope. | JCIP and PAR papers; Energy Economics paper may be cross-referenced. Keep citations consistent with section 5. |
| **Solar Energy Adoption and Sustainability** | User-requested solar adoption and sustainability area; an existing Sustainability Institute grant supports sustainability research but does not establish detailed project findings. | Request confirmed adoption/equity questions, data, methods, collaborators, and grant-to-project connection. Do not assume a causal method or conflate residential solar adoption with renewable retail tariffs. | Describe intended sustainability and equity applications after confirmation; no adoption effects or findings without a public source. | No dedicated solar publication in the bibliography. Need an approved public project/grant description and any relevant public outputs. |

Published methodological contributions may be stated as completed work. Ongoing projects must distinguish current methods, planned methods, and intended implications. If details for a requested area remain unavailable, retain the area in the implementation draft with an accurate minimal scope description; do not publish placeholders or invented contributions just to fill four labels.

## 7. Materials needed from the user

These are implementation inputs; the planning task does not require waiting for them.

| Material | Why it is needed | Safe treatment if unavailable |
| --- | --- | --- |
| Public fellowship role summary; host unit only if publishable; approved activity bullets; any accurate duration clarification | Adds meaningful professional experience without disclosing internal work. | Publish only the confirmed fellowship title, institution, completion, and month range. |
| Current CV PDF, ideally with editable source or an authoritative changes list | Keeps `/cv/` and `/CV_Yufan.pdf` synchronized. | Mark the PDF replacement as pending; do not present the old download as current. Resolve this before claiming a complete CV refresh. |
| August–November 2026 presentations, awards, grants, appointments, service, and other achievements, with dates, titles, venues, presenter role, amounts, and public links | Repository news stops at July; new events cannot be inferred from calendar dates. | Add no unverified achievements; preserve existing accurate history. |
| Publisher citation exports or final article links, if available; confirmation of preferred online/issue-date convention | Resolves issue assignments and conflicting years/dates for existing articles. | Use verified public metadata only and leave uncertain optional fields absent. |
| Current title, full authors, status, and public link for the forecasting manuscript | Avoids stale or overdisclosed manuscript information. | Keep existing under-review status and a restrained approved description. |
| Brief public summaries for all six projects, especially dynamic discovery and solar adoption; current/finished status and public related outputs | Enables the four requested project content elements without invented methods or findings. | Use only supported scope, omit unsupported specifics, and resolve missing substantive content before declaring the page complete. |
| Confirmation that current CV methods/sample descriptions may remain public; preferred treatment of unpublished numerical results | Existing public website content alone does not establish that further dissemination is intended. | Use high-level methods and intended applications; omit unpublished results from new copy and propose removing unsupported figures from the CV. |
| Any changes to degree timeline, title, affiliation, service dates, contact details, or research dates | Prevents unsupported changes to “Present” roles and existing credentials. | Preserve verified existing facts; do not infer graduation, promotions, or new affiliations. |

## 8. Later implementation sequence

1. Recheck branch and working-tree status; preserve unrelated work. Stay on `website-refresh-2026-11`.
2. Gather the missing public descriptions and achievement updates. Resolve bibliographic discrepancies with primary sources and record the selected date convention.
3. Update bibliography records first so publication announcements, project references, and CV citations use the same facts.
4. Update fellowship wording, news, awards, biography, and CV in the current schemas. Preserve historical event dates and confirm ordering explicitly.
5. Add the six-card project content file and its navigation entry. Use existing renderers without adding dependencies or new route logic.
6. Replace the CV PDF when the matching artifact is ready. Use optional publication images only if provided and cleared for public use.
7. Run the validation below, review the complete diff and preview, and resolve all placeholders or unsupported claims.
8. Stop with local changes ready for review. Committing, pushing, opening a PR, merging, and deployment require a later instruction; none is part of this planning task.

## 9. Testing and deployment validation

### Planning-pass verification completed

- Inspected tracked repository structure, content, page configuration/types, content loaders, routing, shared layouts/renderers, publication parsing/grouping, styles, package scripts, and deployment workflow.
- Confirmed the requested branch was already checked out and the starting tree was clean.
- Retrieved public publisher evidence for the two requested articles and date checks for the existing published papers. Search-index snapshots can lag final issue metadata; limitations are called out above.
- Node and npm were not available on this PowerShell session's PATH; no dependency installation, application build, browser preview, or runtime tests were performed. The PDFs were identified but not text-extracted or visually reviewed. Live Pages settings and production appearance were not checked.

### Build and content checks for implementation

1. Use Node 22 in a suitable local environment or existing CI. Run `npm ci` with the checked-in lockfile, then `npm run build`. Do not update package versions or regenerate the lockfile as part of routine setup.
2. Confirm the build exports `/`, `/publications/`, `/research-projects/`, `/awards/`, and `/cv/`, including `out/research-projects/index.html`, expected metadata, `_next` assets, and `out/CV_Yufan.pdf` when a PDF is supplied.
3. Inspect build output for TOML parse failures, missing source files, missing routes, and BibTeX warnings. The content reader can return null/empty content after an error, so a successful command alone is insufficient; inspect the generated pages.
4. Confirm unique BibTeX keys, all authors in correct order, correctly highlighted Yufan Ji, explicit statuses, valid year/month sorting, resolving DOI links, and no duplicate renewable-premiums record. Test copied BibTeX for both new published records.
5. Confirm renewable premiums and PAR appear under Published; forecasting remains Under Review unless verified otherwise. Preserve the existing two-group presentation, search, filters, optional preview images, and abstract/BibTeX interactions.
6. Confirm four selected published records appear on the home page and respect the configured limit; verify that no under-review record appears there as a published paper.
7. Check news, award cards, CV, and project citations for consistent dates/statuses; search active content for future fellowship language, placeholder text, `and others`, dummy links, and unsupported results. Archived matches should be identified as archival rather than edited automatically.
8. Verify the PDF is the intended November artifact, readable, and aligned with the online CV. Check all six project cards contain approved overviews, methods/contributions, practical implications, and relevant publication links or an accurate no-publication status.
9. Review UTF-8 punctuation, ampersands, apostrophes, BibTeX braces, and TOML multiline-string quoting. Preserve existing formatting outside the necessary edits.

Do not add a test framework for these content changes. If linting or focused type checks are needed because code changes become necessary, inspect the existing ESLint configuration and toolchain first; keep unrelated baseline issues separate from this refresh.

### Visual and functional validation

- Capture baseline previews of the unchanged site before implementation when Node/browser tooling is available, then compare the updated pages at matching viewport sizes and themes. The checked-in `screenshot.png` alone is not proof of the current rendering.
- Preview the actual `out/` directory with an available static server. Check direct URL loads, refreshes, trailing slashes, internal navigation, PDF download, images, metadata, and the missing-route page.
- Compare desktop, tablet, and narrow mobile widths (for example 1440, 1024, 768, and 375 pixels) in light and dark themes. Preserve typography, colors, portrait, page width, footer, card spacing, and existing home section order. Assess the added navigation label for wrapping near the desktop breakpoint.
- Test the mobile menu, active navigation indicator, keyboard navigation and visible focus, theme persistence, publication filters/search, expansion/collapse, and citation copying. Confirm English remains fixed and no language switcher is inadvertently enabled.
- Check long publication titles, full author lists, and project prose for overflow or clipping. Check heading order and accessible link names; address only concrete regressions with minimal shared-component changes.
- Check new external links against the actual intended articles. A publisher anti-bot response should be distinguished from a malformed DOI; do not invent replacement links.

### Deployment checks for a separately authorized release

- Keep the existing GitHub Pages/static-export architecture. Before release, read the current remote Pages source setting, custom domain if any, and the latest successful Actions deployment; these are not established by local configuration alone.
- If later authorized to push and open a PR, use the refresh branch and confirm the PR build succeeds without deploying. Do not modify workflow conditions to publish branch previews.
- A merge/push to `main` can deploy automatically. Treat that as the release action, not a harmless content-save step. Do not merge, push to `main`, or manually dispatch its deployment without later authorization.
- After an authorized release, confirm the Actions build and Pages deployment succeed and the deployed commit is the intended reviewed version. Check the workflow-reported URL rather than assuming a custom domain or production URL.
- Smoke-test all five routes and direct refreshes on production, the fellowship wording, both publication updates, project cards, current CV PDF, images, theme/menu behavior, and footer date. Check caching if stale content appears.
- If rollback is necessary, use the last known-good reviewed source/artifact through the established GitHub Pages process; do not force-push or change hosting architecture. Any rollback publication must follow the release authorization in effect.

## 10. Acceptance criteria

- The completed fellowship is represented consistently across active biography, news, awards, and CV without confidential details.
- Both requested papers have complete source-verified citations and appear as published; manuscripts remain clearly distinguished and no results are fabricated or disclosed from unpublished work.
- New achievements are supported by user-confirmed details or reliable public evidence; chronology and existing formatting are preserved.
- All six research areas have substantive, approved descriptions using the requested four content elements and existing card styling.
- The dedicated project route is reachable from both desktop and mobile navigation; existing routes, design, architecture, and functionality remain intact.
- Online CV and downloadable PDF agree, or any outstanding PDF dependency is explicitly unresolved rather than represented as complete.
- No unnecessary dependency, infrastructure change, or archive modification is introduced. Validation passes before any separately authorized release.
- For the current planning task, the only new working-tree file is `WEBSITE_UPDATE_PLAN.md`, with no commit, push, merge, or deployment.
