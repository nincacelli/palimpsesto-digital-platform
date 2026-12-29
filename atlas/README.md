# Palimpsesto Atlas

**Heritage Knowledge Observatory · Research prototype v0.33**

This directory publishes the source-linked research observatory developed by
Nina Monticelli. The repository root hosts the earlier Palimpsesto Digital Lab
concept prototype.

## Entry points

- `index.html` opens the current Atlas release.
- `v0.33/index.html` is the versioned research prototype.
- `v0.33/release.json` records version, provenance and file checksums.

Both HTML entry points carry a `noindex` directive. They are not linked from
the existing site navigation. This is public hosting: `noindex` does not
provide authentication or prevent direct access, download or link sharing.

## Version and evidence

The published app preserves the research data, assessment logic, diagrams
and logos of the archived `Palimpsesto_v33.html`. The web copy updates
the description, application name, robots directive, INPI registration
notice and copyright attribution in the interface, metadata and exports.
The SHA-256 values for the original and the web copy are in
`v0.33/release.json`.

Maturity admits 13 publications / 14 applications with at least one supported
function level and accepted analytical source-access/review statuses.
The full embedded archive retains 14 publication dossiers / 15 applications,
including the excluded Theatro dossier, for provenance.

The prototype automatically applies selection and classification rules to
curated structured evidence. Article retrieval, PDF parsing and automatic
evidence extraction are not implemented. Coverage is partial and Maturity
profiles have not undergone independent scholarly validation.

The app is self-contained. Local assessment drafts use browser storage and
are specific to that browser and origin; hosting does not synchronize them.
The complete archival audit ZIP is preserved separately from this deployment.

## Web downloads

The v0.33 web interface offers JPG and PDF files for charts, the current
map with its legend, the dashboard overview and maturity diagrams. To
download a comparison workbook, select two to four applications in
Maturity and open the comparison. The Data sheet contains eight function
rows with the selected cases and their levels. NI indicates insufficient
evidence. P indicates a pending full-text review.

The interface has no download controls for the underlying collections,
evidence, assessment history or local drafts. The HTML still includes
the public research records. This interface change leaves prior releases
and the Zenodo deposit intact.

## Attribution

© 2026 Nina Monticelli. All rights reserved.

This notice applies to the original interface, branding and authored material.
For the permissions that apply to the research supplement, see the
[Palimpsesto Digital Lab Atlas v0.33 record on Zenodo](https://doi.org/10.5281/zenodo.25265090).
Third-party publications and datasets retain their respective licences and
attribution requirements. Source URLs and provenance remain in the app.
UNESCO DataHub WHC001 is attributed to UNESCO under CC BY-SA 4.0; WHC
descriptions retain the CC BY-SA IGO 3.0 attribution recorded in the audit.
Palimpsesto's built-heritage selections are analytical decisions, not official
UNESCO subcategories.

## Hosting

The existing repository Pages workflow deploys static content from `main`.
The Palimpsesto Digital Lab concept prototype, its mobile page and its entry point are preserved.
Use separate version directories for future Atlas releases and update only
the Atlas entry point after a release has been verified.
