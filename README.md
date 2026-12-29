# Söhne — binary drop (unofficial)

Söhne by Kris Sowersby / Klim Type Foundry. This repo hosts binaries collected from
the web for quick grabs. Nothing here is the official release and the licence lives
with Klim (https://klim.co.nz/).

Current font version in most files: **1.119** (GSUB/GPOS intact, latin-ext + tabular figures).

## Layout

| Folder | What it is |
| --- | --- |
| `vf/` | 16 static styles, family names `Söhne` / `Söhne Kursiv` (`SohneVF-Roman-*.otf`, `SohneVF-Italic-*.otf`) |
| `single/` | 8 roman styles only, family name `Söhne` (`Sohne-*.otf`) |
| `kingkin/` | `Söhne Kräftig` roman + italic |
| `variable/` | Extrafett instance cut from the official 2.001 VF roman/italic (689 glyphs, wght 200–900 axis baked to 900) |
| `klimtest/` | Klim's own Test cut (70 glyphs, name prefixed "Test"), Buch … Extrafett |

## Installing

Double-click an OTF, or drop the folder into `~/Library/Fonts`. For the web use
`@font-face` with `font-weight` 200–900 to match the style you picked.

## Notes

* `Kraftig` / `KraftigKursiv` come from a different source than the rest (1.108 vs 1.119),
  so their metrics are a hair off the others.
* `klimtest/` has no tidy names — rename if you care.
* Italic files keep the family `Söhne Kursiv` so roman + italic install side by side.
