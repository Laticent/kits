# Reference — machine records

For building a tool over Lattice, not for authoring a deck. If you are writing slides,
you want [`../authoring/`](../authoring/) and [`../layouts/`](../layouts/) instead —
everything here is either bulk or internals.

| File | What it is | ~tokens |
|---|---|---|
| `layouts.json` | The full machine record for every layout: slots, skeletons, variants, capacity, density, when-to-use and anti-patterns. | ~229k |
| `grammar.json` | Which class tokens, variants and modifiers are legal where. What a linter or validator keys off. | ~81k |
| `forms.json` | The Form vocabulary — how a slide is composed (cells, mastheads, stage regions), one level above layouts. | ~4.8k |
| `concepts.json` | The ontology joining the two levels: what a layout, modifier, token and Form each are, and how they relate. | ~1.2k |
| `layouts.md` | The prose catalog, whole. Almost never what you want — one layout file is the same content for one layout. | ~180k |
| `studio-prompts.md` | The prompts Lattice's product sends its own model when generating a theme or layout. | ~6.3k |

~token figures are bytes ÷ 4, a rough cross-model approximation. Your tokenizer will differ;
the ratios are what matter.
