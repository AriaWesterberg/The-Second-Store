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

## Expanded chronological record — final project
The entries below reconstruct the available project conversations. Quotation marks indicate recovered wording; other prompts are paraphrases, not verbatim transcripts. Earlier entries above are retained for provenance.

| Prompt or task | AI output | Change, rejection or verification |
|---|---|---|
| November 5: create storefront from course template and configure team | Team and catalog JSON guidance | Initial model-airplane context was later superseded by Minnesota agriculture; no unsupported registry assignment claimed. |
| Harvest to Screen: choose RETURN and weather data | Minnesota harvest precipitation page and data downloader | Live API retrieval failed in assistant environment; user downloaded actual data, and stored JSON replaced live dependency. |
| Add personal code comments and publish page | HTML and GitHub commits | Existing capitalized Students directory used after checking path. |
| Checkpoint A: select Level 1 metric and company example | Time to trace a lot; Walmart/IBM mango case; proposed 120-second target | Target is a proposal, not measured performance. |
| Session 7 entry: independent evidence | Independent news coverage of Walmart pilot | Company-reported result distinguished from independent replication. |
| Session 7 exit: dashboard row, fair comparison and NLP opportunity | CSV row and explanation of extracting lot IDs from documents | Same units alone do not establish comparability; AI extraction requires verification. |
| Checkpoint B: complete dashboard row and prototype evidence | Synthetic lookup test and dashboard code | Initial precise timing rejected as unverified; actual batch test documented below. |
| Session 8 entry: rank automation opportunities | Record extraction, retrieval and exception handling ideas | Proposed automation only; human verification retained. |
| Session 8 exit: claim, mechanism and new constraint | Draft capability explanation | Incorrect or missing lot identifiers identified as risk; no autonomous recall claim. |
| Session 9 entry: switching costs and integration | Field mapping and buyer workflow explanation | Proposed CSV handoff, onboarding and parallel pilot; not deployed integration. |
| Session 9 exit: buyer objection and response | Objection about synthetic evidence and two-minute target | Narrowed claim to complete verified records; objection was proposed practice, not confirmed peer feedback. |
| Checkpoint C: six-element capability page and homepage link | RETURN capability page, PR #5 | Page published; Nick's approval recorded on PR #5. |
| Prepare final pitch and rubric review | Scripts, evidence review and buyer Q&A | Identified mismatched baseline definition and need to distinguish assumptions from results. |
| Redesign four DELIVER and RETURN slides | Generated visual alternatives and Work prompt | Mismatched navy designs and wrong pillars rejected; final presentation retained cream/green identity. |
| Prepare script for final slides 10–13 | Two-pillar speaking script | Kept target and test limitations explicit; actual speaking performance not recorded here. |
| Practice professor questions using supplied material | Explain and transfer practice questions | Practice scenarios only, not actual exam questions. |
| “using this rubric and my github, can you check to make sure that i've hit every criteria?” | Repository and rubric audit | Identified missing MAKE, outdated roles, unsupported delivery comparisons and incomplete log. |
| “we finished with the presentation and questions so can you fix all github files that need to be updated for me?” | Ten-file update, PR #14 | Preserved teammate work; corrected RETURN baseline and updated roles; user merged changes. MAKE and DELIVER evidence gaps remain. |
| “I made the merge request, what's next” | Checked main and supplied remaining checklist | Main contained new DELIVER page and revised CSV; live deployment not independently tested. |
| Teamwork Reflection: include inability to attend consistently and teammate support | Draft reflection | Based on user's stated experience; user should review wording. |
| Final AI Log and Reflection assignment: three questions and about 250 words | Draft on traceability, data accuracy and grain moisture | Grain moisture was AI's suggested signal; user should confirm it reflects their own judgment. |
| “can you update my AI log in the github?” | Expanded this chronological record | Preserved earlier entries and disclosed incomplete verbatim prompt recovery. |

## Verified AI error: prototype timing
The assistant initially supplied precise lookup timing that had not been verified. A subsequent actual JavaScript batch test in the assistant's execution environment used 100 synthetic records, five lot IDs and 100,000 repeated lookups with correctness checks. It took 296 milliseconds (0.296 seconds), yielding 0.00000296 seconds per lookup on average. All checks passed. The earlier timing was superseded. This measures retrieval and loop/check overhead, not ingestion, network or human verification. See [test methodology](trace-test-results.md). The user should not describe this as a personally executed test unless they also ran it.

A second correction was the dashboard comparison: Walmart's 2.2-second digital pilot was originally placed in the incumbent column and synthetic retrieval in our_value. The rubric defines the incumbent as a traditional supplier and our_value as a real-company digital result. PR #14 changed RETURN to approximately 604800 seconds (historical Walmart manual trace proxy), 2.2 seconds (reported digital pilot), and 120 seconds (proposed target). The historical proxy is not an industry average. DELIVER's 98.5% and 94% remain unverified assumptions.

## Evidence and review links
- [Weather data page](index.html)
- [RETURN capability](capability.html)
- [DELIVER capability](deliver.html)
- [Dashboard CSV](../../dashboard/metrics.csv)
- [Checkpoint C review](https://github.com/AriaWesterberg/The-Second-Store/pull/5)
- [Final repository changes](https://github.com/AriaWesterberg/The-Second-Store/pull/14)

## Completeness statement
This is an expanded honest reconstruction, not an exhaustive transcript. Original wording of several earlier prompts could not be recovered. Add any omitted prompts from original chats and verify personal acceptance/rejection details before submitting. The reflection is a separate Canvas submission.
