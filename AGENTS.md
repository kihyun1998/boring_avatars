# CLAUDE.md

## Working discipline — thegraph

Substantive changes (a ported upstream state, a bug fix, a behavior change)
follow **`thegraph`**. This repo's build — the outside sources it is built
against and how binding each is — lives in **`docs/agents/thegraph.md`**. What
the code does, the rulings behind it and what moves together live in the
territory map (below); per-incident evidence in **`docs/agents/lessons.md`**.
Add new war-stories to lessons.

## Package philosophy

`boring_avatars` is a **bit-exact Dart port of
[`boring-avatars`](https://github.com/boringdesigners/boring-avatars)**. Given
the same name, palette and variant, it produces the same avatar the npm package
produces — the same numbers, the same SVG, the same pixels.

1. **The reference is the specification.** Not a cross-check, not an
   inspiration. A derivation that disagrees with upstream is wrong by
   definition.
2. **Every supported upstream version is selectable at runtime.** Scope is
   `1.6.1` onward — where upstream replaced `getNumber` with `hashCode` — which
   is 99.6% of what npm actually installs. npm needs a downgrade to render a
   1.7.0 avatar; this package needs a parameter.
3. **Additive forever, one release per *output state*.** Upstream versions
   share a selector — and a release — when **a caller gets the same thing out
   of them**, not when their source happens to match. Measured, not read: the
   nine in-scope releases from `1.6.1` to `2.0.4` produce **three** distinct
   results, so there are three releases and not nine. `1.11.0` is excluded
   outright; it writes its own props onto the `<svg>` element and no other
   version does. A new state is a new selector value, never an edit to a
   shipped one — and every release re-proves that the already-supported states
   still render byte-identically.

   **This table is the single source for the mapping.** Release, selector and
   covered versions are one fact in three vocabularies; the map points here
   rather than restating it, so there is one place to edit when a new upstream
   release lands (the copies that still exist are listed in
   `docs/map/invariant/selector-coverage-copies.md`).

   | Release | Selector | Covers | The one thing that changes |
   |---|---|---|---|
   | `0.1.0` | `v1_6_1` | 1.6.1, 1.6.2, 1.6.3 | — (everything is built here) |
   | `0.2.0` | `v1_7_0` | 1.7.0, 1.8.0, 1.9.0, 1.10.0 | `<title>` becomes optional |
   | `0.3.0` | `v1_10_1` | 1.10.1, 1.10.2, 1.11.1, 1.11.2, 2.0.0 – 2.0.4 | `pixel`'s colour index |

   **Collapsing the releases does not collapse the evidence** — every covered
   version is *measured*, by rendering it and comparing the result. What is one
   per release is the committed **fixture**, because a second copy of identical
   bytes is not a second measurement. The measurements behind the grouping, the
   reason `1.11.0` is excluded, the work each release earns, and the two
   superseded plans are in `docs/map/territory/version-selectors.md` and
   `docs/map/territory/release-and-publishing.md`.
4. **Deterministic everywhere.** The same input yields the same bytes on every
   platform, GPU, Flutter version and rendering backend.

## Identity & invariants (the boundary)

- **Three layers, declared seams, all owned here.** `data` (name → numbers and
  colors, pure, no Flutter import) → `scene` (backend-neutral drawing
  description) → `raster` (deterministic software rasterization). The `scene`
  seam exists so the SVG emitter and the rasterizer share **one** copy of the
  geometry; two emitters deriving it independently is a divergence seed.
- **The rasterizer is ours on purpose.** Delegating to `Canvas` would make the
  output depend on Skia-vs-Impeller, GPU, platform and Flutter version — and the
  package could then make no claim about its own output at all. Software
  rasterization on a `Uint8List` is what makes point 4 above true.
- **Layer 1 is frozen on publish.** A shipped selector's values are a contract:
  changing them silently rewrites the profile picture of every user of every app
  that depends on this package. That irreversibility — not difficulty — is what
  makes `lib/src/js/` and `lib/src/variants/` the **sacred surface** where the
  completeness pass is unconditional.
- **The palette is the caller's.** `colors`, the `version` selector, `square`,
  size, layout and caching are injected policy. The package never assumes a
  palette.
- **A suspected upstream bug is never adjudicated by the agent.** Neither
  "replicate silently" nor "fix silently". It goes to the user with the
  reference `file:line`, both values, and the visual difference; their ruling is
  recorded as an *event* in the divergence ledger,
  `docs/map/aggregate/upstream-divergences.md`.

## Territory map

[`docs/map/`](docs/map/README.md) answers *if I touch this, what else moves?*
and *what decision is this shape derived from?*

- **Before designing a change**, open the territory note for the code it
  touches. Walk its blast radius and its cross-cutting invariants.
- **After the change lands**, update the notes it falsified, in the same change.
- **When a fix reveals a fact**, ask whether it holds at every site that shares
  the same assumption. If it does, the fix lands with an invariant note under
  `docs/map/invariant/`.

## Comments

A comment is one of: a license header; behaviour forced by an outside
dependency, platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on
`unsafe` is one); a tool directive; a doc comment on a public API; an issue or
RFC link for a constraint the code cannot express. Nothing else: a surprise in
our own code is fixed, not explained.

A measured value, an outside constraint and the reason behind a design judgement
go to the territory note under `docs/map/`. Where none seems to hold it, search
the folder and the code symbol first; only then start a new note, named for what
the system does there, not for the file. A workaround's reason goes nowhere: the
workaround is fixed. History goes to the commit message. Comments written before
this rule may still carry what the map keeps: never delete one whose content the
map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s
refactoring reviewer reads it.

## Environment

Claude Code and the user share one machine, which alternates between Windows
and macOS across sessions — measure it (`flutter --version`, `node --version`,
`uname -s`) rather than reading it here. Run `flutter test` / `analyze` /
`dart format` and the Node parity harness directly. Ask the user only for
anything that opens a window (`flutter run`). **There are no CI gates** — the
gates in `docs/map/territory/gates.md` are the only gates and run here. The
single GitHub Actions workflow is an upstream *watcher*, not a gate.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`kihyun1998/boring_avatars`), managed
via the `gh` CLI; external PRs are not a triage surface. See
`docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary (`needs-triage` / `needs-info` / `ready-for-agent` /
`ready-for-human` / `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root (created lazily).
See `docs/agents/domain.md`.
