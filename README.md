# eda-cad-builder-pdk-ihp — shared IHP SG13G2 fixture + first-chip sample

**Shared external data repo** of the `eda-cad-builder-*` family for IHP SG13G2 — one PDK,
one repo, never forked per consumer. Same split rule as eda-cad-builder's
`docs/external-repos.md` §1 (PDK data lives out of the core repos, pinned by commit);
naming follows `eda-cad-builder-<kind>-<name>`. Consumers add it as a
**git submodule** at `vendor/external/pdk-ihp` (relative URL `../eda-cad-builder-pdk-ihp`
 in `.gitmodules`) only when they actually consume it.

Renamed from `eda-cad-pdk-ihp` on 2026-12-27 (GitHub keeps the old URL as a redirect).

## Layout

| Path | What | Integrity |
|---|---|---|
| `pdk/` | IHP-Open-PDK @ `cc9afba57e0ec1b5ba77e6bbb638ba9dbe5866b8`, trimmed to the 11 files the first-chip example pins (libs.ref/sg13g2_stdcell cdl+gds+lef+3 libs, klayout map, openrcx rules, magic techs) | `pdk.sha256` (11 hashes, must equal `samples/first-chip/expected.json` `processes.ihp.inputs`) |
| `samples/first-chip/` | counter.sv / counter.sdc / ihp.design.json / expected.json (copied verbatim from RustEDA examples) | hashes inside expected.json |

## Consumers

- `eda-cad-builder-rust` (**consumer today**): git submodule at `vendor/external/pdk-ihp`
  (repo root = this repo); `tools/verify.sh` gate G6 checks the 11 hashes against
  `expected.json`; `tools/audit-offline.sh` checks the gitlink pin.
- `eda-cad-builder`: not a consumer yet (no IHP flow). When one appears, add the same
  submodule + relative URL, record the pin in `vendor/EXTERNAL.txt`, and wire the consumer
  `builder/<name>.sh` to read only `vendor/external/pdk-ihp` (never the network).

## Update procedure (all consumers move together)

1. Change this repo in a single commit (regenerate `pdk/` + `pdk.sha256`, keep
   `samples/first-chip/expected.json` in sync) and push.
2. In **every** consumer: `git submodule update --init vendor/external/pdk-ihp`,
   `git add vendor/external/pdk-ihp`, commit (eda-cad-builder also edits `EXTERNAL.txt`).
3. Run each consumer's audit (`tools/audit-offline.sh`) and, in eda-cad-builder-rust,
   `tools/verify.sh` G6.

Never commit from inside `vendor/external/pdk-ihp/` (detached HEAD; the remote may point at a
local sibling) — edit this repo directly, push from here, then bump the consumers' gitlinks.
Offline machines carry it as a `git bundle` / tar and run `git submodule update --init`.

## Regenerate (networked machine)

`tools/make-ihp-fixture.sh` in `eda-cad-builder-rust` regenerates `pdk/` from the
upstream PDK; copy the result + updated `pdk.sha256` here and re-pin.

## License

The PDK data in `pdk/` is IHP-Open-PDK, © IHP GmbH — **Apache-2.0** (inherited from upstream,
unmodified); the full text is [LICENSE](LICENSE). `samples/first-chip/` is copied verbatim
from the RustEDA examples (same license). This repo claims no separate license.
