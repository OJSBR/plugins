# OJSBR Plugins

Open-source plugins for **PKP** software — **OJS** (Open Journal Systems) and **OMP** (Open
Monograph Press) — developed and maintained by **[OJSBR](https://ojsbr.com.br)**.

Everything here is released under the **GNU GPL v3**, so the whole PKP community can use,
adapt and contribute. Each plugin lives in its own repository, with one branch per supported
PKP version (`stable-3_5_0`, `stable-3_4_0`, …) and installable packages under **Releases**.

## Catalog

The **Applications** column says which PKP applications each plugin runs on. The
sections below group them by the application they were written for; a plugin that also
runs elsewhere says so in that column.


### OJS (Open Journal Systems)

| Plugin | Applications | Type | What it does | PKP versions |
|--------|--------------|------|--------------|--------------|
| [viewcounter](https://github.com/OJSBR/viewcounter) | OJS | generic | Shows each article's abstract views and downloads on summaries and article pages | 3.4 · 3.5 |
| [mostRead](https://github.com/OJSBR/mostRead) | OJS · OMP | block | Sidebar block with the most-read articles or books of a time window | 3.4 · 3.5 |
| [whatsAppContributor](https://github.com/OJSBR/whatsAppContributor) | OJS | generic | Adds a Phone/WhatsApp (E.164) field to the contributor form and, optionally, to user registration; carries the submitter's phone to their authorship | 3.4 · 3.5 |
| [reviewerLattes](https://github.com/OJSBR/reviewerLattes) | OJS | generic | Asks people who sign up as reviewers (registration form, registration through ORCID, profile roles) for the link to their Lattes CV (CNPq, Brazil), validated and stored as the account URL; each journal decides who must give it and may keep students from reviewing | 3.5 |
| [visitorMap](https://github.com/OJSBR/visitorMap) | OJS · OMP | block | Sidebar block with a world map of where the accesses to the journal or press come from, built from the platform's own usage statistics — no third-party tracking | 3.5 |
| [ojsbrTestBanner](https://github.com/OJSBR/ojsbrTestBanner) | OJS | generic | Site-wide fixed red band on every page of a test or staging installation (site, journals and back end), with a message set per language by the site administrator; galley viewers are left alone | 3.5 |
| [doiInSummary](https://github.com/OJSBR/doiInSummary) | OJS · OPS · OMP | generic | Shows the DOI of each article, preprint or book in the lists readers browse: issue tables of contents, lists of preprints, the catalogue, home pages and search results | 3.4 (OJS) · 3.5 |
| [customMetadata](https://github.com/OJSBR/customMetadata) | OJS · OMP | generic | Configurable extra metadata fields on the publication Metadata tab, each one editable by the authors too or by the editors only | 3.4 (OMP) · 3.5 |
| [ojsbrFilenameRename](https://github.com/OJSBR/ojsbrFilenameRename) | OJS · OMP | generic | Delivers submission files under a neutral, standardized name on download, translated into the language of the reader or of the journal (38 languages), or as numbers only | 3.4 · 3.5 |
| [orcidManualEntry](https://github.com/OJSBR/orcidManualEntry) | OJS · OMP | generic | Restores a manual ORCID field (contributor form, user registration and profile) when ORCID OAuth is not configured, or next to it if the journal allows its editors (authenticated ORCID stays recommended) | 3.5 |
| [requiredAuthorMetadata](https://github.com/OJSBR/requiredAuthorMetadata) | OJS · OMP | generic | Lets the journal require the family name, the affiliation and the biography of every contributor of a submission, each one on its own, and refuse to complete the submission while any of them is missing; journal managers and section editors can be exempt | 3.5 |
| [quickSubmitAuthorDefaults](https://github.com/OJSBR/quickSubmitAuthorDefaults) | OJS | generic | Opens the contributor form of Quick Submit already filled in with the technical support email and the country of the journal and with the Author role, so the editor only types the name; each value can be switched off, the address and the role can be chosen, and every field stays editable | 3.5 |
| [ojsbrReviewerMagicLink](https://github.com/OJSBR/ojsbrReviewerMagicLink) | OJS | generic | Keeps the one-click reviewer link valid for 30 days (configurable) with unlimited clicks, also after reminders; mail scanner HEAD requests (Microsoft Safe Links) have no effect, and an unusable link leads to the login form instead of a 404; only people who are just reviewers enter without a password | 3.5 |
| [reviewerRecommendationManager](https://github.com/OJSBR/reviewerRecommendationManager) | OJS | generic | Rename (multilingual), reorder and disable reviewer recommendations without patching core, preserving review history | 3.4 · 3.5 |
| [blindReviewGuard](https://github.com/OJSBR/blindReviewGuard) | OJS | generic | Checks the files a reviewer is about to receive for anything that identifies the authors (document properties, tracked changes, comments, text, file name) and can remove the identifying metadata | 3.5 |
| [multipleReviewers](https://github.com/OJSBR/multipleReviewers) | OJS | generic | Adds "Add multiple reviewers" next to "Add reviewer" in the review stage: select several reviewers and send each of them the review request in one go, with the same message, dates and review type, through the core form (up to 30 at once) | 3.5 |
| [submissionNewTab](https://github.com/OJSBR/submissionNewTab) | OJS · OMP | generic | Opens the submissions of the dashboard lists in new browser tabs, as up to 3.4: the submission ID becomes a link, a new tab icon appears next to "View", and Ctrl/Cmd or middle click on "View" opens a new tab; a plain click keeps opening the side panel | 3.5 |
| [quickFileUpload](https://github.com/OJSBR/quickFileUpload) | OJS · OMP | generic | Uploads a file in the upload window of the workflow in one step: the Continue, Continue and Complete of the wizard are pressed by themselves, stopping whenever there is something to decide, with a box to keep the steps; a new galley comes with the language of the article selected | 3.5 |
| [coauthorAlert](https://github.com/OJSBR/coauthorAlert) | OJS | generic | Warns authors of supervised work, on the contributors and review steps of the submission wizard, to add their supervisor as a co-author while the author list can still change (and so the supervisor is never invited to review the work), with a live single-author indicator and an acknowledgement required before submitting; every text configurable per language | 3.5 |
| [coAuthorParticipants](https://github.com/OJSBR/coAuthorParticipants) | OJS | generic | Turns the co-authors listed in a submission's contributors into users taking part in its editorial workflow as authors: finds the account by email or creates it, enrols it in the author group, assigns it to the submission and sends an individual email; automatic on new submissions and contributors added later, plus a command line backfill for submissions still in the workflow | 3.5 |
| [staticEditorialTeam](https://github.com/OJSBR/staticEditorialTeam) | OJS · OMP | generic | **Discontinued:** not needed from OJS/OMP 3.5.0-6 onward, which has a native option ([pkp/pkp-lib#13370](https://github.com/pkp/pkp-lib/issues/13370)). Brings back the static Editorial Team page: shows the free-text setting of the journal or press instead of the dynamic masthead listing introduced in 3.5 | 3.5.0-0 to 3.5.0-5 |
| [classicUserEditor](https://github.com/OJSBR/classicUserEditor) | OJS · OMP | generic | Restores direct editing of users (given name, family name, email and roles) for managers and administrators, alongside the 3.5 invitation manager | 3.5 |
| [ojsbrUserRoleFilter](https://github.com/OJSBR/ojsbrUserRoleFilter) | OJS · OMP | generic | Brings the role filter back to the Users & Roles screen, filtering by user group on the server | 3.5 |
| [authorContributorEditor](https://github.com/OJSBR/authorContributorEditor) | OJS | generic | Gives authors back the editing of the contributor list of their own submissions when their user group is allowed to edit submission metadata, as in 3.3/3.4 | 3.5 |
| [reviewerDirectory](https://github.com/OJSBR/reviewerDirectory) | OJS · OMP | generic | Reviewer directory for editors: tiles for the groups of the pool, indices of the journal, one situation per reviewer that adds up, advanced filters, chosen columns, CSV or XLSX export, and the roster (nominata) of a period or issue with its text ready to publish; the numbers OJS shows when choosing a reviewer come from the same core query | 3.5 |
| [ojsbrSubmissionQueueReport](https://github.com/OJSBR/ojsbrSubmissionQueueReport) | OJS | generic | Submission report for editors: the dashboard lists with the same numbers as its side menu, a main situation per submission that adds up, the filters of the dashboard, the assigned editors and the reviewers of the current round with their deadlines, the last decision, and a CSV or XLSX export of what is filtered | 3.5 |
| [ojsbrMcp](https://github.com/OJSBR/ojsbrMcp) | OJS | generic | An MCP (Model Context Protocol) server inside OJS, so AI agents (Codex, Claude Code, Cursor, Gemini CLI, Claude Desktop…) do an editor's and a manager's work through 108 tools: dashboard lists, submissions, decisions, reviewers, discussions, metadata, files, issues and publishing, DOI deposits, people, journal settings and payments, and the other OJSBR plugins installed (queue report, reviewer directory, search, blind review check, newsletter, service orders...); one credential per agent with its own journals and tools, always within what the bound account may do now, changes confirmed after a preview, and an audit log of every call without tokens or content | 3.5 |
| [controlledVocabSplitter](https://github.com/OJSBR/controlledVocabSplitter) | OJS · OMP | generic | Splits keywords, subjects, disciplines and supporting agencies pasted as a single line into separate terms whenever a publication is saved or imported (semicolon, comma or period; keeps legal references and species initials whole) | 3.5 |
| [crossrefConference](https://github.com/OJSBR/crossrefConference) | OJS | generic | Deposits DOIs with Crossref as conference proceedings (`<conference>`/`<conference_paper>`) instead of journal records, as a DOI registration agency: event name, edition number, dates and location, and the proceedings DOI the papers hang off | 3.5 |
| [articleMetricsBadges](https://github.com/OJSBR/articleMetricsBadges) | OJS | generic | Article-level metric badges from PlumX, Dimensions and Altmetric, each provider and each position (article page, sidebar block) switchable on its own; renders only on articles with a DOI, every provider disabled by default with its terms of use documented | 3.3 · 3.4 · 3.5 |
| [epubJsViewer](https://github.com/OJSBR/epubJsViewer) | OJS · OPS · OMP | generic | Embedded EPUB galley reader with zoom, table of contents and reading modes, powered by epub.js; continues the `epubViewer` by Lepidus Tecnologia, discontinued in 2025 when its Bibi reading engine stopped being maintained, and never released for 3.5 | 3.5 |
| [ojsbrWebhook](https://github.com/OJSBR/ojsbrWebhook) | OJS | generic | Sends HTTP webhooks when submissions are created and articles published | 3.4 |
| [ojsbrServices](https://github.com/OJSBR/ojsbrServices) | OJS | generic | Creates and follows OJSBR service orders (JATS XML markup) from the journal, against the OJSBR connector | 3.3 · 3.4 · 3.5 |
| [accessibility](https://github.com/OJSBR/accessibility) | OJS · OMP | block | Sidebar accessibility controls for readers: zoom in/out, high-contrast toggle and reset (preferences persist across pages) | 3.3 · 3.4 · 3.5 |
| [languageToggleByFlag](https://github.com/OJSBR/languageToggleByFlag) | OJS · OPS · OMP | block | Sidebar language switcher with country flags (also works on OMP/OPS); adapted for 3.5 by OJSBR, original by Lepidus Tecnologia | 3.5 |
| [vlibras](https://github.com/OJSBR/vlibras) | OJS · OMP | block | Embeds the VLibras widget (the Brazilian government's Portuguese→Libras sign-language translator) with its floating avatar | 3.3 · 3.4 · 3.5 |
| [keywordCloudClassicBeautiful](https://github.com/OJSBR/keywordCloudClassicBeautiful) | OJS · OMP | block | Packed sidebar keyword cloud sized and coloured by frequency (the classic behaviour restored); self-contained, no CDN; original keywordCloud by PKP/SFU, maintained by Lepidus Tecnologia | 3.4 · 3.5 |
| [recommendByAuthor](https://github.com/OJSBR/recommendByAuthor) | OJS | generic | Original recommendByAuthor by PKP/SFU, rewritten by OJSBR: the "articles by the same author" list is materialised by a scheduled task and read from a table, instead of scanning author_settings once per author on every article view (11.9 s → 16.6 ms on a journal of 4,823 articles); matches on a normalised name or ORCID, so it also finds articles the original misses | 3.3 · 3.5 |
| [recommendBySimilarity](https://github.com/OJSBR/recommendBySimilarity) | OJS | generic | Original recommendBySimilarity by PKP/SFU, rewritten by OJSBR: the "similar articles" list is materialised by a scheduled task and read from a table, instead of running a ranked search-index query with correlated subqueries on every article view; same terms and same ordering as the core | 3.3 · 3.5 |
| [citations](https://github.com/OJSBR/citations) | OJS | generic | Citation counts and the list of citing works from Crossref Cited-by, Scopus, Europe PMC and Google Scholar on the article page — OJS 3.5 fork of `RBoelter/citations`, the original plugin by Ronny Bölter, which stops at 3.4 | 3.5 |
| [pln](https://github.com/OJSBR/pln) | OJS | generic | PKP Preservation Network (PLN / PKP PN) — unofficial OJS 3.5 build (based on pkp/pln#117); superseded by the official release 4.0.0.0 in PKP's Plugin Gallery, no further builds | 3.5 |
| [shariff](https://github.com/OJSBR/shariff) | OJS | generic | Privacy-friendly social media share buttons (Shariff) — unofficial OJS/OMP 3.5 build of ojsde/shariff with the Portuguese fixes of ojsde/shariff#54, the backend-URL fix of ojsde/shariff#55–57 and a fix for journals without services, maintained until the official release | 3.5 |

### OMP (Open Monograph Press)

| Plugin | Applications | Type | What it does | PKP versions |
|--------|--------------|------|--------------|--------------|
| [crossref](https://github.com/OJSBR/crossref) | OMP | generic | Crossref DOI registration/export for monographs and chapters (fills a gap OMP core lacks) | 3.4 · 3.5 |
| [assignEditorGeneral](https://github.com/OJSBR/assignEditorGeneral) | OMP | generic | Automatically assigns all active General Editors to each new submission | 3.5 |
| [quickSubmitOmp](https://github.com/OJSBR/quickSubmitOmp) | OMP | generic | Quick submission of a whole book on one page — chapters with their PDF and final formats, approved, open and published at once; in edited volumes the book metadata (Google Scholar, Dublin Core, OAI, ONIX) names the volume editors only | 3.5 |
| [requiredMultilingualMetadata](https://github.com/OJSBR/requiredMultilingualMetadata) | OJS · OMP | generic | Require the title, abstract and keywords in languages beyond the submission language | 3.5 |
| [audioPlayer](https://github.com/OJSBR/audioPlayer) | OMP | generic | Turns a book's audio files into a listenable audiobook: play button per file, player bar with in-track seeking, continuous playback, adjustable speed and resume where the listener stopped; serves the file itself with full HTTP Range support, because the core answers `Accept-Ranges: none` | 3.5 |
| [pdfFlipbook](https://github.com/OJSBR/pdfFlipbook) | OMP | generic | Page-turning (flipbook) reading mode for PDF monographs, beside the native PDF viewer and never replacing it — the flipbook paints to canvas, so it has no text selection or screen-reader access. A press may put the button in place of the PDF link, with or without the PDF label. StPageFlip + PDF.js, vendored | 3.5 |

## Installing a plugin

1. Open the plugin's repository and go to **Releases**; download the `.tar.gz` matching your
   OJS/OMP version.
2. In your site: **Settings → Website → Plugins → Upload A New Plugin**, upload the package,
   then enable the plugin.
3. Alternatively, clone the branch matching your version straight into `plugins/generic/`
   (or `plugins/blocks/` for block plugins).

Each repository's README has full installation, configuration and credits.

## Downloads

Direct installable packages (`.tar.gz`). Pick the one matching your OJS/OMP version and
upload it via **Settings → Website → Plugins → Upload A New Plugin**.

The first number of an OJSBR version names the application line: **5**.x.x.x for OJS/OMP 3.5,
**4**.x.x.x for 3.4 and **3**.x.x.x for OJS 3.3, so an installation that upgrades OJS/OMP is always
offered the newer line. Builds of other authors' plugins keep their own numbers.

| Plugin | Software | OJS/OMP 3.5 | OJS/OMP 3.4 | OJS 3.3 |
|--------|----------|-------------|-------------|---------|
| blindReviewGuard | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/blindReviewGuard/releases/download/5.0.0.0/blindReviewGuard-5.0.0.0.tar.gz) | — | — |
| multipleReviewers | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/multipleReviewers/releases/download/5.0.0.0/multipleReviewers-5.0.0.0.tar.gz) | — | — |
| submissionNewTab | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/submissionNewTab/releases/download/5.0.0.0/submissionNewTab-5.0.0.0.tar.gz) | — | — |
| quickFileUpload | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/quickFileUpload/releases/download/5.0.0.0/quickFileUpload-5.0.0.0.tar.gz) | — | — |
| coauthorAlert | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/coauthorAlert/releases/download/5.0.0.0/coauthorAlert-5.0.0.0.tar.gz) | — | — |
| coAuthorParticipants | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/coAuthorParticipants/releases/download/5.0.0.0/coAuthorParticipants-5.0.0.0.tar.gz) | — | — |
| viewcounter | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/viewcounter/releases/download/5.0.0.0/viewcounter-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/viewcounter/releases/download/4.0.0.0/viewcounter-4.0.0.0.tar.gz) | — |
| mostRead | OJS · OMP | [⬇ 3.5.0.7](https://github.com/OJSBR/mostRead/releases/download/3.5.0.7/mostRead-3.5.0.7.tar.gz) | [⬇ 3.4.0.4](https://github.com/OJSBR/mostRead/releases/download/3.4.0.4/mostRead-3.4.0.4.tar.gz) | — |
| whatsAppContributor | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/whatsAppContributor/releases/download/5.0.0.0/whatsAppContributor-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/whatsAppContributor/releases/download/4.0.0.0/whatsAppContributor-4.0.0.0.tar.gz) | — |
| reviewerLattes | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/reviewerLattes/releases/download/5.0.0.0/reviewerLattes-5.0.0.0.tar.gz) | — | — |
| visitorMap | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/visitorMap/releases/download/5.0.0.0/visitorMap-5.0.0.0.tar.gz) | — | — |
| ojsbrTestBanner | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/ojsbrTestBanner/releases/download/5.0.0.0/ojsbrTestBanner-5.0.0.0.tar.gz) | — | — |
| doiInSummary | OJS · OPS · OMP | [⬇ 3.5.1.0](https://github.com/OJSBR/doiInSummary/releases/download/3.5.1.0/doiInSummary-3.5.1.0.tar.gz) | [⬇ 3.4.0.4](https://github.com/OJSBR/doiInSummary/releases/download/3.4.0.4/doiInSummary-3.4.0.4.tar.gz) | — |
| ojsbrFilenameRename | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/ojsbrFilenameRename/releases/download/5.0.0.0/ojsbrFilenameRename-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/ojsbrFilenameRename/releases/download/4.0.0.0/ojsbrFilenameRename-4.0.0.0.tar.gz) | — |
| orcidManualEntry | OJS · OMP | [⬇ 5.1.0.0](https://github.com/OJSBR/orcidManualEntry/releases/download/5.1.0.0/orcidManualEntry-5.1.0.0.tar.gz) | — | — |
| requiredAuthorMetadata | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/requiredAuthorMetadata/releases/download/5.0.0.0/requiredAuthorMetadata-5.0.0.0.tar.gz) | — | — |
| quickSubmitAuthorDefaults | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/quickSubmitAuthorDefaults/releases/download/5.0.0.0/quickSubmitAuthorDefaults-5.0.0.0.tar.gz) | — | — |
| ojsbrReviewerMagicLink | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/ojsbrReviewerMagicLink/releases/download/5.0.0.0/ojsbrReviewerMagicLink-5.0.0.0.tar.gz) | — | — |
| reviewerRecommendationManager | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/reviewerRecommendationManager/releases/download/5.0.0.0/reviewerRecommendationManager-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/reviewerRecommendationManager/releases/download/4.0.0.0/reviewerRecommendationManager-4.0.0.0.tar.gz) | — |
| accessibility | OJS | [⬇ 5.0.0.2](https://github.com/OJSBR/accessibility/releases/download/5.0.0.2/accessibility-5.0.0.2.tar.gz) | [⬇ 4.0.0.2](https://github.com/OJSBR/accessibility/releases/download/4.0.0.2/accessibility-4.0.0.2.tar.gz) | [⬇ 3.0.0.2](https://github.com/OJSBR/accessibility/releases/download/3.0.0.2/accessibility-3.0.0.2.tar.gz) |
| vlibras | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/vlibras/releases/download/5.0.0.0/vlibras-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/vlibras/releases/download/4.0.0.0/vlibras-4.0.0.0.tar.gz) | [⬇ 3.0.0.0](https://github.com/OJSBR/vlibras/releases/download/3.0.0.0/vlibras-3.0.0.0.tar.gz) |
| articleMetricsBadges | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/articleMetricsBadges/releases/download/5.0.0.0/articleMetricsBadges-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/articleMetricsBadges/releases/download/4.0.0.0/articleMetricsBadges-4.0.0.0.tar.gz) | [⬇ 3.0.0.0](https://github.com/OJSBR/articleMetricsBadges/releases/download/3.0.0.0/articleMetricsBadges-3.0.0.0.tar.gz) |
| recommendByAuthor | OJS | [⬇ 2.0.0.3](https://github.com/OJSBR/recommendByAuthor/releases/download/2.0.0.3/recommendByAuthor-2.0.0.3.tar.gz) | — | [⬇ 2.0.0.1](https://github.com/OJSBR/recommendByAuthor/releases/download/2.0.0.1-ojs3.3/recommendByAuthor-2.0.0.1-ojs3.3.tar.gz) |
| recommendBySimilarity | OJS | [⬇ 2.0.0.5](https://github.com/OJSBR/recommendBySimilarity/releases/download/2.0.0.5/recommendBySimilarity-2.0.0.5.tar.gz) | — | [⬇ 2.0.0.1](https://github.com/OJSBR/recommendBySimilarity/releases/download/2.0.0.1-ojs3.3/recommendBySimilarity-2.0.0.1-ojs3.3.tar.gz) |
| staticEditorialTeam | OJS · OMP | [⬇ 5.0.1.0](https://github.com/OJSBR/staticEditorialTeam/releases/download/5.0.1.0/staticEditorialTeam-5.0.1.0.tar.gz) | — | — |
| classicUserEditor | OJS · OMP | [⬇ 5.1.2.0](https://github.com/OJSBR/classicUserEditor/releases/download/5.1.2.0/classicUserEditor-5.1.2.0.tar.gz) | — | — |
| ojsbrUserRoleFilter | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/ojsbrUserRoleFilter/releases/download/5.0.0.0/ojsbrUserRoleFilter-5.0.0.0.tar.gz) | — | — |
| authorContributorEditor | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/authorContributorEditor/releases/download/5.0.0.0/authorContributorEditor-5.0.0.0.tar.gz) | — | — |
| reviewerDirectory | OJS · OMP | [⬇ 5.0.1.2](https://github.com/OJSBR/reviewerDirectory/releases/download/5.0.1.2/reviewerDirectory-5.0.1.2.tar.gz) | — | — |
| ojsbrSubmissionQueueReport | OJS | [⬇ 5.0.2.1](https://github.com/OJSBR/ojsbrSubmissionQueueReport/releases/download/5.0.2.1/ojsbrSubmissionQueueReport-5.0.2.1.tar.gz) | — | — |
| ojsbrMcp | OJS | [⬇ 5.2.0.1](https://github.com/OJSBR/ojsbrMcp/releases/download/5.2.0.1/ojsbrMcp-5.2.0.1.tar.gz) | — | — |
| controlledVocabSplitter | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/controlledVocabSplitter/releases/download/5.0.0.0/controlledVocabSplitter-5.0.0.0.tar.gz) | — | — |
| crossrefConference | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/crossrefConference/releases/download/5.0.0.0/crossrefConference-5.0.0.0.tar.gz) | — | — |
| languageToggleByFlag | OJS | [⬇ 3.5.0.7](https://github.com/OJSBR/languageToggleByFlag/releases/download/3.5.0.7/languageToggleByFlag-3.5.0.7.tar.gz) | — | — |
| pln | OJS | [⬇ 4.0.0.3](https://github.com/OJSBR/pln/releases/download/4.0.0.3/pln-4.0.0.3.tar.gz) | — | — |
| shariff | OJS | [⬇ 3.5.1.5](https://github.com/OJSBR/shariff/releases/download/3.5.1.5/shariff-3.5.1.5.tar.gz) | — | — |
| epubJsViewer | OJS · OPS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/epubJsViewer/releases/download/5.0.0.0/epubJsViewer-5.0.0.0.tar.gz) | — | — |
| citations | OJS | [⬇ 3.5.0.3](https://github.com/OJSBR/citations/releases/download/3.5.0.3/citations-3.5.0.3.tar.gz) | — | — |
| ojsbrWebhook | OJS | — | [⬇ 4.0.0.0](https://github.com/OJSBR/ojsbrWebhook/releases/download/4.0.0.0/ojsbrWebhook-4.0.0.0.tar.gz) | — |
| ojsbrServices | OJS | [⬇ 5.0.0.0](https://github.com/OJSBR/ojsbrServices/releases/download/5.0.0.0/ojsbrServices-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/ojsbrServices/releases/download/4.0.0.0/ojsbrServices-4.0.0.0.tar.gz) | [⬇ 3.0.0.0](https://github.com/OJSBR/ojsbrServices/releases/download/3.0.0.0/ojsbrServices-3.0.0.0.tar.gz) |
| customMetadata | OJS · OMP | [⬇ 5.0.1.0](https://github.com/OJSBR/customMetadata/releases/download/5.0.1.0/customMetadata-5.0.1.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/customMetadata/releases/download/4.0.0.0/customMetadata-4.0.0.0.tar.gz) | — |
| crossref | OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/crossref/releases/download/5.0.0.0/crossref-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/crossref/releases/download/4.0.0.0/crossref-4.0.0.0.tar.gz) | — |
| assignEditorGeneral | OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/assignEditorGeneral/releases/download/5.0.0.0/assignEditorGeneral-5.0.0.0.tar.gz) | — | — |
| quickSubmitOmp | OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/quickSubmitOmp/releases/download/5.0.0.0/quickSubmitOmp-5.0.0.0.tar.gz) | — | — |
| requiredMultilingualMetadata | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/requiredMultilingualMetadata/releases/download/5.0.0.0/requiredMultilingualMetadata-5.0.0.0.tar.gz) | — | — |
| audioPlayer | OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/audioPlayer/releases/download/5.0.0.0/audioPlayer-5.0.0.0.tar.gz) | — | — |
| pdfFlipbook | OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/pdfFlipbook/releases/download/5.0.0.0/pdfFlipbook-5.0.0.0.tar.gz) | — | — |
| keywordCloudClassicBeautiful | OJS · OMP | [⬇ 5.0.0.0](https://github.com/OJSBR/keywordCloudClassicBeautiful/releases/download/5.0.0.0/keywordCloudClassicBeautiful-5.0.0.0.tar.gz) | [⬇ 4.0.0.0](https://github.com/OJSBR/keywordCloudClassicBeautiful/releases/download/4.0.0.0/keywordCloudClassicBeautiful-4.0.0.0.tar.gz) | — |

> The **latest** package of each plugin is always on its repository's *Releases* page.

## Credits

Some plugins were rewritten or adapted by OJSBR from earlier community work; upstream authors
are credited in each repository's **Credits & authorship** section. Original authors we build
on include **Antti-Jussi Nygård (@ajnyga)**, **Ronny Bölter (@RBoelter)**, **@zielaq**,
**Lepidus Tecnologia**, **FuturePress (epub.js)**, **STI-FFLCH/USP**, **ABCD/USP** and **PKP**.

## Contributing

Contributions are welcome in each plugin's repository — see its `CONTRIBUTING.md` and
`CODE_OF_CONDUCT.md`. Please target the branch matching the PKP version you are working on.

## License

All OJSBR plugins are distributed under the **GNU GPL v3**.

---

## 🇧🇷 Português

Plugins de código aberto para os softwares da **PKP** — **OJS** (Open Journal Systems) e
**OMP** (Open Monograph Press) — desenvolvidos e mantidos pela **[OJSBR](https://ojsbr.com.br)**.

Tudo aqui é distribuído sob a **GNU GPL v3**, para que toda a comunidade PKP possa usar,
adaptar e contribuir. Cada plugin fica em seu próprio repositório, com uma branch por versão
suportada do PKP (`stable-3_5_0`, `stable-3_4_0`, …) e pacotes instaláveis em **Releases**.

### Como instalar

1. Abra o repositório do plugin, vá em **Releases** e baixe o `.tar.gz` da sua versão do
   OJS/OMP.
2. No seu site: **Configurações → Website → Plugins → Enviar um novo plugin**, envie o pacote
   e ative o plugin.
3. Como alternativa, clone a branch da sua versão direto em `plugins/generic/` (ou
   `plugins/blocks/` para plugins de bloco).

Links diretos de download de cada versão estão na tabela **[Downloads](#downloads)** acima. O
primeiro número da versão OJSBR indica a linha da aplicação: **5**.x.x.x para OJS/OMP 3.5,
**4**.x.x.x para 3.4 e **3**.x.x.x para OJS 3.3 — quem atualiza o OJS/OMP sempre recebe a linha
nova. Builds de plugins de outros autores mantêm a numeração própria.
Cada repositório traz README completo com instalação, configuração e créditos.

### Créditos

Alguns plugins foram reescritos ou adaptados pela OJSBR a partir de trabalhos anteriores da
comunidade; os autores originais são creditados na seção **Créditos e autoria** de cada
repositório. Entre os trabalhos originais em que nos baseamos estão os de **Antti-Jussi
Nygård (@ajnyga)**, **Ronny Bölter (@RBoelter)**, **@zielaq**, **Lepidus Tecnologia**,
**FuturePress (epub.js)**, **STI-FFLCH/USP**, **ABCD/USP** e **PKP**.

### Licença

Todos os plugins da OJSBR são distribuídos sob a **GNU GPL v3**.
