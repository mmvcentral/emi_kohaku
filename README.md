# Emi_K — Emi Yusa (arranged)

**MUGEN version:** 1.0  
**Author:** Kohaku  
**Internal name:** `Emi_K` (display name “Emi”)

## Character and story (English)

This character is **Emilia Justina (Emi Yusa)** from *The Devil Is a Part-Timer!* (*Hataraku Maou-sama!*), as she appears in the wider franchise including **Dengeki Bunko Fighting Climax Ignition**. This build is **not** a faithful port of the arcade/console movelist: Kohaku designed a **custom system** centered on **Awakening**, **Awakening Points (AP)**, **Spirit Points (SP)**, and **Overlimit** resource rules.

**Storyline touchpoints (setting):** Emi is the **Hero of Ente Isla** who pursued the Demon King through the gate to modern Japan. In Mugen she keeps that heroic identity (win quotes reference Ente Isla, **Alas=Ramus**, and her double life working on Earth). Sadao Maou appears as an **assist**/install-style mechanic for Demon Fist and climax-related routes.

## Documentation index

| Document | Purpose |
|----------|---------|
| [docs/log.md](docs/log.md) | Release history, future notes, special thanks, author contact |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Translation tables; glossary of CMD names vs move names; audit note |

## System architecture (fight mode)

### File roles

| File | Role |
|------|------|
| `emi_kohaku.def` | Character manifest: SFF/SND/AIR/CMD/CNS paths, localcoord, palettes. |
| `Emi_K.cmd` | Command definitions and `Statedef -1` routing (supers, EX, specials, movement, normals). |
| `Emi_K.cns` | Character data (`[Data]`, velocities), all fight states, helpers, **state -2** globals (AP/SP/awakening), climaxes, EX drives. |
| `Emi_K_common.cns` | Engine common states (movement, guards, get-hit, jump, run, air dash state **110**, etc.). |
| `Emi_K.air` | Animation definitions and crop boxes (`Clsn2`). |
| `super_bg.cns` | Super **background / portrait / fullscreen FX** helpers (e.g. states around **20100** — palette and “super finish” color routing). |

### State machine overview

- **Normals:** Standing/crouch/jump punches chain through states **200–220**, **400–420**, **600–620** (see `Emi_K.cmd`).
- **Run / hop:** Forward run **100**, back hop **105–106**, forward jump cancel from run supported in common states.
- **Air dash:** `FF` in air → state **110**; `Var(14)` gates usage; **Holy Vitan** (`Var(49)`) lengthens dash speeds (see `Emi_K_common.cns` state 110 `VelSet` branches).
- **Throw:** State **800** / **810** (forward/back with `z` near opponent).
- **Guard cancel counter:** State **950**; costs **1000 power** normally or **100 AP** in Awakening (`Var(46) = 1`, `Var(45)`).

**Awakening (“Max mode”):** Press **A** with enough AP → state **6000**. On burst frame (`AnimElem = 3`), `Var(46)` becomes **1** (awake), **50 AP** is spent, optional **SP/visual meter** gains, power refund rules apply, and a small **HitDef** can connect. **Cooldown** is handled via helper **6003**. Leaving awakening: **A** again from state **6005** route in CMD (vulnerable exit per author readme — see [docs/log.md](docs/log.md) for designer notes).

**Persistent variables (high level, from `Emi_K.cns` state -2 and CMD):**

| Var | Role (summary) |
|-----|----------------|
| **45** | AP gauge; builds on deal/receive damage; spent on awakening burst, guard counter (awake), EX/climax AP costs; decays when hitting in awakening. |
| **46** | Awakening flag (0 = off, 1 = on). |
| **47** | SP stock (segments; cap **6** in design doc). |
| **48** | Assist/timer-style gauge (**360** ticks baseline) gating **Sadao** helpers (`NumHelper(1401)` etc.). |
| **49** | **Holy Vitan** timer / buff flag (also branches FX and air-dash scaling). |

**Overlimit (design):** While awake, **EX** and **Climax** can pay **AP** instead of power at higher numeric cost, and some routes **refund** the other resource (Power ↔ AP) depending on move — mirroring the author’s description in the archived readme (see mechanics section below).

### Specials and representative states

| Player name (movelist) | Approx. states | Notes |
|------------------------|----------------|-------|
| Volant Blade | **1000** (+ helper **1001** guard) | Ground *D,F, attack*. |
| Skylight | **1100 / 1110 / 1120** | DP-style; wake-up usable from liedown window in CMD. |
| Aurora | **1200 / 1210 / 1220** | Ground *D,B, attack*. |
| Tempest Fang | **1300** | *B,D,DB, attack*. |
| Sadao — Demon Fist | **1400** (+ helpers **1401**, **1410**, etc.) | Needs assist gauge; unlocks follow-up rules for **Satan** moves. |
| Lightning Fang | **1500** | Air *D,F, attack*. |
| Wind Blade / Zephyr (air) | **1600 / 1610 / 1620** | Air *D,B, attack*. |

### EX drives (examples)

| Move | Typical state | Resource (design) |
|------|---------------|-------------------|
| Brave Blade | **2000** | 1000 Power or **150 AP** awake + Power refund branch. |
| Blazing Dance | **2100** | Skylight EX motion. |
| Frigid Waltz | **2200** | Aurora EX (ground). |
| Satan — Abaddon | **2400** | Sadao EX; assist + hit/block gate like climax routes. |
| Dire Thunder (air EX) | **2500** | Air **Blade EX** motion. |
| Zephyr Blade (air EX) | **2600** | Air **Aurora EX** motion. |

### Soul Trigger and climaxes

- **Holy Vitan:** State **3000**; requires **3 SP** (`Var(47)`), consumes SP; buffs specials (damage, invuln, range, projectile negate on **Tempest Fang**, etc. — see author movelist in [docs/log.md](docs/log.md) context or source triggers on `Var(49)`).
- **Emilia the Hero:** State **4000**; **D,F,D,F, attack**; `Var(46)` chooses Power vs **350 AP** branch in CMD.
- **Alas=Ramus — Critical Strike:** State **4100**; **D,B,D,B, attack**.

### `super_bg.cns` (presentation layer)

Helper states **20100+** drive **super portrait** animation selection from **root `StateNo`** (e.g. 2000/2100/2110/3000/3100/4000), **PalFX** for lightshow / **super finish** tinting. This is **cosmetic and pause/UI** support, not hitbox logic.

## Skills vs animations and counterplay

- **Normals and specials** map 1:1 to `[Begin Action …]` entries in `Emi_K.air`; hitboxes use **Clsn2** in AIR and **HitDef** times tied to `AnimElem` in CNS. To counter a move, check **startup** (first active `HitDef` element), **hit type** (high/low in HitDef `ground.type`), and **recovery** (`AnimTime` / state transitions).
- **Skylight** lines grant **more invulnerability** when **Holy Vitan** is active (`Var(49)`) — stronger reversals during buff.
- **Tempest Fang** under **Holy Vitan** is coded to **pass through projectiles** (author design); zoning characters must bait it with spacing or invulnerable opener.
- **Air dash** is limited (consumed per airtime via `Var(14)`); anti-air or intercept low profiles punishes predictable approach.
- **Awakening** drains **AP on successful hits**; passive play without landing hits eventually forces **Var(45) ≤ 0** → **Var(46)** cleared in state -2. Opponent can **respect burst** and block/parry the **6000** activation hit to reduce payoff.
- **Assist-locked routes:** If `Var(48) < 360` or Sadao helpers are active, **D,D, attack** lines may fail — pressure **before** gauge completion or **during** recovery of Demon Fist lines.
- **Guard cancel:** Only on standing/crouch guard states **150/152** with correct **F+aa / B+aa** — staggered lows/highs can beat fuzzy OS depending on opponent character.

---

## License and attribution

**Character content** (sprites, audio, SFF/SND, gameplay) is **Kohaku’s work**; redistribution should follow the author’s wishes and the thread where Emi_K was released. Contact and credits: [docs/log.md](docs/log.md).

The **README.md** and **`docs/*.md`** files in this folder are **supplementary documentation**. They are licensed under **Creative Commons Attribution 4.0 International** ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) unless Kohaku specifies otherwise for these text files. To attribute: credit **Kohaku** as the Emi_K author and link to the contact section in `docs/log.md`.
