# OxygenAI-AGPL-1.0

**Oxygen Protective License for Software, Works, and Source-Available / Source-Unavailable Products.**
One family, one exclusion core, two editions:

| Edition | For | License text | SPDX identifier |
|---|---|---|---|
| **Source-Available (SA)** | Software published in source form (previously OXYAGPL-1.0) | [`source-available/LICENSE`](source-available/LICENSE) | `LicenseRef-OxygenAI-AGPL-1.0-SA` |
| **Source-Unavailable (SU)** | Software distributed without source — binaries, apps, hosted services | [`source-unavailable/LICENSE`](source-unavailable/LICENSE) | `LicenseRef-OxygenAI-AGPL-1.0-SU` |

Each edition governs the material published under it. Neither is OSI-approved open source. Both pair with [AGPLNA-3.1](https://github.com/StarsailsClover/AGPL-NoAnthropic): the three share the same excluded parties, evidence standard, and risk list, so one finding supports all of them.

Shared files: [`CHARTERS.md`](CHARTERS.md) (charter register), [`brand/BRAND.md`](brand/BRAND.md), [`NOTICE`](NOTICE), [`CHANGELOG.md`](CHANGELOG.md). 中文说明见 [`README.zh-CN.md`](README.zh-CN.md).

---

## Shared core (both editions)

- **No training, by anyone.** Pretraining, post-training, fine-tuning, distillation, embedding, dataset or benchmark building, evaluation, red-teaming (Section 13). A written license is needed.
- **Anthropic, PBC excluded.** Its affiliates, systems, successors, shells, conduits, research fronts, and the 12-month personnel tail get no rights (Section 12).
- **No Claude-enabled environment.** Any conduit — agent, MCP server, browser extension, screenshot, clipboard, sync folder, shared filesystem, proxy — to an excluded system is an Access Event and falls outside every grant (Section 14).
- **Commercial use by Charter only.** No selling, SaaS/API hosting, paid apps, bundling, white-label, OEM, ad- or subscription-funded deployment, or production deployment inside a business, whether or not a third party is charged. A Charter is a written instrument issued only after negotiation and agreement, carrying a serial number and digest, and entered in [`CHARTERS.md`](CHARTERS.md). Unregistered means not effective. No price list, no self-service, no obligation to grant (Section 4B).
- **Written works** (blog posts, essays, specs, AV): all rights reserved, with a narrow grant — read, quote, link, personal copy, non-commercial verbatim redistribution, personal translation (Sections 8–11). Search engines and assistants may quote and cite in an answer with attribution; training on it is not allowed.
- **Reproducible evidence and enforcement.** Provenance markers, temperature-0 probes, hash-chained access records, artifact identity; statistical indicia corroborative only. Two independent categories before any public claim (Section 15). DMCA §512(c)/(d)/(h), §1201/§1202, EU, UK, PRC equivalents (Section 16).

## Source-Available Edition (SA)

The previous OXYAGPL-1.0, renamed. Software is published in source form under AGPL-3.0 copyleft mechanics, reproduced verbatim in its Part VII.

- **Anyone, non-commercially:** run, modify, convey under AGPL terms.
- **Individuals and non-profits (§4A):** may ship the Software inside a closed-source product, provided they display the Attribution Mark (OxygenAI word mark, double-ring device, `Powered by OxygenAI` or `Includes software by OxygenAI Lab`) in the About screen, README, and store listing; create no confusion; and **do not obfuscate the code (§4A.12)** — ZKM and comparable tools, control-flow flattening, string encryption, packing, virtualisation, dead-code insertion, or stripping notices are prohibited. Ordinary build steps (compilation, minification, default ProGuard/R8, symbol stripping) are not obfuscation. Breach ends the closed-source permission; full copyleft applies.
- **Anti-stripping:** the AGPL clause allowing recipients to delete "extra" terms is disapplied; disregard Part I and the grant is void from the first act — no fallback to plain AGPL-3.0.

## Source-Unavailable Edition (SU)

For products whose source is not published — desktop or mobile binaries, firmware, hosted services. Not AGPL-based: there is no source to deliver and no copyleft.

- **Qualifying Users (§4A):** natural persons and non-profit organisations may install, run, and use the Software for personal, non-commercial purposes; may access a hosted deployment; may share unmodified, complete copies free of charge with the notices and Attribution Mark intact. No right to modify, repackage, or extract source.
- **Attribution and no confusion (§4A.3–4A.5):** the Attribution Mark stays visible; the mark may not become a product name, icon, package, domain, or imply endorsement.
- **No wrapping, no circumvention (§4A.6):** no rebranding or repackaging; no ZKM-type obfuscation to conceal origin; no tampering with licence checks, signatures, watermarks, or protection measures; no reverse engineering except where mandatory law expressly allows it. (The Licensor's own obfuscation before distribution is unaffected.)
- **Outputs (§4.6):** results you generate from your own inputs may be used for your own non-commercial purpose; no right to the Software itself, and no licence to commercial use or training use of outputs.
- **No fallback (§7):** on breach the grant is void from the first act; the Software does not fall back to AGPL-3.0, any open source licence, or an implied licence.

## Interoperability

SA, SU, and AGPLNA-3.1 are a division of labour, not stacked conditions: each governs material published under its own instrument; one evidence package supports all; a recovery under one bars a second recovery for the same act (§18).

## How to use

Copy the edition's `LICENSE`, plus `NOTICE`, `CHARTERS.md`, and `brand/`. Header for SA material:

```
SPDX-License-Identifier: LicenseRef-OxygenAI-AGPL-1.0-SA
Copyright (c) <year> OxygenAI Lab / StarsailsClover. All rights reserved except as granted in LICENSE.
```

For SU material, put the SU identifier in package manifests, About screens, and documentation:

```
SPDX-License-Identifier: LicenseRef-OxygenAI-AGPL-1.0-SU
```

Display the signs of §5.3 (SA) / §5.1 (SU): `tdm-reservation: 1`, a `tdm-policy` reference pointing at the shared policy layer, and the reserved-rights string. The designated address for notices is in `NOTICE`.

## Status

Stable text, versioned. Not counsel-reviewed and not tested in court. Copyright exists on fixation and a holder may license on any terms it chooses; a lawyer changes whether a term survives an attack, not whether the grant exists. Trademark registration is being pursued in the People's Republic of China and through the Madrid System; no registration is claimed as of this revision.