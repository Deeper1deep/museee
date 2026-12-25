# Error Prevention Rules
Each error class: cause observed in V1-V3 -> prevention rule.

## Semantic Error
Cause: idiom/slang read literally or vaguely (horse out of barn -> الخرا طلع;
casing -> ظرف طلقة; serve -> تسلّمهم; dice slang lost).
Rule: idioms by function, never literal; verify slang against scene action;
if meaning uncertain, record for human review instead of vague filler.

## Profanity Error
Cause: fixed-word mapping (fucking -> كسم glued anywhere), deletion
(cue 736), softening (bullshit -> هبل, mouthed off -> كلم القاضي),
escalation (emphasis -> يا ابن الشرموطة at cue 675).
Rule: Profanity Decision Matrix; function before word; strength preserved;
added/deleted/escalated all counted as errors in QA, none as style choices.

## Unnatural Egyptian
Cause: English word order and mechanical constructions surviving revision
(إيه كسم اللي، كسم حاجة، يا حتة وسخ، المدعي العام بتاعه، عمليات الشراء المباشرة).
Rule: mandatory read-aloud naturalness pass by a reviewer who did not
translate the cue; forced-construction pattern list checked explicitly,
weighted as major, not low severity (the V1 QA weighting mistake).

## Context Error
Cause: cue translated isolated (court = محكمة vs ساحة; uptown -> الأبراج;
booth code 2-2-1).
Rule: previous/next cue + scene + geography check before deciding;
unresolved context recorded, never guessed.

## Character Voice Error
Cause: one voice for all; judge, detective, corner kid interchangeable.
Rule: Character Voice Profiles consulted per cue; register shifts
(formal/private) preserved; QA samples per character, not only per category.

## Terminology Error
Cause: inconsistent spellings (آفون/أفون), transliterated acronyms
(دي إن آر), parenthesis/acronym rules unapplied.
Rule: one locked glossary spelling; parenthesis + acronym standards;
ambiguous terms pending decision, never approved by default;
glossary approved by Tarek before application.

## Timing / Readability Error
Cause: fast source cues carried over without readability check.
Rule: structural compare (count/numbering/timestamps) + line-length and
reading-speed warnings reviewed; technical pass never presented as
translation-quality proof.

## Process rules
- Self-review never approves; independent evaluation is Tarek/external.
- No statistical targets (profanity counts, pass percentages).
- Every QA score reported with sample size, limits, and concrete examples.
