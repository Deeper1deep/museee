# Engine V2 Test Results — S01E01 error examples re-evaluated
Test sample: assistant-produced S01E01 translation. V3 file NOT edited;
alternatives below are proposals for Tarek review, not applied changes.
Self-review only; independent evaluation has not happened.

| Cue | English | Old rendering (version) | Error class | Engine V2 analysis | Proposed |
|---|---|---|---|---|---|
| 962 | I'm fuckin' sorry | أنا كسم آسف (V1) | Profanity/Unnatural | fucking = emphasis on sorry, no target insult; كسم has no natural slot | أنا آسف فشخ |
| 1065 | What the fuck did I do? | أنا عملت إيه كسم؟ (V1) | Profanity/Unnatural | shock+protest question; trailing كسم mechanical | أحا، أنا عملت إيه؟ |
| 1011 | you need a fucking referee | محتاجين حكم كسم (V1) / حكم جامد فشخ (V2) / كسم حكم (V3) | Profanity/Semantic | fucking emphasizes need, referee is not "tough"; all three forced/misread | إنتوا محتاجين حكم يفصل بينكم فشخ — human decision on final form |
| 173 | that is my fucking dick in your ear | ده زبي، كسمك، في ودنك (V2) | Unnatural | directed insult belongs in vocative position | ده زبي في ودنك يا كسمك (V3, kept) |
| 182 | no way in hell I am paying that | مفيش كسم حل إني أدفع (V2) | Profanity/Unnatural | hell = impossibility emphasis | مستحيل فشخ أدفع المبلغ ده (V3, kept) |
| 1118 | over this little-ass field mouse | فار غيط صغير ابن شرموطة (V2) | Profanity escalation | little-ass = diminutive contempt, not mother-insult | على فار غيط صغير عرّة (V3, kept) |
| 269 | Think I give a fuck? | فارق معايا كسم حاجة؟ (V3) | Profanity/Unnatural | give a fuck = care; كسم حاجة forced | تفتكر فارق معايا أصلًا؟ — human decision re directed insult |
| 476 | What the fuck you doing at the courthouse? | إيه كسم اللي كنت بتعمله؟ (V3) | Unnatural | anger question; إيه كسم اللي pattern forbidden | إنت كنت بتعمل إيه في المحكمة أصلًا يا ابن الشرموطة؟ |
| 541 | didn't know what the fuck was gonna happen | إيه كسم اللي هيحصل (V3) | Unnatural | uncertainty + contempt for situation | ما كنتش عارف إيه الخرا اللي هيحصل |
| 736 | Rawls had a fucking phone book | دليل تليفونات بحاله (V3) | Profanity deletion | fucking = contempt emphasis, dropped | رولز كان عنده دليل تليفونات زفت بحاله |
| 25 | bullshit (lies) | هبل (V3) | Profanity softening | force stronger than هبل | كلام فاضي / هري by context strength |
| 857 | mouthed off to the judge | كلم القاضي (V3) | Semantic softening | insolence, not speaking | رد على القاضي بقلة أدب |
| 675 | the deputy's the fucking deputy | النائب هو النائب، يا ابن الشرموطة (V3) | Profanity escalation | emphasis on deputy, not insult at listener | والنائب هو النائب، كسمه |
| 407 | teach you to give a fuck | تهتم بالخرا (V3) | Semantic/Unnatural | give a fuck = care, no object | تتعلم تهتم فشخ |
| 529 | Fucking horse is out the barn door | الخرا طلع خلاص (V3) | Semantic idiom | idiom = too late, damage done | الفضيحة حصلت وفات الأوان |
| 781 | Then you serve | وبعدين تسلّمهم (V3) | Semantic slang | serve = sell to customers | وبعدين تبيع لهم |
| 1171 | .380 casing | ظرف طلقة (V3) | Terminology | spent shell casing | فارغ طلقة .380 |
| 181 | you little shit | يا حتة وسخ (V3) | Unnatural vocative | vocative must be natural Egyptian | اسمعني كويس يا وسخ |
| 841 | his state's attorney | المدعي العام بتاعه (V3) | Unnatural | possessive unfit for office-holder | المدعي العام بتاع منطقته |
| 1021 | Bring me your hand-to-hands | عمليات الشراء المباشرة (V3) | Unnatural/Formal | police slang, not formal noun phrase | هاتلي قضايا الشراء المباشر |
| 833/985 | DNRs | سجلات مكالمات (دي إن آر) (V3) | Terminology/Acronym | DNR = dialed number recorder; acronym rule unapplied | مسجل الأرقام المطلوبة (DNR)، ثم DNR — pending Tarek decision |
| 428 | Who the fuck is Avon Barksdale? | مين كسم آفون باركسديل ده؟ (V3) | Terminology | كسم construction natural here; spelling/parenthesis pending glossary | مين كسم (أفون باركسديل) ده؟ — after glossary approval only |

## What this test does and does not prove
It proves the V2 decision rules identify and re-route the specific error
patterns found in V1-V3, with reasons tied to function/context.
It does NOT prove the system is better in production: that requires
applying it to new material and independent evaluation by Tarek.
No subtitle file was edited; no other episode started.
