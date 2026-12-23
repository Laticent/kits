# The Lattice ui kit

React components for application UI: 38 components and 12 helpers, built on Radix and Tailwind v4 and themed from your palette.

- **Start here:** [`SKILL.md`](./SKILL.md): set-up, theming, which component does which job, and the keyboard rules. An agent can build a whole app from it.
- **Each part:** `components/ui/<name>.tsx`, with `<name>.manifest.json` beside it (its purpose, props, imports, keyboard contract). The manifests follow [`ui.manifest.schema.json`](./ui.manifest.schema.json).
- **The stylesheet:** [`tokens.css`](./tokens.css), imported after Tailwind.
- **Browse it:** [laticent.github.io/kits](https://laticent.github.io/kits/).

Copy `components/` and `lib/` into your app's source folder, so they resolve as `@/components/ui/…` and `@/lib/utils`.

Apache-2.0: see [`LICENSE`](./LICENSE). Changes land in [Laticent/lattice](https://github.com/Laticent/lattice); this folder is published from there.
