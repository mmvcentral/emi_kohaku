# TRANSLATION.md — Emi_K

This file holds **translation tables and original non-English text** from the character sources. The project readme does not contain translation tables (per documentation rules).

## Audit summary

- **Japanese / other non-English in comments:** None found in `emi_kohaku.def`, `Emi_K.cmd`, `Emi_K.cns`, `Emi_K_common.cns`, `super_bg.cns`, or `Emi_K.air` (searched for CJK comment lines).
- **Comment language:** Mostly English, including standard Elecbyte MUGEN CMD/CNS header comments and Kohaku’s inline notes.
- **Line-level “translations”:** Not required; there was no foreign-language comment text to convert.

## Reserved table format

If you later add palettes, story text, or comments in another language, use:

| File | Line or section | Original text | English meaning |
|------|-----------------|---------------|-----------------|
| *(example)* | | | |

## Glossary (move names ↔ internal command names)

These are **English labels** in both thereadme and sources; listed here for modders mapping `Emi_K.cmd` command names to the player-facing names in the author movelist.

| CMD command name | Common display name |
|------------------|---------------------|
| `Blade` | Volant Blade (ground) / Lightning Fang (air, state 1500) |
| `Skylight X/Y/Z` | Skylight (light/medium/heavy) |
| `Aurora X/Y/Z` | Aurora (ground) / Zephyr / Wind Blade (air variants 1600–1620) |
| `Fang` | Tempest Fang |
| `Sadao` | Sadao — Demon Fist |
| `Blade EX` | Dire Thunder (air EX, state 2500) or Brave Blade chain context |
| `Skylight EX` | Blazing Dance |
| `Aurora EX` | Frigid Waltz (ground) / Zephyr Blade (air EX, state 2600) |
| `Sadao EX` | Satan — Abaddon |
| `Vitan` | Holy Vitan (Soul Trigger) |
| `Emilia` | Emilia the Hero (Climax) |
| `Alas Ramus` | Alas=Ramus — Critical Strike (Climax) |

*Internal state numbers are documented in README.md under system architecture.*
