# How to describe tones

## 1. What this category decides, and its border

`cdst` describes **how prose is written** across every generator that outputs words: essence, stance, address, prose craft, lexicon, and tone-bearing mechanics.

It stops at the borders of its neighbours:

- **Brand** (`cdsb`): enduring character adjectives across media, marks, colours, and typefaces.
- **Humour** (`cdsh`): joke mechanism, sharpness, target, and taboos.
- **Voices** (`cdsv`): how a voice sounds when spoken (pitch, pace, breath). Which words it says is tone (`cdst`).
- **Stories** (`cdss`) and **Outlines** (`cdso`): what is told and in which order of parts.
- **Visual layout** (`cdsl`, `cdsp`, `cdsd`, `cdsu`): grids, typography, and spacing.
- **Generators**: which model or tool produces the text per request.

## 2. Where to start

Fill in `essence` (`character`, `signature`, `never`) first for a usable entry. When expanding into `stance`, start with `formality`, `warmth`, `enthusiasm`, `respect`, and `directness`. Even when two tones match in formality and average sentence length, readers recognise them apart by `signature`, `sentence-structure` (parataxis vs. hypotaxis), `sentence-rhythm`, `concreteness`, and `aside-marks`.

## 3. How to describe one well

- **Fields** hold crisp choices and measurable bounds (`sentence-length = 16`, `contractions = "never"`, `prefer-words = ["utilize -> use"]`).
- **Be specific, not vague:** prompting guides across makers agree that bare adjectives ("be clear", "sound professional") drift. Pair `character` with concrete bounds (`sentence-length`, `concreteness`, `list-use`).
- **Say what to do, not only what not to:** negative rules (`never`) work best when paired with positive alternatives (`prefer-words` or positive guidance in `words.md`), because bare "do not" instructions frequently misfire. Avoid contradictions between fields and `words.md`, and match your own prose in `words.md` to the target formatting.
- **`words.md`** holds what fields cannot pin down: sentence cadence nuances, greeting and sign-off habits, exceptions (such as positive vs. negative contractions, or when passive voice is right), and micro-rules such as serial commas, date formats, and acronym expansion.
- **Examples** (`examples/<name>/`) show how the fields combine in real text. Makers consistently find 3–5 varied, consistently formatted examples more reliable than prose rules alone. Pick short passages, heading pairs, or error notices, plus counter-examples (`like = false`) for traps to avoid. Every `example.toml` must state in `note` *what* to copy or reject and *what to ignore* (for instance: `"Paratactic clauses, concrete verbs, no em-dashes; ignore the product names."`).

## 4. Sublevels and shared entries

- **Sublevels** (`entries/<name>/<sublevel>/`) record situational shifts while keeping `identity = true` fields (`character`, `signature`, `never`, `formality`, `respect`, `address-form`, `sentence-structure`, `sentence-rhythm`, `vocabulary`, `concreteness`, `prefer-words`, `aside-marks`). Typical sublevels are `error-message`, `release-note`, `legal`, or a locale variant such as `fr-fr` setting `language-tag = "fr-FR"`.
- **Shared entries** (`shared/<name>/`) hold reusable modifiers (`ada + terse`, `ada + empathetic`).

## 5. Mixing

Mixing entries of `cdst` ("like Ada and Berta, a bit like Claudia", or "Ada, but warmer") produces a new coherent voice in a trial (`from` records the sources); it is never a mechanical blend.

- **Can lie in between:** `stance` spectra (`formality`, `warmth`, `enthusiasm`, `respect`, `directness`, `certainty`), `sentence-length`, `paragraph-length`, `concreteness`, and `figurative-language`.
- **Must be taken whole from one:** `address` (`speaker`, `reader`, `address-form`, `language-tag`), `grammatical-voice`, `tense`, `sentence-structure`, `sentence-rhythm`, `vocabulary` (or keep `everyday` and list narrow terms in `words.md`), `contractions`, `prefer-words`, and `mechanics` (`aside-marks`, `heading-case`, `list-use`, `emphasis`, `exclamation-marks`, `emoji`).
- **What goes wrong:** *register whiplash* (formal syntax paired with casual slang or emoji) and *averaging to blandness* (flattening every field to `neutral`/`balanced` until the voice loses its edge).
- **`character`, `signature`, and `never`:** re-select the 2–4 adjectives that describe the resulting balance, write a **new `signature`** naming what holds the mix together rather than concatenating old tags, and take the **union of the parents' `never` bans** unless a ban is explicitly dropped in the trial.
- **How a single adjective moves fields:** `"warmer"` moves `warmth` toward `warm`/`empathetic`, softens `directness` (`terse` -> `direct` or `cushioned`), allows `contractions`, and nudges `formality` toward `conversational` without changing `concreteness` or `sentence-structure`. `"Crisper"` shortens `sentence-length`, tightens `directness` toward `terse`, moves `sentence-structure` toward `paratactic`, `concreteness` toward `concrete`, and `grammatical-voice` to `active`.

## 6. Together with others

| Appears with | Must agree | May contrast on purpose |
|---|---|---|
| Brand (`cdsb`) | `never` and `prefer-words` fit brand character; `language-tag` and `heading-case` align with naming | A sublevel (such as an error notice) may stay `matter-of-fact` under an upbeat brand |
| Voices (`cdsv`) | `language-tag` with `cdsv.languages`; `sentence-length`/`sentence-structure` with spoken pace and breath; `formality`/`warmth` with `cdsv.delivery-mode` and `mood` | Dry, `matter-of-fact` wording read by a warm voice for understated humour |
| Faces (`cdsf`), Motion (`cdsm`) | `formality` and `vocabulary` with apparent age and bearing; text length with cut rhythm (`cdsm.cut-rhythm`) | Youthful face speaking with `formal`, `respectful` authority |
| Humour (`cdsh`) | `never` with `cdsh.never`; `respect` with `cdsh.sharpness` | `formal`, `matter-of-fact` prose paired with dry deadpan wit |
| Stories (`cdss`), Outlines (`cdso`) | `speaker`/`reader` and `tense` with narrator and focalization; `paragraph-length`/`directness` with outline budget | Shifting `certainty` or `warmth` across outline parts while story holds steady |
| Decks (`cdsd`), Keynotes (`cdsk`), Pages (`cdsp`), UI (`cdsu`) | `sentence-length`, `paragraph-length`, and `heading-case` fit slide lines, column measure, and UI density | `conversational`, `warm` prose inside stark minimal visual layouts (`cdsl`/`cdsp`) |
| Looks (`cdsl`), Graphics (`cdsg`), Images (`cdsi`) | Prose mood fits visual `character`; `heading-case` and `language-tag` govern chart labels and outside captions (`cdsi.text-in-image` stays inside pictures) | Terse chart labels or deadpan captions over stylised or vivid pictures |
| Journeys (`cdsj`) | `warmth`, `directness`, and `certainty` match step `mindset` and `feeling` across prompts and receipts | Shifting `formality` between web and mail steps |
| Zound (`cdsz`) | Spoken or sung words live in `cdst` (`cdsz.vocals = ["none"]` on ambient beds) and prose mood fits bed `character` | Understated dry sound against rich prose |

## 7. Sample (invented)

This sample is invented and illustrates the format only. Do not create folders under `entries/` or `shared/`.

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

- **Adopted schemes:** `VOICE.md` (`efeoncepro/voice.md`, Apache-2.0 — machine-readable brand-voice tokens: `personality.traits`, `register.formality`, `language.treatment`, `protected_terms`, `forbidden`, `emphasis`, `case`), Vale (`vale-cli/vale`, MIT — `substitution`, `capitalization`, and `metric` checks), NN/g's four dimensions, Microsoft/Google/Mailchimp style guides, W3C COGA & WCAG 2.2 SC 3.1.5, Digital.gov Plain Language, IETF RFC 5646, and Text Style Transfer (`arXiv:2011.00416`), stylometry, parataxis/pastiche, and Orwell.
- **Prompting guides consulted:** Anthropic, OpenAI, Google AI Studio (Gemini), Meta Llama, Mistral, and PromptingGuide.ai (`list-use` and `emphasis` came from laying these beside the form).
- **Where this form departs and why:** `VOICE.md`'s `beliefs[]` and brand character belong to `cdsb`; `audiences[]` and surface length limits belong to `cdso`, `cdsd`, `cdsp`, and sublevels; `treatment` (`tu`/`usted`/`vos`/`you`/`thou`) was broadened to `address-form` (`familiar`/`polite`) for German/French parity; joke craft (`funny vs. serious`) lives in `cdsh`. Per-model prompting syntax (XML tags, message roles, caching order, verbosity settings) is left to model profiles.
