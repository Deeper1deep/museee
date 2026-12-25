# Clarification & Reconciliation Report (updated)
2026-12-25. Clarification only: V3 not edited, no V4, glossary not applied
to subtitles, no new episode started, existing files kept without deletion
or replacement. No glossary term is approved before Tarek's approval,
including acronyms classified "ready" — ready means only "no ambiguity
found by the assistant", not approved.

## 1. Review independence — naming correction
The report titled "Independent Linguistic QA Report" was produced by
Agent 08 inside the assistant's own system. Correct name:
**Internal Secondary-Agent Audit**. It is not Independent External QA,
not external approval, and no internal review will be described as such.
Independent evaluation = Tarek or an external reviewer; not yet done.

## 2. Glossary and acronym numbers — relationships
- Unified Glossary: **402 rows** = 275 non-acronym rows + 127 acronym rows.
  (Original corpus glossary had 281 rows; 6 of them — DEA, FBI, ATF, DNR,
  CI, COMSTAT — were reclassified into the acronym category during the
  acronym merge, leaving 275 + 127 = 402. No duplicate English keys.)
  By category: character 137, acronym 127, nickname 44, place 32,
  drug_term 20, police_term 17, institution 11, legal_term 9, gang 5.
  By approval status: 363 proposed_awaiting_tarek_approval +
  39 pending_decision = 402. None approved.
- Acronyms_List: **127 acronyms** = 93 ready + **34 ambiguous**.
  All 127 also appear as the acronym rows inside the 402.
- Ambiguous_Acronyms file: **72 entries** = the same 34 ambiguous acronyms
  + 38 additional uppercase tokens that are NOT in Acronyms_List
  (unidentified/excluded tokens such as KGA-type call signs, SIC, NCR, ADC,
  plus unmerged plurals GSWs/EMs/TODs/BMWs and PJs vs PJ).
  So 72 is a superset file, not a second conflicting count of ambiguous
  acronyms. Weakness found: those 38 mix true unknowns with tokens that
  could be classified (LT, BP, VSU, DCCC, BCDC); they need a classification
  pass before any approval, and plural forms should merge into singulars.
- **39 pending_decision** (inside glossary) vs **48 Unresolved_Terms**:
  different scopes. The 39 are glossary rows whose own form is undecided
  (mostly ambiguous acronyms + the pit/the towers/The Greek/New Day Co-Op/
  Title III). The 48 are a separate decision list: 15 concept decisions
  (pit, towers, Title III, DNR, CompStat, DEA, FBI, ATF, Co-Op, The Greek,
  Avon spelling, Bubbles/Bubs, shared first names, ranks, street names)
  + 33 names/places absent from the 60 English SRTs.
  Overlap between the two lists: only 6 items (the pit, the towers,
  Title III, DNR, New Day Co-Op, The Greek) — same decision recorded in
  both places, not two different decisions.
  Duplicate found inside Unresolved_Terms itself: CompStat appears twice
  (as "CompStat/COMSTAT" and as "CompStat" from the absent-from-corpus
  list, because the source spelling is COMSTAT). One decision, listed twice;
  to be deduplicated when Tarek approves the cleanup — not silently edited now.
- No conflicting Arabic spellings for the same English key were found
  across glossary/acronym files; cross-file repeats are references to the
  same proposed form.

## 3. Proposed corrections re-reviewed (emphasis is not insult)
Rule applied: presence of fucking does not license a directed insult;
function and force must match.
- Cue 173 "that is my fucking dick in your ear" -> ده زبي في ودنك يا كسمك.
  Source itself is a directed vulgar insult; vocative position is correct.
  Keep as proposed.
- Cue 269 "Think I give a fuck?" — earlier proposal added يا ابن الشرموطة:
  **withdrawn**, that converts emphasis/care into directed insult.
  Corrected proposal: تفتكر فارق معايا أصلًا؟ (force carried by tone;
  final form is Tarek's decision).
- Cue 476 "What the fuck you doing at the courthouse anyway?" — earlier
  proposal added يا ابن الشرموطة: **withdrawn** for the same reason.
  Corrected proposal: أحا، إنت بتعمل إيه في المحكمة أصلًا؟
  (أحا carries shock/anger, not a directed insult).
- Cue 541 "didn't know what the fuck was gonna happen" ->
  ما كنتش عارف إيه الخرا اللي هيحصل. الخرا is contempt for the situation,
  not an insult at a person. Keep.
- Cue 675 "the deputy's the fucking deputy" -> والنائب هو النائب، كسمه.
  كسمه points at the deputy (contempt emphasis), not at the listener.
  Keep, replacing the earlier يا ابن الشرموطة escalation.
- Cue 736 "Rawls had a fucking phone book" -> دليل تليفونات زفت بحاله.
  زفت is contempt description of the book; restores deleted emphasis
  without insulting anyone. Keep.
- Cue 1011 "you need a fucking referee" -> محتاجين حكم يفصل بينكم فشخ.
  فشخ emphasizes the need; no insult added. Final form: Tarek's decision.

## 4. Scoring methodology — honest account
Scores were assigned holistically by Agent 08 from the 63-cue stratified
sample; there was NO arithmetic formula or pre-defined severity weights.
That is a methodological weakness, stated plainly. Scores are unchanged
(not improved after the fact): accuracy 86, naturalness 84, technical 88.
Why they coexist with 22/63 needs-fix: needs-fix is a binary flag, not a
severity measure. Of the 22, roughly: 4 were compliance gaps only
(acronym/parenthesis rules not yet applied: 833/985/987 and spelling),
about 10 were minor (vague term, formal phrasing, possessive, vocative),
about 6 moderate (idiom loss, softening, deletion, escalation),
2 major-pattern (forced كسم constructions repeated across cues).
A 35% flag rate with mostly minor/compliance items is compatible with
mid-80s holistic scores, but without weights the numbers are estimates,
not measurements.
Proposed weights for future audits (for Tarek approval, not retro-applied):
major meaning error or added profanity = hard fail regardless of score;
moderate (idiom loss, profanity deletion/softening/escalation, forced
construction) = -3 each in its dimension; minor (vague/formal/possessive)
= -1; compliance gap pending approval = reported separately, not deducted
from translator quality. Sample size, stratification, and limits must be
stated with every score.

## 5. Decisions required from Tarek
1. Glossary approval overall, including the 93 "ready" acronyms (none approved yet).
2. DNR meaning/form (مسجل الأرقام المطلوبة (DNR) then DNR).
3. الحوش / الأبراج parenthesis scope; The Greek; New Day Co-Op.
4. أفون spelling replacing آفون when application is approved.
5. 33 names absent from subtitles: include from series knowledge or exclude.
6. Classification pass for the 38 extra ambiguous tokens + CompStat dedup.
7. Final forms for cues 269 and 1011.
8. Scoring weights above: approve or amend before next audit.
9. Whether/when to apply glossary+parenthesis+acronym rules to S01E01 (V4)
   — not started, awaiting instruction.
