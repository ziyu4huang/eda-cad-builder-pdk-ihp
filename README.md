# eda-cad-builder-pdk-ihp — shared IHP SG13G2 fixture + first-chip sample

Shared data repo consumed by **both** `eda-cad-builder` and `eda-cad-builder-rust`
(same split rule as eda-cad-builder's docs/external-repos.md §1: PDK data lives
out of the core repos, pinned by commit; naming follows `eda-cad-builder-<kind>-<name>`
like `eda-cad-builder-pdk-sky130`, `eda-cad-builder-klayout`).

Renamed from `eda-cad-pdk-ihp` on 2026-12-27 (GitHub keeps the old URL as a redirect).

## Layout

| Path | What | Integrity |
|---|---|---|
| `pdk/` | IHP-Open-PDK @ `cc9afba57e0ec1b5ba77e6bbb638ba9dbe5866b8`, trimmed to the 11 files the first-chip example pins (libs.ref/sg13g2_stdcell cdl+gds+lef+3 libs, klayout map, openrcx rules, magic techs) | `pdk.sha256` (11 hashes, must equal `samples/first-chip/expected.json` `processes.ihp.inputs`) |
| `samples/first-chip/` | counter.sv / counter.sdc / ihp.design.json / expected.json (copied verbatim from RustEDA examples) | hashes inside expected.json |

## Consumers

- `eda-cad-builder-rust`: git submodule at `vendor/external/pdk-ihp` (repo root = this repo);
  `tools/verify.sh` gate G6 checks the 11 hashes against `expected.json`.
- `eda-cad-builder`: can add it the same way.

## Regenerate (networked machine)

`tools/make-ihp-fixture.sh` in `eda-cad-builder-rust` regenerates `pdk/` from the
upstream PDK; copy the result + updated `pdk.sha256` here and re-pin.
