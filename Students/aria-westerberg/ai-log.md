# AI log — started December 7, 2026

## Prompts / instructions so far
- Asked ChatGPT to access The-Second-Store and help complete the Harvest to Screen assignment, with SCOR pillar RETURN (full assignment provided in chat).
- Selected weather, unknown team role, starting from scratch, GitHub connected.
- Clarified that the repository is intended for Minnesota agriculture, not planes; the existing storefront description is a mistype.

## Error and verification
The assistant initially proposed lowercase students/; GitHub directory inspection showed the existing folder is capitalized Students/. The lowercase path returned 404. Corrected the proposed path to match the existing repository. The assignment itself uses lowercase, so confirm with instructor if case matters.

## Data check
An attempt to retrieve the Open-Meteo archive response through the assistant's web access failed. No sample numbers were substituted. Draft requests the actual API in the browser; successful retrieval and independent spot checks are still pending.

Add the full verbatim prompts from the chat and your own browser test notes before submission.

## Follow-up prompts and evidence (December 7)
- User clarification: "dont worry, its supposed to all be for Minnesota Agriculture, not planes. Just a mistype"
- User supplied a screenshot of the live draft: Blue Earth 2025, 60.2 + 73.2 + 44.6 = 178.0 mm.
- User uploaded data.json after running the browser downloader. The original API responses and retrieval timestamps were committed; 15 datasets each contain 91 dates.
- User supplied a screenshot of the final page with Martin County and 2024 selected. The page reported loading 1,365 records from stored data.json. Monthly totals 1.4 + 23.4 + 63.7 = 88.5 mm; rank 5 of 5.

## What changed
The initial live API draft depended on an external service. The final index.html reads the committed JSON instead and calculates monthly totals and relative precipitation rankings. Weather is a screening proxy, not actual returns. The assistant could not directly retrieve the API initially; the browser downloader resolved that access problem. No claim is made that the user's browser draft broke.

## Before submission
Paste the original full assignment prompt verbatim and any omitted prompts from the chat; this log contains summaries and observed evidence, not a complete verbatim transcript. Add your own three // ME: comments to index.html and verify the regional chart and recommendation lower on the page.

## December 8–15: reconstructed prompt summary (not a complete transcript)
- Asked for dashboard row, capability page, prototype evidence and publication. AI drafted pages and GitHub changes. The initial precise timing was unverified; replaced it with a measured batch test (see trace-test-results.md). The test is synthetic retrieval only.
- Asked for pitch scripts, slide redesign and buyer Q&A practice for DELIVER and RETURN. AI drafted scripts and proposed visuals; user requested designs matching the original presentation and rejected mismatched generated designs. Delivery rates remain unverified assumptions.
- Asked: "using this rubric and my github, can you check to make sure that i've hit every criteria?" AI audited main, identified outdated pillar ownership, missing MAKE documentation and unfair RETURN comparison.
- Asked: "we finished with the presentation and questions so can you fix all github files that need to be updated for me?" AI prepared a review branch with ownership updates, DELIVER capability adapted from Hogan's original research, RETURN comparison using historical manual trace proxy and reported digital pilot, and shared documentation updates. No new operational results claimed. MAKE evidence awaits Hogan; DELIVER comparison still lacks comparable sourced rates.

## Remaining student work
Add omitted verbatim prompts, confirm which suggestions you personally accepted or rejected, and answer the three assigned reflection questions in your own words. Actual presentation answers and grades have not been supplied. This reconstructed log is not a claim of completeness.
