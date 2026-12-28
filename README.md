# cdst: design, tone

**How prose is written.**

| | |
|---|---|
| Family | design (`cds`, content design system): what lasts and what generators draw from |
| Letter | `t`, tone |
| Belongs here | written essence, stance, address, prose craft, lexicon, and tone-bearing mechanics |
| Serves | every generator that outputs words, as declared in `cdsa/loading.toml` |
| Does not belong here | brand (`cdsb`), humour (`cdsh`), spoken voices (`cdsv`), stories (`cdss`), outlines (`cdso`), visual layout (`cdsl`, `cdsp`, `cdsu`), and per-request text |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for a tone |
| [guide.md](guide.md) | how to describe a tone well, and where the form comes from |
| [entries/](entries/) | one folder per entry (`entry.toml`, `words.md`, `examples/`); sub-folders are sublevels |
| [shared/](shared/) | descriptions that combine with any entry (`entry + modifier`) |

The layout and rules are fixed in `cds/docs/LAYOUT.md`; the idea in `cds/docs/CONCEPT.md`; the review loop in `cds/docs/LOOP.md`.
