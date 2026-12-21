# OxygenAI Brand File

Referenced by OxygenAI-AGPL-1.0 Source-Available Edition §4A.4 and §4A.10,
and by OxygenAI-AGPL-1.0 Source-Unavailable Edition §4A.3 and §4A.7.
Version 1.2 — 2026-12-21

This file governs the visual specification of the Attribution Mark. Where this
file and the attribution section of the license differ (SA §4A.4, SU §4A.3),
this file governs the visual specification and that section governs the
obligation.

---

## 1. The device mark

Two colour variants of one geometry. Both are the same single path with the
same `d` attribute; only the fill differs.

| Property | White variant | Dark variant |
|---|---|---|
| File | [`OxygenAILogo-white.svg`](OxygenAILogo-white.svg) | [`OxygenAILogo-dark.svg`](OxygenAILogo-dark.svg) |
| Use on | dark backgrounds | light backgrounds |
| Fill | `#FFFFFF` | `#111111` |
| Format | SVG, single `<path>`, `fill-rule="evenodd"`, no strokes, no filters, no comments | same |
| Canvas | `viewBox="0 0 1280 1280"` | same |
| Path count | 1 path, 6 closed subpaths | same |
| SHA-256 | `a371e024f5258191adc0294f7aed6ab2e0fe88af27d61dc3a6c186c0826f730b` | `80980a6b1e5e281987513fa95b54961ed72691af65de80e212dbf20e9e1e3c9a` |

The device is a double-ring form: an outer ovoid ring and inner ring cut by a
crescent gap. It is the "double-ring device" of the Attribution Mark (SA §4A.4, SU §4A.3).

Both files carry the copyright notice, the SPDX identifier, and the trademark
notice inside `<desc>` and `<metadata>`. That text is part of the file: do not
strip it, and do not re-add comments of your own.

## 2. Colour and background

Pick the variant that contrasts with the surface:

- **Dark surface** — relative luminance below 0.15, roughly `#101010` to
  `#2A2A2A`: use `OxygenAILogo-white.svg` as published.
- **Light surface** — relative luminance above 0.5, roughly `#FFFFFF` to
  `#D9D9D9`: use `OxygenAILogo-dark.svg` as published.
- **Mid-tone surface** between those: place the mark on a solid chip — dark
  chip with the white variant, or light chip with the dark variant — whose
  padding is at least 1.5× the mark's height, so the mark sits on a surface
  of known contrast. Do not leave it floating on a mid-tone.

No other colour is licensed. Do not recolour, tint, invert, add a gradient,
add a stroke, add a shadow, or apply any effect. The two published fills are
the whole palette.

## 3. Size and clear space

- **Minimum height: 24 px** on screen, or 8 mm in print, whichever applies.
  the license states the same floor; below it the ring gap closes visually.
- **Clear space: at least one quarter of the mark's height on every side.**
  No text, icon, border, or other mark may enter that zone.
- Scale proportionally. Do not stretch, squash, skew, rotate, crop, or
  redraw any part of the mark.

## 4. Required attribution strings

Where the license requires the Attribution Mark (SA §4A.4, SU §4A.3), the string immediately adjacent to
the device must be, verbatim, one of:

- `Powered by OxygenAI`
- `Includes software by OxygenAI Lab`

No other wording satisfies the attribution section. In headless products the string must appear
in the version output, in the help text, and in the README. The string takes
the text colour of its own context; it need not match the device fill.

## 5. Prohibited uses

As the no-confusion section provides (SA §4A.5, SU §4A.4), the mark must not be used as or within a product name,
icon, package name, domain name, social handle, or store listing title; must
not imply sponsorship, endorsement, certification, partnership, or
affiliation; must not be used as a badge, button, or seal; and must not be
registered as a trademark, domain, or application name. The full list is in
that section and is not repeated here.

## 6. Verification

```sh
sha256sum OxygenAILogo-white.svg OxygenAILogo-dark.svg
# expect:
# a371e024f5258191adc0294f7aed6ab2e0fe88af27d61dc3a6c186c0826f730b  OxygenAILogo-white.svg
# 80980a6b1e5e281987513fa95b54961ed72691af65de80e212dbf20e9e1e3c9a  OxygenAILogo-dark.svg
```

The digests are also recorded in [`BRAND.sha256`](BRAND.sha256); check it
from the repository root with `sha256sum -c brand/BRAND.sha256`. A copy whose
digest differs is not the published file.

## 7. Status of this file

This file is published by the Licensor and licensed for reuse only as
required to perform the attribution section (SA §4A.4, SU §4A.3). It is not
itself a trademark registration; the trademark rights in the word mark and the
device mark are asserted and reserved. Registration is being pursued in the
People's Republic of China and through the Madrid System; no registration is
claimed as of this revision.

## 8. Change log

- **1.2 — 2026-12-21**: renamed to OxygenAI-AGPL-1.0 (SA and SU editions);
  metadata in both SVGs updated and digests re-recorded.

- **1.1 — 2026-12-21**: added `OxygenAILogo-dark.svg` for light surfaces;
  removed the editorial comment block from both SVGs; embedded copyright,
  SPDX, and trademark notice in `<desc>` and `<metadata>`.
- **1.0 — 2026-12-21**: first publication, white variant only.