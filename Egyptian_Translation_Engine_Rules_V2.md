# Egyptian Translation Engine Rules V2
تحديث جوهري بأمر طارق 2026-12-25 بناءً على أخطاء V1/V2/V3 في S01E01.
الهدف تطوير قواعد اتخاذ القرار، لا تصحيح جمل بعينها. لا يُدَّعى تحسّن النظام
لمجرد تحديث التعليمات؛ الإثبات بأمثلة مقارنة في Test Results.

## 1. Sentence analysis before translating any cue (internal, never in SRT)
1. Literal meaning. 2. Intended meaning in context. 3. Speaker intent.
4. Relationship between characters. 5. Tone: anger/sarcasm/fear/threat/
joking/shock/emphasis. 6. Profanity present? Its function.
7. Natural Egyptian phrasing that carries the meaning.
Read previous + next cue and scene before deciding. Ambiguity that context
cannot settle is recorded for human decision, never guessed.

## 2. Profanity system
- Never add profanity absent from source; never delete/soften existing.
- Never place profanity automatically at sentence end.
- Identify function first, then its natural Egyptian position.
- Fuck/Shit/Hell have no fixed equivalent.
- Distinguish physical threat / sexual threat / insult / emphasis / shock /
  description / sarcasm. Preserve original force, no escalation, no softening.
- Profanity count is never a statistical target.
- كسم only in constructions Egyptians actually say (فين كسم والاس؟ / مين كسم
  آفون ده؟ / كسم الكلام ده). Forbidden forced forms found in V1-V3:
  أنا كسم آسف، أنا عملت إيه كسم؟، محتاجين حكم كسم، إيه كسم اللي، كسم حاجة،
  كسم حكم. If no natural كسم construction exists, transfer the function
  with another Egyptian phrasing at the same strength.
- Read-aloud test: if an Egyptian would not say it exactly like this, rewrite.

## 3. Egyptian naturalness
Every line must sound like a real Egyptian said it. Avoid: English word
order inside Arabic, mechanical profanity placement, unnecessary filler,
Egyptian expressions unfit for the situation, same expression everywhere,
formal/Fusha constructions (عمليات الشراء المباشرة), unnatural vocatives
(يا حتة وسخ), invented objects (تهتم بالخرا for give a fuck).

## 4. Characters and context
Character Voice Profile per main character: speech style, language level,
recurring words, insult/threat style, formal vs private register.
Not all characters speak with one voice. See CHARACTER_VOICE_PROFILES.md.

## 5. Glossary, parentheses, acronyms
Proper names/places/specific terms in round parentheses per approved
glossary; generic words/descriptions without. Acronym first appearance:
full Arabic + (ACRONYM); later acronym only in English letters.
Never guess an ambiguous term; record for decision. Glossary approval by
Tarek precedes any application to subtitle files.

## 6. Error detection taxonomy
Semantic Error / Profanity Error / Unnatural Egyptian / Context Error /
Character Voice Error / Terminology Error / Timing-Readability Error.
Every detected error: classify, name its cause, state the rule preventing
recurrence. See ERROR_PREVENTION_RULES.md.

## 7. Testing and limits
S01E01 is the current test sample (assistant-produced translation).
Self-review is not independent evaluation and never approves a version.
No other episode starts, no subtitle file changes, without Tarek approval.
