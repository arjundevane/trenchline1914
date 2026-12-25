# Trenchline 1914 — Western Front Field Manual

Complete reference for all factions, deployable units, exact Tier 1 stats (with faction doctrine modifiers applied), Tier 3 specializations, High Command Call-Ins, and enemy forces.

This same reference is built directly into the game under **FIELD MANUAL** on the **Faction Select**, **Campaign Map**, and **Pause** screens.

[← Back to README](README.md) · [Support & FAQ](SUPPORT.md) · [Privacy Policy](PRIVACY.md)

**Jump to:** [Core Mechanics](#core-mechanics) · [Faction Doctrines](#faction-doctrines--hq-command-bunkers) · [British Empire](#british-empire-9-tools--units) · [French Republic](#french-republic-9-tools--units) · [German Empire](#german-empire-8-tools--units) · [High Command Call-Ins](#high-command-call-ins-shared-across-factions) · [Enemy Forces](#enemy-forces-compendium)


---

## Core Mechanics

- **Requisitions (`REQ`):** Primary currency earned from enemy kills and wave bonuses. Spent on digging trenches, deploying units, upgrading (`T2` / `T3`), repairing emplacements and the **HQ Command Bunker**, resupplying ammo, and calling in **High Command Call-Ins**.
- **Difficulty Modes:** **Normal** uses the standard `1.0×` Requisitions economy. **Easy** grants **`+50%` Requisitions** (`1.5×`) on starting allotment, enemy kills, and early wave calls (`+38 REQ` instead of `+25 REQ`). Difficulty can be toggled on the Campaign Map header or in Settings.
- **Man Power:** Crew limit consumed by deployed units (refunded when salvaged or destroyed).
- **Dug Trench Bonus:** Always excavate trenches first. Any emplacement placed inside a dug trench takes **-40% damage** and gains **+12% firing range**.
- **HQ Command Bunker Repairs:** When damaged, the HQ Bunker can be reinforced for up to **+3 HQ HP** at a time (`20 REQ/HP` for British Empire, `25 REQ/HP` for French Republic and German Empire).
- **Ammo & Resupply:** `Rifle Pillbox` (`28` rounds T1, `+8`/tier) and `MG Nest / Hotchkiss / MG 08` (`150` rounds T1, `+40`/tier; `+30` with Sustained Cooling) require resupplying with Requisitions when depleted.
- **Tier Upgrades:**
  - **Tier 2:** `+12%` range, `+32%` damage, `~14%` faster fire rate. Cost = `round(REQ × 0.65 × faction_upgrade_mult)`.
  - **Tier 3:** Choose Branch **A** or **B** specialization. Cost = `round(REQ × 1.05 × faction_upgrade_mult)`.
- **Enemy Cover & Ordnance Flush:** Foot soldiers (`Infantryman`, `Wire Sapper`, `Trench Raider`) scramble behind No Man's Land sandbags (`-55%` small-arms dmg) or crouch in place (`-40%` small-arms dmg) when hit by rifle/MG fire. Covered enemies display a brass/gold HP bar border. **Ordnance** (`Flamethrower`, mortars, field guns, AT guns, barrages) and **Mustard Gas** flush them straight out of cover for full damage.

---

## Faction Doctrines & HQ Command Bunkers

| Faction | HQ Bunker | Alliance | Doctrine | Combat Bonus | HQ Repair Rate |
| --- | :---: | --- | --- | --- | --- |
| **British Empire** | <img src="assets/field_manual/hq_british.png" width="96" alt="British HQ Bunker" /> | Entente Powers | **Hold the Line** | Emplacements take **-20%** dmg; repairs cost **25%** vs 35% | `20 REQ / HP` |
| **French Republic** | <img src="assets/field_manual/hq_french.png" width="96" alt="French HQ Bunker" /> | Entente Powers | **Élan & Rapid Barrage** | Mortars, flamethrowers & guns (**ordnance**) reload **+18% faster** | `25 REQ / HP` |
| **German Empire** | <img src="assets/field_manual/hq_german.png" width="96" alt="German HQ Bunker" /> | Central Powers | **Heavy Ordnance** | Ordnance & flame damage **+20%**; upgrades cost **-10%** | `25 REQ / HP` |

---

## British Empire (9 Tools & Units)

*Signature Units: Vickers MG • QF 18-Pdr Shrapnel*

| Icon | Unit (Year) | Placement | Cost (REQ / MP) | T2 / T3 Cost | Stats (Tier 1, Doctrine Applied) | Capabilities & Tier 3 Branches |
| :---: | --- | --- | --- | --- | --- | --- |
| <img src="assets/field_manual/trench_icon.png" width="76" alt="Dig Trench" /> | **Dig Trench** (1914) | Dig Zone | 12 REQ / 0 MP | — | HP 100 • **-40% dmg taken** • **+12% range** • Slow 25% | Excavate interlocking trenches with sandbag parapets first before deploying crewed weapons. |
| <img src="assets/field_manual/weapon_riflePillbox_british_t1.png" width="84" alt="Rifle Pillbox" /> | **Rifle Pillbox** (1914) | Dug Trench | 40 REQ / 3 MP | 26 / 42 REQ | HP 120 • DMG 22.0 • Rate 1.02s • RNG 4.6 • AP 5% • Ammo 28 • Mobile | Reliable infantry garrison for dug trenches. Uses resupplyable rifle ammunition.<br>**T3-A:** *Marksman Team* — 25% 2× Crit + long range<br>**T3-B:** *Trench Shotgunners* — 3-target cone + knockback |
| <img src="assets/field_manual/weapon_barbedWire_british_t1.png" width="84" alt="Barbed Wire" /> | **Barbed Wire** (1914) | No Man's Land | 25 REQ / 1 MP | 16 / 26 REQ | HP 80 • DMG 2.5 • Rate 0.50s • RNG 0.95 • Slow 45% • Static | Slows and bleeds infantry in No Man's Land. Heavy Tanks crush wire; Sappers cut lanes through it.<br>**T3-A:** *Razor Coil* — 65% slow + heavy bleed<br>**T3-B:** *Trip Flares* — Marks targets +20% dmg |
| <img src="assets/field_manual/weapon_vickersMG_british_t1.png" width="84" alt="Vickers MG" /> | **Vickers MG** (1915) | Dug Trench | 110 REQ / 3 MP | 72 / 116 REQ | HP 130 • DMG 4.2 • Rate 0.13s • RNG 5.4 • AP 15% • Slow 22% • Ammo 150 • Mobile | Rapid sustained fire that suppresses and slows advancing squads. Watch barrel heat during long bursts.<br>**T3-A:** *Sustained Cooling* — No overheat + 38% slow<br>**T3-B:** *Incendiary Belt* — High AP + burn DoT |
| <img src="assets/field_manual/weapon_flamethrower_british_t1.png" width="84" alt="Flamethrower" /> | **Flamethrower** (1916) | Dug Trench | 125 REQ / 2 MP | 81 / 131 REQ | HP 145 • DMG 16.0 • Rate 0.42s • RNG 3.0 • AP 45% • Splash 1.35 • Slow 18% • **Ordnance** • Mobile | Close-range cone burning through armor, applying burn DoT, slowing targets, and flushing cover.<br>**T3-A:** *Wide Fuel Spray* — Huge cone + panic slow<br>**T3-B:** *Pressurized Jet* — Long range + melts armor |
| <img src="assets/field_manual/weapon_stokesMortar_british_t1.png" width="84" alt="Stokes Mortar" /> | **Stokes Mortar** (1915) | Dug Trench | 95 REQ / 2 MP | 62 / 100 REQ | HP 110 • DMG 52.0 • Rate 2.30s • RNG 8.2 • AP 55% • Splash 1.35 • **Ordnance** • Mobile | High-arc splash mortar clearing crowded approaches and flushing enemies behind sandbags.<br>**T3-A:** *Creeping Salvo* — 3 staggered shells fanned<br>**T3-B:** *Phosphorus Shells* — 4.5s burning ground zone |
| <img src="assets/field_manual/weapon_qf18pdr_british_t1.png" width="84" alt="QF 18-Pdr Shrapnel" /> | **QF 18-Pdr Shrapnel** (1915) ★ *British Signature* | Dug Trench | 180 REQ / 3 MP | 117 / 189 REQ | HP 155 • DMG 74.0 • Rate 2.35s • RNG 9.4 • AP 45% • Splash 2.15 • Slow 35% • **Ordnance** • Mobile | Wide airburst shrapnel burst with heavy blast radius and strong slowing shock across infantry.<br>**T3-A:** *Airburst Shrapnel* — Massive anti-infantry fan<br>**T3-B:** *High-Explosive* — +45% dmg + armor crack |
| <img src="assets/field_manual/weapon_antiTank6pdr_british_t1.png" width="84" alt="6-Pdr Anti-Tank" /> | **6-Pdr Anti-Tank** (1917) | Dug Trench | 190 REQ / 3 MP | 124 / 200 REQ | HP 135 • DMG 92.0 • Rate 2.10s • RNG 6.8 • AP 85% • Splash 0.45 • **Ordnance** • Mobile | Flat-trajectory armor-piercing tank hunter built to defeat Heavy Tanks.<br>**T3-A:** *Sabot Piercer* — +50% dmg vs heavy tanks<br>**T3-B:** *Canister Shrapnel* — Wide anti-infantry blast |
| <img src="assets/field_manual/weapon_fieldArtillery75_british_t1.png" width="84" alt="75mm Field Gun" /> | **75mm Field Gun** (1916) | Dug Trench | 260 REQ / 4 MP | 169 / 273 REQ | HP 165 • DMG 118.0 • Rate 3.40s • RNG 11.0 • AP 85% • Splash 2.00 • **Ordnance** • Mobile | Long-range heavy field gun delivering devastating barrages across the battlefield.<br>**T3-A:** *Siege Howitzer* — +55% blast + huge shock<br>**T3-B:** *Rapid French 75* — Fast reload + swift shell |

---

## French Republic (9 Tools & Units)

*Signature Units: Canon de 75 • 37mm Mle 1916 TRP  •  All Ordnance reloads **+18% faster***

| Icon | Unit (Year) | Placement | Cost (REQ / MP) | T2 / T3 Cost | Stats (Tier 1, Doctrine Applied) | Capabilities & Tier 3 Branches |
| :---: | --- | --- | --- | --- | --- | --- |
| <img src="assets/field_manual/trench_icon.png" width="76" alt="Dig Trench" /> | **Dig Trench** (1914) | Dig Zone | 12 REQ / 0 MP | — | HP 100 • **-40% dmg taken** • **+12% range** • Slow 25% | Excavate interlocking trenches with sandbag parapets first before deploying crewed weapons. |
| <img src="assets/field_manual/weapon_riflePillbox_french_t1.png" width="84" alt="Rifle Pillbox" /> | **Rifle Pillbox** (1914) | Dug Trench | 40 REQ / 3 MP | 26 / 42 REQ | HP 120 • DMG 22.0 • Rate 1.02s • RNG 4.6 • AP 5% • Ammo 28 • Mobile | Reliable infantry garrison for dug trenches. Uses resupplyable rifle ammunition.<br>**T3-A:** *Marksman Team* — 25% 2× Crit + long range<br>**T3-B:** *Trench Shotgunners* — 3-target cone + knockback |
| <img src="assets/field_manual/weapon_barbedWire_french_t1.png" width="84" alt="Barbed Wire" /> | **Barbed Wire** (1914) | No Man's Land | 25 REQ / 1 MP | 16 / 26 REQ | HP 80 • DMG 2.5 • Rate 0.50s • RNG 0.95 • Slow 45% • Static | Slows and bleeds infantry in No Man's Land. Heavy Tanks crush wire; Sappers cut lanes through it.<br>**T3-A:** *Razor Coil* — 65% slow + heavy bleed<br>**T3-B:** *Trip Flares* — Marks targets +20% dmg |
| <img src="assets/field_manual/weapon_vickersMG_french_t1.png" width="84" alt="Hotchkiss M1914 MG" /> | **Hotchkiss M1914 MG** (1915) | Dug Trench | 110 REQ / 3 MP | 72 / 116 REQ | HP 130 • DMG 4.2 • Rate 0.13s • RNG 5.4 • AP 15% • Slow 22% • Ammo 150 • Mobile | Rapid sustained fire that suppresses and slows advancing squads. Watch barrel heat during long bursts.<br>**T3-A:** *Sustained Cooling* — No overheat + 38% slow<br>**T3-B:** *Incendiary Belt* — High AP + burn DoT |
| <img src="assets/field_manual/weapon_flamethrower_french_t1.png" width="84" alt="Flamethrower" /> | **Flamethrower** (1916) | Dug Trench | 125 REQ / 2 MP | 81 / 131 REQ | HP 145 • DMG 16.0 • Rate **0.36s (+18% ROF)** • RNG 3.0 • AP 45% • Splash 1.35 • Slow 18% • **Ordnance** • Mobile | Close-range cone burning through armor, applying burn DoT, slowing targets, and flushing cover.<br>**T3-A:** *Wide Fuel Spray* — Huge cone + panic slow<br>**T3-B:** *Pressurized Jet* — Long range + melts armor |
| <img src="assets/field_manual/weapon_stokesMortar_french_t1.png" width="84" alt="81mm Trench Mortar" /> | **81mm Trench Mortar** (1915) | Dug Trench | 95 REQ / 2 MP | 62 / 100 REQ | HP 110 • DMG 52.0 • Rate **1.95s (+18% ROF)** • RNG 8.2 • AP 55% • Splash 1.35 • **Ordnance** • Mobile | High-arc splash mortar clearing crowded approaches and flushing enemies behind sandbags.<br>**T3-A:** *Creeping Salvo* — 3 staggered shells fanned<br>**T3-B:** *Phosphorus Shells* — 4.5s burning ground zone |
| <img src="assets/field_manual/weapon_canon37_french_t1.png" width="84" alt="37mm Mle 1916 TRP" /> | **37mm Mle 1916 TRP** (1916) ★ *French Signature* | Dug Trench | 145 REQ / 2 MP | 94 / 152 REQ | HP 140 • DMG 54.0 • Rate **0.97s (+18% ROF)** • RNG 7.6 • AP 72% • Splash 0.55 • Slow 15% • **Ordnance** • Mobile | Lightweight rapid-fire AP trench gun excelling against Trench Raiders and armored thrusts.<br>**T3-A:** *AP Trench Sniper* — Long range + tank shred<br>**T3-B:** *Rapid Breech* — +35% fire rate |
| <img src="assets/field_manual/weapon_antiTank6pdr_french_t1.png" width="84" alt="47mm Anti-Tank" /> | **47mm Anti-Tank** (1917) | Dug Trench | 190 REQ / 3 MP | 124 / 200 REQ | HP 135 • DMG 92.0 • Rate **1.78s (+18% ROF)** • RNG 6.8 • AP 85% • Splash 0.45 • **Ordnance** • Mobile | Flat-trajectory armor-piercing tank hunter built to defeat Heavy Tanks.<br>**T3-A:** *Sabot Piercer* — +50% dmg vs heavy tanks<br>**T3-B:** *Canister Shrapnel* — Wide anti-infantry blast |
| <img src="assets/field_manual/weapon_fieldArtillery75_french_t1.png" width="84" alt="Canon de 75" /> | **Canon de 75** (1916) | Dug Trench | 260 REQ / 4 MP | 169 / 273 REQ | HP 165 • DMG 118.0 • Rate **2.88s (+18% ROF)** • RNG 11.0 • AP 85% • Splash 2.00 • **Ordnance** • Mobile | Long-range heavy field gun delivering devastating rapid barrages across the battlefield.<br>**T3-A:** *Siege Howitzer* — +55% blast + huge shock<br>**T3-B:** *Rapid French 75* — Fast reload + swift shell |

---

## German Empire (8 Tools & Units)

*Signature Units: MG 08 Heavy MG • 17cm Minenwerfer  •  All Ordnance deals **+20% damage**; all upgrades cost **-10%***

> Germany fields its native **17cm Minenwerfer** instead of the British Stokes Mortar.

| Icon | Unit (Year) | Placement | Cost (REQ / MP) | T2 / T3 Cost (-10%) | Stats (Tier 1, Doctrine Applied) | Capabilities & Tier 3 Branches |
| :---: | --- | --- | --- | --- | --- | --- |
| <img src="assets/field_manual/trench_icon.png" width="76" alt="Dig Trench" /> | **Dig Trench** (1914) | Dig Zone | 12 REQ / 0 MP | — | HP 100 • **-40% dmg taken** • **+12% range** • Slow 25% | Excavate interlocking trenches with sandbag parapets first before deploying crewed weapons. |
| <img src="assets/field_manual/weapon_riflePillbox_german_t1.png" width="84" alt="Rifle Pillbox" /> | **Rifle Pillbox** (1914) | Dug Trench | 40 REQ / 3 MP | 23 / 38 REQ | HP 120 • DMG 22.0 • Rate 1.02s • RNG 4.6 • AP 5% • Ammo 28 • Mobile | Reliable infantry garrison for dug trenches. Uses resupplyable rifle ammunition.<br>**T3-A:** *Marksman Team* — 25% 2× Crit + long range<br>**T3-B:** *Trench Shotgunners* — 3-target cone + knockback |
| <img src="assets/field_manual/weapon_barbedWire_german_t1.png" width="84" alt="Barbed Wire" /> | **Barbed Wire** (1914) | No Man's Land | 25 REQ / 1 MP | 15 / 24 REQ | HP 80 • DMG 2.5 • Rate 0.50s • RNG 0.95 • Slow 45% • Static | Slows and bleeds infantry in No Man's Land. Heavy Tanks crush wire; Sappers cut lanes through it.<br>**T3-A:** *Razor Coil* — 65% slow + heavy bleed<br>**T3-B:** *Trip Flares* — Marks targets +20% dmg |
| <img src="assets/field_manual/weapon_vickersMG_german_t1.png" width="84" alt="MG 08 Heavy MG" /> | **MG 08 Heavy MG** (1915) | Dug Trench | 110 REQ / 3 MP | 64 / 104 REQ | HP 130 • DMG 4.2 • Rate 0.13s • RNG 5.4 • AP 15% • Slow 22% • Ammo 150 • Mobile | Rapid sustained fire that suppresses and slows advancing squads. Watch barrel heat during long bursts.<br>**T3-A:** *Sustained Cooling* — No overheat + 38% slow<br>**T3-B:** *Incendiary Belt* — High AP + burn DoT |
| <img src="assets/field_manual/weapon_flamethrower_german_t1.png" width="84" alt="Flamethrower" /> | **Flamethrower** (1916) | Dug Trench | 125 REQ / 2 MP | 73 / 118 REQ | HP 145 • DMG **19.2 (+20% ORD)** • Rate 0.42s • RNG 3.0 • AP 45% • Splash 1.35 • Slow 18% • **Ordnance** • Mobile | Close-range cone burning through armor, applying burn DoT, slowing targets, and flushing cover.<br>**T3-A:** *Wide Fuel Spray* — Huge cone + panic slow<br>**T3-B:** *Pressurized Jet* — Long range + melts armor |
| <img src="assets/field_manual/weapon_minenwerfer_german_t1.png" width="84" alt="17cm Minenwerfer" /> | **17cm Minenwerfer** (1915) ★ *German Signature* | Dug Trench | 175 REQ / 3 MP | 102 / 165 REQ | HP 160 • DMG **134.4 (+20% ORD)** • Rate 2.85s • RNG 8.6 • AP 65% • Splash 2.25 • Slow 25% • **Ordnance** • Mobile | Heavy siege trench mortar firing massive high-explosive mines with huge splash radius, armor crack, and slow.<br>**T3-A:** *25cm Heavy Mine* — Huge crater + +50% dmg<br>**T3-B:** *Phosgene Gas Mine* — Drops 4.5s gas cloud |
| <img src="assets/field_manual/weapon_antiTank6pdr_german_t1.png" width="84" alt="3.7cm TAK Anti-Tank" /> | **3.7cm TAK Anti-Tank** (1917) | Dug Trench | 190 REQ / 3 MP | 111 / 180 REQ | HP 135 • DMG **110.4 (+20% ORD)** • Rate 2.10s • RNG 6.8 • AP 85% • Splash 0.45 • **Ordnance** • Mobile | Flat-trajectory armor-piercing tank hunter built to defeat Heavy Tanks.<br>**T3-A:** *Sabot Piercer* — +50% dmg vs heavy tanks<br>**T3-B:** *Canister Shrapnel* — Wide anti-infantry blast |
| <img src="assets/field_manual/weapon_fieldArtillery75_german_t1.png" width="84" alt="7.7cm Field Gun" /> | **7.7cm Field Gun** (1916) | Dug Trench | 260 REQ / 4 MP | 152 / 246 REQ | HP 165 • DMG **141.6 (+20% ORD)** • Rate 3.40s • RNG 11.0 • AP 85% • Splash 2.00 • **Ordnance** • Mobile | Long-range heavy field gun delivering devastating barrages across the battlefield.<br>**T3-A:** *Siege Howitzer* — +55% blast + huge shock<br>**T3-B:** *Rapid French 75* — Fast reload + swift shell |

---

## High Command Call-Ins (Shared Across Factions)

| Icon | Call-In | Cost | Cooldown | Effect |
| :---: | --- | --- | --- | --- |
| <img src="assets/field_manual/callin_barrage.png" width="48" alt="Creeping Barrage" /> | **Creeping Barrage** | `85 REQ` | `32s` | Drops 7 heavy artillery shells in a sweeping line across No Man's Land, flushing covered enemies and cratering advances. |
| <img src="assets/field_manual/callin_reserve.png" width="48" alt="Over-the-Top Reserves" /> | **Over-the-Top Reserves** | `65 REQ` | `28s` | Dispatches a 4-man rifle squad from HQ to hold a forward sector for 14 seconds and intercept breakthroughs. |
| <img src="assets/field_manual/callin_gas.png" width="48" alt="Mustard Gas" /> | **Mustard Gas** | `75 REQ` | `36s` | Deploys a 2.2-tile toxic cloud for 9 seconds that damages and slows enemy infantry advancing through the zone. |

---

## Enemy Forces Compendium

Enemy uniforms automatically match the opposing side (German feldgrau when playing British or French; British khaki when playing German).

| Enemy (vs Entente) | Enemy (vs German) | Threat Tag | Stats | Capabilities & Counter-Tactics |
| :---: | :---: | --- | --- | --- |
| <img src="assets/field_manual/enemy_infantry_british_f0.png" width="76" alt="Infantryman (vs British)" /> | <img src="assets/field_manual/enemy_infantry_german_f0.png" width="76" alt="Infantryman (vs German)" /> | `INFANTRY` | HP 76 • Speed 0.68 • Armor 0%<br>ATK 4.2 @ 4.5 (2.70s)<br>HQ Breach -1 • Bounty +7 REQ | Standard rifle squads advancing in line. Under small-arms fire they scramble behind field sandbags or crouch in place for damage reduction and toss grenades from cover.<br>**Counter:** Suppress with MG nests, then flush covered squads using Mortars, Flamethrowers, or Field Artillery. |
| <img src="assets/field_manual/enemy_bayonetRusher_british_f0.png" width="76" alt="Bayonet Rusher (vs British)" /> | <img src="assets/field_manual/enemy_bayonetRusher_german_f0.png" width="76" alt="Bayonet Rusher (vs German)" /> | `FAST CHARGE` | HP 56 • Speed 1.02 • Armor 0%<br>ATK 9.0 @ 1.6 (1.35s)<br>HQ Breach -1 • Bounty +9 REQ | Shock troops who sprint straight toward your trenches at high speed. They ignore cover and strike rapidly at close range.<br>**Counter:** Slow their charge with Barbed Wire in No Man's Land, backed by rapid MG fire or Flamethrowers. |
| <img src="assets/field_manual/enemy_trenchRaider_british_f0.png" width="76" alt="Wire Sapper (vs British)" /> | <img src="assets/field_manual/enemy_trenchRaider_german_f0.png" width="76" alt="Wire Sapper (vs German)" /> | `WIRE CUTTER` | HP 95 • Speed 0.74 • Armor 15%<br>ATK 4.8 @ 3.5 (2.50s)<br>HQ Breach -1 • Bounty +13 REQ | Combat engineers who seek out Barbed Wire in their lane to cut gaps for follow-up waves. They also take cover under small-arms fire.<br>**Counter:** Focus Rifle Pillboxes and MGs on sappers before they dismantle your wire funnel. |
| <img src="assets/field_manual/enemy_trenchRaider_british_f0.png" width="76" alt="Trench Raider (vs British)" /> | <img src="assets/field_manual/enemy_trenchRaider_german_f0.png" width="76" alt="Trench Raider (vs German)" /> | `ARMORED` | HP 185 • Speed 0.62 • Armor 30%<br>ATK 10.5 @ 2.2 (1.55s)<br>HQ Breach -2 • Bounty +16 REQ | Heavy shock infantry with 30% armor, high HP, 55% slow resistance, cover-seeking behavior, and heavy trench grenades.<br>**Counter:** Burn through armor with Flamethrowers, splash ordnance (Mortars / Minenwerfer), or AP guns. |
| <img src="assets/field_manual/enemy_heavyTank_british_f0.png" width="88" alt="Heavy Tank (vs British)" /> | <img src="assets/field_manual/enemy_heavyTank_german_f0.png" width="88" alt="Heavy Tank (vs German)" /> | `HEAVY ARMOR` | HP 720 • Speed 0.34 • Armor 52%<br>ATK 7.5 @ 4.2 (1.90s)<br>HQ Breach -4 • Bounty +45 REQ | Armored landship with 52% armor. Crushes Barbed Wire on contact, shells emplacements from range, and inflicts 4 HQ damage on breach.<br>**Counter:** Prioritize with Anti-Tank guns (85% AP), Field Artillery, or upgraded 37mm TRP / 17cm Minenwerfer. |
