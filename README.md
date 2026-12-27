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

Both `eda-cad-builder-*` cores pin this repo as a git submodule at `vendor/external/pdk-ihp`
(relative URL `../eda-cad-builder-pdk-ihp`). The contract is `eda-cad-builder`'s
`docs/external-repos.md` §0b (normative); this table is the live pin record.

| Consumer | Pin | What it reads | Gate |
|---|---|---|---|
| `eda-cad-builder` | `ee93cb1` *(bumps to the commit of this README edit — see below)* | repo root | **integrity only**: `tools/ihp-integrity.sh` (pdk.sha256 11/11, `expected.json` `files`, 11 rows) as two verify gates + audit pin check. No IHP flow yet. |
| `eda-cad-builder-rust` | `a85b00b` | `pdk/`, `samples/first-chip/` | G6 (hash pins from its vendored `expected.json` `processes.ihp.inputs`) |

The two pins differ by README/LICENSE only (`a85b00b` → `ee93cb1` → this commit); `pdk/`,
`samples/` and `pdk.sha256` are byte-identical, which the family rule allows.

## Update procedure (data changes move every consumer together)

1. Change this repo in a single commit (regenerate `pdk/` + `pdk.sha256`, keep
   `samples/first-chip/expected.json` in sync) and push.
2. In **every** consumer: `git submodule update --init vendor/external/pdk-ihp`,
   `git add vendor/external/pdk-ihp`, commit (eda-cad-builder also edits `vendor/EXTERNAL.txt`).
3. Run each consumer's audit (`tools/audit-offline.sh`) and, in eda-cad-builder-rust,
   `tools/verify.sh` G6; in eda-cad-builder, `tools/ihp-integrity.sh`.

README/LICENSE-only commits here do **not** require every consumer to re-pin: pins must match in
consumed data content, not in commit id (family rule 3, relaxed 2026-12-27). Record the pins above.

Note on `samples/first-chip/expected.json`: it is RustEDA's whole first-chip file and also lists
`sky130.design.json`, which ships with the sibling repo `eda-cad-builder-pdk-sky130`
(`rusteda-e7a6777d/samples/first-chip/`, same hash). eda-cad-builder's integrity gate treats that
one entry as a checked exemption (sibling must pin the same hash).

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
