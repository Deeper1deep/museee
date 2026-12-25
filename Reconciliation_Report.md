# Reconciliation Report — The Wire subtitle project numbers
Prepared 2026-12-25 at Tarek's request. No subtitle file was changed for this report.
Every number below was recounted from the files on disk; source of each figure is named.

## 1. Total segments: 46,520 vs 46,521
Neither figure appears in any report produced in this project (searched all
07_LOGS and 05_QA files), and neither matches any recount of the corpus.
Correct count, recounted cue by cue from the 60 English SRT files in
01_SOURCE (parser: subtitle_studio.py, double-CR line endings normalized):
- Season 01: 13,041 cues (13 episodes)
- Season 02: 11,089 cues (12 episodes)
- Season 03: 12,175 cues (12 episodes)
- Season 04: 13,607 cues (13 episodes)
- Season 05: 10,616 cues (10 episodes)
- TOTAL: 60,528 cues in 60 episodes; 90,542 dialogue text lines.
S01E01 alone: 1,182 cues in English source and in V1, V2, V3 alike.
If 46,520/46,521 came from another tool or report, its counting basis is
unknown here; it does not correspond to cues, lines, or episodes in this corpus.

## 2. Correction/change counts between reports
These numbers measure different things; they are not interchangeable:
- First internal QA of V1 draft: 182 problems (77 in cues 1-600 + 105 in
  601-1182), scores 81 and 80. Source: 05_QA/S01E01_QA_1-600.md, S01E01_QA_601-1182.md.
- Revision 1 applied: 204 cues changed (80 + 124). Source: 07_LOGS/S01E01_revision_*.md.
- Re-audit: 89/100 (1-600) and 90/100 (601-1182), 37 remaining problem rows
  (19 + 18). Source: 05_QA/S01E01_QA2_*.md.
- Revision 2 applied: 45 cues changed (19 + 26). Source: 07_LOGS/S01E01_revision2_*.md.
- Final internal spot audit: 92/100. Source: 05_QA/S01E01_QA_FINAL.md.
  Tarek then rejected V1 for unnatural كسم constructions; internal score
  did not reflect that defect's weight. Recorded as a QA weighting mistake.
- V1 -> V2 full re-review: chunk reports sum to 255 changed-cue rows
  (19+29+61+83+37+26); actual text diff V1 vs V2 = 254 cues.
  Difference of 1: one reported row produced identical final text.
  Correct figure for cues actually changed: 254.
- V2 -> V3 full re-review: chunk reports sum to 270 (61+44+45+35+56+29);
  actual text diff V2 vs V3 = 270 cues. Figures agree.
- V1 -> V3 total: 443 cues differ (not 254+270=524, because many cues
  changed in both rounds and are counted once in the direct diff).
- Unresolved/human-review entries: V2 report 21 entries; V3 changelog
  24 entries. Different rounds, different lists; both preserved in logs.
- Glossary: 281 corpus-evidenced rows + 33 full names absent from subtitles
  moved to Unresolved_Terms.csv (48 entries total there).
  Acronym scan: 192 uppercase tokens -> 127 curated acronyms, 65 excluded
  tokens, 72 ambiguous/decision entries (includes excluded-but-unidentified).
  Master Glossary after acronym merge: 402 rows, 39 marked pending_decision,
  363 proposed awaiting Tarek approval. No ambiguous term is approved.

## 3. What is actually translated
Only S01E01 has an Arabic translation (V1 archived, V2, V3). The other
59 episodes exist as English source only. Any cross-season Arabic quality
sample is therefore impossible at this stage; claims otherwise would be invented.

## 4. Status
No version is declared final or approved by the assistant. Parenthesis and
acronym rules are in the glossary but NOT yet applied to subtitle files,
pending Tarek's approval of the updated glossary (incl. DNR decision).
Technical checks (cue count/timestamps) prove file integrity only, not
translation quality.
