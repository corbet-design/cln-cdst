# How to describe tones

## 1. What this category decides, and its border

`cdst` decides **how we write** (`written-for`: `prose`, `ui`, `spoken`, or `sung`): essence, stance, address, craft, lexicon, and mechanics. Neighbours own:

- **Brand** (`cdsb`): character, marks, colours, typefaces.
- **Humour** (`cdsh`): joke mechanism, sharpness, target, taboos.
- **Voices** (`cdsv`): spoken acoustics (pitch, pace, breath, pauses).
- **Stories** (`cdss`), **Outlines** (`cdso`): plot/focalization (`cdss`), structure/budgets (`cdso`).
- **Layout** (`cdsl`, `cdsp`, `cdsd`, `cdsu`), **Generators (`cgs*`)**: grids, UI, model/tool choice.

## 2. Where to start

Fill `essence` (`character`, `signature`, `never`) first, then `stance` and `written-for` (adding `line-syllables` and `rhyme` for `sung`). Even when formality and length match, `signature`, `sentence-structure`, `sentence-rhythm`, `concreteness`, and `aside-marks` separate tones.

## 3. How to describe one well

- **Fields** hold crisp choices and bounds (`sentence-length = 16`, `contractions = "never"`, `prefer-words = ["utilize -> use"]`); bare adjectives ("clear", "professional") drift.
- **Pair `never` with positive guidance:** bare prohibitions often misfire; pair with `prefer-words` or `words.md`, matching `words.md`'s prose to the target style.
- **`words.md`** holds cadence habits, greetings/sign-offs, exceptions (positive vs. negative contractions, passive cases), and micro-rules (serial commas, date formats, acronym expansion).
- **Examples** (`examples/<name>/`): prompting guides find 3–5 varied, consistent passages (plus `like = false` traps) steer models better than rules; `note` says what to copy or reject and ignore (`"Paratactic clauses, concrete verbs; ignore names."`).

### Craft, when to break it, and typical mistakes

| Kind | Why and how | Break it when | Spot mistakes |
|---|---|---|---|
| **App / UI** (`wegoplace`, `fleet`) | Lead with what changed or why an item is here, keep one plain verb style across steps and logs, state unconfirmed facts and dropped connections honestly (never claim failure when an action may have landed), and avoid repeating adjacent live values. | Stay quiet when the screen shows the result. | Generic sentences fit for any item, repeated dates/counts, raw command names, false failure claims on drops. |
| **Errors** (`wegoplace`, `fleet`) | Name *what failed* and *what is accepted or next* (limits, waits, another way) in plain words, reporting all row failures with fixes. | Security gates return one non-disclosing refusal for missing, expired, or forbidden records while keeping recovery wording. | Bare codes (`400`, `bad days`) or repeating the code as the message. |
| **Spoken** (`msa-brief`, `msa-making-of`, `one-shot`) | Open on the first point with no greeting, sign-off, or selling; write whole spoken sentences saying *what* and *why*; write numbers and acronyms as said. | Use staccato fragments for punch or paired visual beats. | Read aloud as to a friend: chained fragments, triplets, `"not X, but Y"`, announcement lines, symbols/filenames, summary closers. |
| **Lyrics** (`one-shot`) | Singability beats precision: `3–4` beats (`one-shot` starting point), even lines (`6–10` syllables starting point, within `1–2` across verses), stress on beats, true/close `rhyme`, open vowels (`oh`, `ah`, `ay`, `ee`) on held notes, newcomer clarity; keep specialist codes in visuals/notes. | Leave a hook or punch unrhymed; use chant repetition or dense rap/patter by genre. | Read to a beat, then strip rhymes as prose: reporter lists of names/numbers, leaked brief labels, forced inversions, identical rhymes, closed vowels or consonant pile-ups on held notes, chorus hiding topic. |

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<sublevel>/`) record situational shifts keeping `identity = true` fields intact (`error-message`, `release-note`, `legal`, `de-ch`).
- **Shared entries** (`shared/<name>/`) hold reusable modifiers (`ada + terse`, `ada + empathetic`, `ada + spoken`, `ada + sung`, `ada + error-message`), omitting `identity = true` fields.

## 5. Mixing

Mixing entries ("like Ada and Berta, a bit like Claudia", or "Ada, but warmer") makes a new trial (`from` names sources); never blend mechanically.

- **In between:** `stance` spectra, `sentence-length`, `paragraph-length`, `line-syllables` (compatible metres), `concreteness`, `figurative-language`.
- **Taken whole:** `address`, `written-for`, `rhyme`, `grammatical-voice`, `tense`, `sentence-structure`, `sentence-rhythm`, `vocabulary` (or `everyday` plus terms in `words.md`), `contractions`, `prefer-words`, `mechanics`.
- **Traps:** *register whiplash* (formal syntax with slang/emoji) and *averaging to blandness* (flattening all fields to `neutral`/`balanced`).
- **`essence`:** pick 2–4 `character` adjectives, write a **new `signature`**, and take the **union of parents' `never` bans** unless dropped in the trial.
- **Single adjective shifts:** `"warmer"` moves `warmth` to `warm`/`empathetic`, softens `directness`, allows `contractions`, and nudges `formality` to `conversational` while keeping `concreteness` and `sentence-structure`. `"Crisper"` shortens `sentence-length`, tightens `directness` to `terse`, and shifts toward `paratactic`, `concrete`, and `active`.

## 6. Together with others

| Appears with | Must agree | May contrast on purpose |
|---|---|---|
| Brand (`cdsb`) | `never` and `prefer-words` fit brand character; `language-tag` and `heading-case` align | Sublevels (e.g. error notice) staying `matter-of-fact` under an upbeat brand |
| Voices (`cdsv`) | `language-tag` with `languages`; `sentence-length`/`sentence-structure` with pace and breath; `formality`/`warmth` with `delivery-mode` and `mood` | Dry, `matter-of-fact` prose read by a warm voice |
| Faces (`cdsf`), Motion (`cdsm`) | `formality` and `vocabulary` with age and bearing; length with `cut-rhythm` | Youthful face speaking with `formal`, `respectful` authority |
| Humour (`cdsh`) | `never` with `cdsh.never`; `respect` with `sharpness` | `formal`, `matter-of-fact` prose with deadpan wit |
| Stories (`cdss`), Outlines (`cdso`) | `speaker`/`reader` and `tense` with narrator and focalization; `paragraph-length`/`directness` with budget | Shifting `certainty` or `warmth` across parts while story holds |
| Decks (`cdsd`), Keynotes (`cdsk`), Pages (`cdsp`), UI (`cdsu`) | `sentence-length`, `paragraph-length`, `heading-case` fit slide lines, measure, and density | `conversational`, `warm` prose in stark minimal layouts (`cdsl`/`cdsp`) |
| Looks (`cdsl`), Graphics (`cdsg`), Images (`cdsi`) | Mood fits visual `character`; `heading-case` and `language-tag` govern labels and captions (`cdsi.text-in-image` stays inside) | Terse chart labels or deadpan captions over vivid pictures |
| Journeys (`cdsj`) | `warmth`, `directness`, `certainty` match step `mindset` and `feeling` across prompts/receipts | Shifting `formality` between web and mail |
| Zound (`cdsz`) | Words live in `cdst` (`vocals = ["none"]` on beds); mood fits bed `character` | Dry sound under rich prose |

## 7. Sample (invented)

This sample illustrates the format only. Do not create folders under `entries/` or `shared/`.

```toml
# entries/sample/entry.toml (invented)
contract = 1
about = "Calm, plain-spoken guide for technical documentation."
state = "draft"

[fields]
character = ["clear", "candid", "grounded", "unhurried"]
signature = "Short active instructions that state the cause first and never hand-wave complexity."
never = ["never say simply or just", "never open with an apology"]
formality = "conversational"
warmth = "warm"
enthusiasm = "matter-of-fact"
respect = "candid"
directness = "direct"
certainty = "assertive"
speaker = "impersonal"
reader = "second-person"
language-tag = "en-GB"
written-for = "prose"
sentence-structure = "paratactic"
sentence-rhythm = "varied"
sentence-length = 16
paragraph-length = 3
grammatical-voice = "active"
tense = "present"
vocabulary = "technical"
concreteness = "concrete"
figurative-language = "literal"
contractions = "allowed"
prefer-words = ["utilize -> use", "execute -> run"]
aside-marks = ["parentheses"]
heading-case = "sentence"
list-use = "selective"
emphasis = ["italics"]
exclamation-marks = "never"
emoji = "never"
```

## 8. This form follows ...

- **Adopted:** `VOICE.md` (`efeoncepro/voice.md`, Apache-2.0), Vale (`vale-cli/vale`, MIT), NN/g, Microsoft/Google/Mailchimp guides, W3C COGA & WCAG 2.2 SC 3.1.5, Digital.gov Plain Language, IETF RFC 5646, Text Style Transfer (`arXiv:2011.00416`), stylometry, parataxis/pastiche, Orwell, `one-shot` (`craft/lyric.md`, `pipeline/1-lyric.md`, `tools/lyric.py`, `tendencies.md`, MIT), `most-satisfying-animation` (`brief/{BRIEF,MAKING-OF-REWORK}.md`, CC BY 4.0), `wegoplace` (`tools/refusals.mjs`, `src/trips/{access,links}.js`, `src/assistant/talk.js`, `src/mcp/guides/`, MIT), `fleet` (`web/copy.js`, MIT).
- **Prompting guides:** Anthropic, OpenAI, Google AI Studio (Gemini), Meta Llama, Mistral, PromptingGuide.ai (`list-use`, `emphasis`).
- **Departs:** `VOICE.md` `beliefs[]` and brand character belong to `cdsb`; `audiences[]` and surface limits to `cdso`, `cdsd`, `cdsp`, sublevels; `treatment` broadened to `address-form`; joke craft to `cdsh`; speech timing to `cdsv`/`cdsq`; check tools to `cdsq`; model syntax to `cai`. ISO 24495-1 returned HTTP 403 and was not cited.
