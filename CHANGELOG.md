# Changelog — OxygenAI-AGPL-1.0

All revisions dated 2026-12-21, all by the Licensor (OxygenAI Lab / StarsailsClover).

## Rename and split: OXYAGPL-1.0 → OxygenAI-AGPL-1.0 (SA + SU)

- Family renamed to **OxygenAI-AGPL-1.0**; repository renamed to `StarsailsClover/OxygenAI-AGPL`.
- Split into two editions under one family name and one exclusion core:
  - **Source-Available Edition (SA)** — `source-available/LICENSE`, SPDX `LicenseRef-OxygenAI-AGPL-1.0-SA`. The previous OXYAGPL-1.0 text, renamed; Part VII AGPL-3.0 text still verbatim. §18 now covers the three-instrument family (SA, SU, AGPLNA-3.1).
  - **Source-Unavailable Edition (SU)** — `source-unavailable/LICENSE`, SPDX `LicenseRef-OxygenAI-AGPL-1.0-SU`. New text for Software distributed without source. Not AGPL-based; no copyleft and no fallback. §4 proprietary conditional grant; §4A personal/non-commercial use (attribution, no confusion, no wrapping or circumvention, no reverse engineering beyond mandatory law); §4B charter-only commercial use; §4.6 Outputs; §5 hosted deployment and signs; §7 failsafe; §18 family interoperability.
- `CHARTERS.md` register now shared by both editions (new Edition column).
- `brand/` v1.2: SVG metadata cites both editions and the dual SPDX expression; digests re-recorded in `BRAND.sha256` and `BRAND.md`.
- `NOTICE` updated; `README.md`, `README.zh-CN.md` rewritten as the family overview.

## rev.3 (SA)

- **Added §4A.12 No obfuscation.** The individual/non-commercial closed-source permission does not extend to obfuscated code. Prohibited: analysis-defeating renaming, ZKM and comparable tools, control-flow flattening, string encryption, dead-code/bogus-branch insertion, concealment-oriented bytecode transformation, packing, code virtualisation, and stripping or altering copyright/SPDX/provenance notices. Carved out: ordinary build steps — compilation, linking, standard optimisation, bundling, minification, compression, comment removal, default release-config ProGuard/R8, native symbol stripping — provided §4A.4 and §5.3 notices are preserved. Effect of breach: the §4A.3 permission ends the day the obfuscated copy is conveyed; full PART II copyleft applies; the Attribution Mark does not cure it.
- **§4A.3** now cross-refers to §4A.12.
- **Header note** now states the three conditions: mark, no confusion, no obfuscation.
- **`NOTICE`** `tdm-policy` now points at the shared policy layer (AGPL-NoAnthropic `POLICY.md`) in line with §21.1.
- Added `README.md`, `README.zh-CN.md`, `CHANGELOG.md`.

## rev.2 (SA)

- **Added §2.9–§2.11** (Commercial Use, Charter, Charter Register) and **§4B** (commercial use wholly reserved; a Charter is the only channel; twelve mandatory fields; personal and non-transferable; no Charter, no use, and no 30-day cure).
- **Added `CHARTERS.md`** (public register, empty) and `NOTICE`.
- **Brand file v1.1**: two SVG variants with comments removed and copyright/SPDX/trademark metadata embedded; `OxygenAILogo-dark.svg` for light surfaces.
- Adjusted §3.2, §8.3, §17.2, §17.3 to follow.

## rev.1 (SA)

- First full text: PART I–VIII, AGPL-3.0 reproduced verbatim in PART VII.
- §4A individual/non-commercial closed-source permission with Attribution Mark and no-confusion rules.
- §10 quotation permission; §13 global training prohibition; §18 interoperability with AGPLNA-3.1; §21 shared policy layer.