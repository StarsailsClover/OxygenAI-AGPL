# OXYAGPL-1.0

**Oxygen Protective License for Software, Works, and Source-Available Products.**
Source-available. Strong copyleft for code. Reserved rights for prose. Commercial use by charter only. No training on any of it.

OxygenAI Lab's own license, paired with [AGPLNA-3.1](https://github.com/StarsailsClover/AGPL-NoAnthropic). It is not OSI-approved open source and must not be described as such.

- License text: [`LICENSE`](LICENSE)
- Charter register: [`CHARTERS.md`](CHARTERS.md)
- Brand file: [`brand/BRAND.md`](brand/BRAND.md)
- Notices and addresses: [`NOTICE`](NOTICE)
- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- 中文说明: [`README.zh-CN.md`](README.zh-CN.md)

---

## Three asset classes, three regimes

| Asset | Regime | Where |
|---|---|---|
| **Software** (code, weights, models) | AGPL-3.0 copyleft mechanics, conditioned on not being an Excluded Party and on no Access Event | Part II, §4–§7 |
| **Written Works** (blog posts, essays, specs, AV) | All rights reserved, with a narrow grant: read, quote, link, personal copy, non-commercial verbatim redistribution, personal translation | Part III, §8–§11 |
| **Source-Available Products** | Software visible in source form, with the exclusion, training ban, and machine-readable signs attached | §5.3, §11 |

The AGPL-3.0 text is reproduced verbatim in Part VII and is not edited.

## What is allowed

- **Anyone, non-commercially:** run, modify, and convey the Software under AGPL terms — and, with the additional permission in §4A, ship it inside a closed-source product if you are an individual or non-profit organisation.
- **Attribution condition (§4A.4):** display the Attribution Mark — the OxygenAI word mark, the double-ring device, and `Powered by OxygenAI` or `Includes software by OxygenAI Lab` — in the About screen, the README, and the store listing. The device comes in two files: white for dark surfaces, dark for light surfaces. No recolouring, no cropping.
- **No confusion (§4A.5):** the mark may not be used as your product name, icon, package name, domain, or store title, and must not imply endorsement or partnership.
- **No obfuscation (§4A.12):** the closed-source permission does not extend to obfuscated code — ZKM, control-flow flattening, string encryption, packing, virtualisation, dead-code insertion, or stripping the notices. Ordinary build steps (compilation, minification, ProGuard/R8 default, symbol stripping) are fine. Break §4A.12 and the closed-source permission ends; full copyleft applies.
- **Quoting (§10):** a search engine or an AI assistant may quote and cite a Written Work in an answer to a user, if it shows the attribution package and a working canonical link, quotes only what the answer needs, and retains nothing afterwards for training.

## What is not allowed

- **Commercial use of any kind without a Charter (§4B).** Selling, SaaS/API hosting, paid apps, bundling, white-label, OEM, advertising- or subscription-funded deployment, paid support tied to the material, and deployment inside a business's production systems — even without charging a third party. Labelling it "internal", "non-profit", "community", or "research" does not change the answer.
- **A Charter (§4B.3):** a written instrument issued by the Licensor after negotiation — no price list, no self-service, no click-through. It must carry a serial number and digest, be authenticated, and be entered in [`CHARTERS.md`](CHARTERS.md). **Unregistered charters are not effective.**
- **Training on anything here (§13):** pretraining, post-training, fine-tuning, distillation, embedding, dataset or benchmark building, evaluation, red-teaming — by anyone, not only Anthropic. A written license is required.
- **Anthropic, PBC and its affiliates, systems, and risk-associated entities (§12):** no rights at all. Entity piercing covers successors, shells, conduits, research fronts, and people who had access within the last 12 months.
- **Access through a Claude-enabled environment (§14):** any conduit — agent, MCP server, browser extension, screenshot, clipboard, sync folder, shared filesystem, proxy — is an Access Event, and falls outside every grant.

## Enforcement

Reproducible evidence (§15): provenance markers, deterministic probes at temperature 0, timestamped access records, artifact identity, statistical indicia as corroboration only. A published reproducer raises a rebuttable presumption; the other side has 30 days to answer; two independent evidence categories are required before any public claim. Remedies (§16): DMCA §512(c)/(d), §512(h) subpoena, §1201/§1202, and equivalents in the EU, the UK, and the PRC. §512(f) applies to the Licensor too.

Anti-stripping (§6.2 + §7): the AGPL clause that lets a recipient delete "extra" terms is disapplied, and if Part I is disregarded the grant is void from the first act — there is no fallback to plain AGPL-3.0.

## Interoperability with AGPLNA-3.1

Shared exclusion core, shared evidence standard, shared risk list (published with AGPLNA). The two are a division of labour, not stacked conditions: one finding supports both; one recovery bar the other (§18).

## How to use it

Copy `LICENSE`, `NOTICE`, `CHARTERS.md`, and `brand/` into your repository. Put this in each source file or in the manifest:

```
SPDX-License-Identifier: LicenseRef-OXYAGPL-1.0
Copyright (c) <year> OxygenAI Lab / StarsailsClover. All rights reserved except as granted in LICENSE.
```

Display the signs of §5.3 and §11: `tdm-reservation: 1`, a `tdm-policy` reference pointing at the shared policy, and the reserved-rights string beside the copyright line. The designated address for notices is in `NOTICE`.

## Status

Stable text, versioned. Not counsel-reviewed and not tested in court. "Not counsel-reviewed" does not mean legally inert: copyright exists on fixation and a copyright holder may license on any terms it chooses. A lawyer changes whether a term survives an attack, not whether the grant exists. See `CHANGELOG.md` for revisions.

Trademark registration is being pursued in the People's Republic of China and through the Madrid System; no registration is claimed as of this revision.