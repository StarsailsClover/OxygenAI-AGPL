# Changelog — OXYAGPL-1.0

All revisions dated 2026-12-21, all by the Licensor (OxygenAI Lab / StarsailsClover).

## rev.3

- **Added §4A.12 No obfuscation.** The individual/non-commercial closed-source permission does not extend to obfuscated code. Prohibited: analysis-defeating renaming, ZKM and comparable tools, control-flow flattening, string encryption, dead-code/bogus-branch insertion, concealment-oriented bytecode transformation, packing, code virtualisation, and stripping or altering copyright/SPDX/provenance notices. Carved out: ordinary build steps — compilation, linking, standard optimisation, bundling, minification, compression, comment removal, default release-config ProGuard/R8, native symbol stripping — provided §4A.4 and §5.3 notices are preserved. Effect of breach: the §4A.3 permission ends the day the obfuscated copy is conveyed; full PART II copyleft applies; the Attribution Mark does not cure it.
- **§4A.3** now cross-refers to §4A.12.
- **Header note** now states the three conditions: mark, no confusion, no obfuscation.
- **`NOTICE`** `tdm-policy` now points at the shared policy layer (AGPL-NoAnthropic `POLICY.md`) in line with §21.1.
- Added `README.md`, `README.zh-CN.md`, `CHANGELOG.md`.

## rev.2

- **Added §2.9–§2.11** (Commercial Use, Charter, Charter Register) and **§4B** (commercial use wholly reserved; a Charter is the only channel; twelve mandatory fields; personal and non-transferable; no Charter, no use, and no 30-day cure).
- **Added `CHARTERS.md`** (public register, empty) and `NOTICE`.
- **Brand file v1.1**: two SVG variants with comments removed and copyright/SPDX/trademark metadata embedded; `OxygenAILogo-dark.svg` for light surfaces.
- Adjusted §3.2, §8.3, §17.2, §17.3 to follow.

## rev.1

- First full text: PART I–VIII, AGPL-3.0 reproduced verbatim in PART VII.
- §4A individual/non-commercial closed-source permission with Attribution Mark and no-confusion rules.
- §10 quotation permission; §13 global training prohibition; §18 interoperability with AGPLNA-3.1; §21 shared policy layer.