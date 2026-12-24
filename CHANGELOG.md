# Change log

## 2026-12-23 — Lab Leak Fever comparison

- Added a comparison with Philipp Markolin's *Lab Leak Fever* (`findings/lab-leak-fever.md`), including where the book has the stronger argument. Added sources S100–S102 and claims C91–C93.
- Dated Andersen's 30% estimate to 11 June 2020, after Proximal Origin was published, in the journals dossier. The maintainer's blog post [Comparing Wuhan to Chornobyl](https://michielbdejong.com/blog/comparing-wuhan-to-chornobyl.html) is being updated with the same date.
- Adopted "disclosure failure" as the project's description of the documented problems, instead of "cover-up".

## 2026-11-17 — Review follow-ups

- Verified all 28 original sources against their citing claims and recorded the method and access limits for each source in the register. 24 were fully verified. Four were partly verified: Public's paywalled article and three pinned Wikipedia revisions, checked against live pages instead.
- Corrected the WIV debarment description: HHS's determination rests on a possible breach of the grant's viral-growth limit, with the failure to provide records treated as an aggravating factor.
- Corrected the JAMA (S23) title in the register, used exact source titles throughout, and added verified dates for the Lancet addendum (21 June 2021) and the Biosafety Now letter (26 July 2023).
- Recorded that no HHS or SAM.gov primary copy of the debarment notices was found (committee-hosted HHS letters remain the links), and that a bounded search found no appeal or modification of the debarments.
- Reworked the WHO proposal as `proposals/who-accountability-requests.md` (renamed from `who-accountability-statement.md`). It now leads with concrete follow-through requests and replaces the drafted first-person WHO statement with the project's assessment of what an adequate acknowledgment would contain.
- Noted that COVID-19 is an Arbitration Committee contentious topic on English Wikipedia. Added guidance that the Wikipedia drafts are starting points to be rewritten in the proposer's own words and proposed on talk pages, citing independent sources directly, with conflict-of-interest disclosure for anyone affiliated with the project.
- Rechecked the three Wikipedia articles against live revisions; none of the proposals had been addressed. Recorded an existing 8 October 2026 talk-page proposal covering the 2025 SAGO assessment.
- Moved the list of claims this project does not establish into the README.
- Licensed the repository's own text and data under CC BY 4.0 (LICENSE). Linked and quoted third-party material keeps its original copyright and licence.
- Added CITATION.cff and README sections on maintenance (monthly recheck of dynamic sources, with changes recorded here) and on licence and citation.
- Framework: added controls D.5.5 (response to outside review requests) and D.6.4 (primary publication of own determinations). Added news-publisher and audit-body columns to the statement of applicability. Split "observation" into positive observations and observations of concern, and added a clause-by-clause test separating minor nonconformities from opportunities for improvement. Volunteer reference works and individual authors now receive observations and suggestions only.
- COVID case: regraded findings under the revised scheme (F03 is now "not evidenced"; F12 and F15–F17 are observations under the volunteer and individual rule). Added F21 (HHS debarment decisions: primary publication not evidenced) and F22 (the inspector general's audit, published at its own stable location).
- Proposed a data model linking sources, disclosure events, claims and graded findings (`research/data-model-proposal.md`), with stable `DE-YYYY-NNN` event IDs and CSVW metadata for validation.
- Added a first draft register of 14 COVID-origins disclosure events, including two documented non-disclosures (`cases/covid-origins/disclosures.csv`). Every row cites existing sources; unknown dates and routes are left empty and explained.
- Added recommendation-by-recommendation implementation status for the January 2023 HHS-OIG audit of NIH and EcoHealth, from OIG's tracker: 15 of 16 closed, with the "immediate notification" definition still open and its April 2025 update overdue.
- Itemised outstanding WHO and SAGO evidence requests, with recipients and recorded responses, including China's National Health Commission reply, Germany's reply to the Bundestag and WHO's request for US intelligence (February 2026).
- Recorded bounded-search results on journal responses: no published Nature Medicine editorial response found; The Lancet's explanation is limited to its addendum and the editor's 2021 evidence to the House of Commons.
- Added five Wikipedia observations from the wikitext of the COVID-19 misinformation and lab-leak articles, retrieved on 17 November 2026 (findings F23–F26, drafts 4–7):
  - absence of evidence presented without noting that records were withheld;
  - broad "conspiracy theory" framing in the lab-leak lead;
  - the accidental-escape scenario listed among unevidenced bioweapon claims;
  - no SAGO coverage in the misinformation article;
  - no account of the February 2020 Lancet statement, its organiser's late competing-interest disclosure, or Facebook's 2021 removal and reversal of man-made-origin claims.
  Added sources S96–S99 and claims C88–C90.
- Completed the Slack release comparison. The July 2026 Senate main file (11,305 messages, 30 April 2020 to 28 June 2023) was compared with Public's July 2023 cache (1 February to 30 April 2020, via OCR) and the July 2023 House report. Apart from two messages on 30 April 2020, none of the 2026 messages were found in the 2023 collections. Updated the citation-ready correction, C11 and C12, disclosure events DE-2023-004 and DE-2026-001, and regraded F20 to a positive observation.
- Added `sources/collections.csv` (URLs, sizes, SHA-256 hashes and page counts of the compared files, which are not stored here), the comparison script in `tools/slack-compare/`, and hand assessments of the 16 candidate matches. Added sources S93–S95.
- Renamed the project from Wuhan Transparency Project to Wuhan Logs, to describe a record of disclosure rather than a campaign.
- Added a draft disclosure control catalogue, statement of applicability and grading scheme (framework/), modelled on ISO/IEC 27001 audits, and re-graded the COVID material against it (cases/covid-origins/).

## 2026-11-14 — Initial research dossier

- Added sourced chronology, claim register and accountability dossiers.
- Added draft WHO acknowledgment and Wikipedia edits.
- Recorded public availability of Slack messages in 2023; left overlap with the 2026 collection unresolved.
- Recognised WHO's contemporaneous objections and later assessments.
- Recorded responses and limitations alongside audit and administrative findings.
- Corrected a date distinction from the preparatory discussion: WHO assessment version 10 was published on 6 August 2026, with an information cutoff of 30 July.
- Captured Wikipedia revision links and noted the failed fetch of one pinned revision.
- Identified the initial text as AI-assisted research requiring continued source review.
