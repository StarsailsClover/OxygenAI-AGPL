# OxygenAI Brand File

Referenced by OXYAGPL-1.0 §4A.4 and §4A.10.
Version 1.1 — 2026-12-21

This file governs the visual specification of the Attribution Mark. Where this
file and §4A.4 of the license differ, this file governs the visual
specification and §4A.4 governs the obligation.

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
| SHA-256 | `3031a5bc9803b94dcd737435f6c8e51d21b52d0bf09fe2126c51b72a32c7107d` | `1a2da4e070c6934363b73ab006413fa29bac31a228cd44b7a6bf78bea50ffe75` |

The device is a double-ring form: an outer ovoid ring and inner ring cut by a
crescent gap. It is the "double-ring device" of §4A.4.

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
  §4A.4 states the same floor; below it the ring gap closes visually.
- **Clear space: at least one quarter of the mark's height on every side.**
  No text, icon, border, or other mark may enter that zone.
- Scale proportionally. Do not stretch, squash, skew, rotate, crop, or
  redraw any part of the mark.

## 4. Required attribution strings

Where §4A.4 requires the Attribution Mark, the string immediately adjacent to
the device must be, verbatim, one of:

- `Powered by OxygenAI`
- `Includes software by OxygenAI Lab`

No other wording satisfies §4A.4. In headless products the string must appear
in the version output, in the help text, and in the README. The string takes
the text colour of its own context; it need not match the device fill.

## 5. Prohibited uses

As §4A.5 provides, the mark must not be used as or within a product name,
icon, package name, domain name, social handle, or store listing title; must
not imply sponsorship, endorsement, certification, partnership, or
affiliation; must not be used as a badge, button, or seal; and must not be
registered as a trademark, domain, or application name. The full list is in
§4A.5 and is not repeated here.

## 6. Verification

```sh
sha256sum OxygenAILogo-white.svg OxygenAILogo-dark.svg
# expect:
# 3031a5bc9803b94dcd737435f6c8e51d21b52d0bf09fe2126c51b72a32c7107d  OxygenAILogo-white.svg
# 1a2da4e070c6934363b73ab006413fa29bac31a228cd44b7a6bf78bea50ffe75  OxygenAILogo-dark.svg
```

The digests are also recorded in [`BRAND.sha256`](BRAND.sha256); check it
from the repository root with `sha256sum -c brand/BRAND.sha256`. A copy whose
digest differs is not the published file.

## 7. Status of this file

This file is published by the Licensor and licensed for reuse only as
required to perform §4A.4. It is not itself a trademark registration; the
trademark rights in the word mark and the device mark are asserted and
reserved, and this file makes no statement as to registration in any
jurisdiction.

## 8. Change log

- **1.1 — 2026-12-21**: added `OxygenAILogo-dark.svg` for light surfaces;
  removed the editorial comment block from both SVGs; embedded copyright,
  SPDX, and trademark notice in `<desc>` and `<metadata>`.
- **1.0 — 2026-12-21**: first publication, white variant only.