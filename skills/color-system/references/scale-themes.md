# Scale Themes — a brand scale plus neutrals (light + dark)

Twenty-one themes that are defined the way component libraries take a theme: one 10-step brand scale (0 lightest, 9 darkest), a 10-step dark-mode neutral scale, and a handful of light-mode surface values. They drop straight into Mantine's `colors` tuples, and into any system that reads a numbered scale.

They are lighter than the role-complete themes in [app-themes.md](app-themes.md): **none ships status colors or triads.** Take `success` / `warning` / `error` from a role-complete palette of the same temperature, or build them with [build-your-own.md](build-your-own.md), and solve each against this theme's grounds before using it.

| Set | Themes | What it adds |
|---|---|---|
| [Skin set](#skin-set--fifteen-themes) | 15 | Loud, decorative identities for launchers, games and consumer surfaces |
| [Instrument set](#instrument-set--score-rosewood-silver) | 3 | An accent scale and a page tint over the library's stock neutrals |
| [Signed-value set](#signed-value-set--glass-amber-terminal-ledger) | 3 | `gain` / `loss` roles for money, deltas and scores |

---

## Skin set — fifteen themes

| Theme | Character |
|---|---|
| Arcade Cabinet | hot pink on cobalt-tinted glass; midnight-blue dark |
| Big Wheel | pink on cream with purple ink |
| Blades | lime green on grey-green |
| Channel Grid | sky blue on near-white |
| Corkboard | pinned-note red on cork cream |
| Cross Bar | light blue on cool blue-grey |
| Jukebox | signal red on cream |
| Live Tiles | flat magenta on pure white |
| Night Drive | neon magenta on blush; midnight-purple dark |
| Orbit | cyan on sand; deep-space dark |
| Pocket | olive, a four-shade handheld screen |
| Quest Menu | royal blue on parchment |
| Retro Desktop | teal on system grey, after 90s desktops |
| Spotlight | violet on lavender-grey |
| Text Mode | DOS blue on grey |

**How the scales map to roles**

| Role | Light | Dark |
|---|---|---|
| background | `body` (table below) | dark 7 |
| surface | `#ffffff` | dark 6 |
| surface-elevated | `#ffffff` | dark 5 |
| border | `border` | dark 4 |
| text-primary | `text` | dark 0 |
| text-secondary | `dimmed` | dark 2 |
| primary fill | brand 7, white label | brand 4, **dark 7 label** |
| primary as text / link | brand 7 | brand 4 |

**Brand scales**

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Arcade Cabinet | `#ffeaf4` | `#ffd0e5` | `#ffa6cd` | `#ff78b3` | `#ff4d9a` | `#f01e84` | `#d4106f` | `#b30a5c` | `#8c0848` | `#650535` |
| Big Wheel | `#fff1f8` | `#ffdcee` | `#ffbadf` | `#ff8fcb` | `#ff62b6` | `#f0379f` | `#d7208b` | `#c2127a` | `#98095c` | `#6b0541` |
| Blades | `#f1fbe8` | `#dcf6c4` | `#c2ee9b` | `#a4e46d` | `#84d940` | `#5cc218` | `#47a312` | `#2f7d0c` | `#235f0a` | `#184207` |
| Channel Grid | `#ecf8fd` | `#cdeafa` | `#a6dcf7` | `#78caf3` | `#4cbaf0` | `#28acee` | `#1295d8` | `#0b72a6` | `#095a85` | `#07425f` |
| Corkboard | `#fdf0ed` | `#f9d9d2` | `#f3b9ac` | `#ec9484` | `#e56f58` | `#d94f36` | `#be3d27` | `#9c2f1e` | `#7a2417` | `#581a10` |
| Cross Bar | `#ebf7ff` | `#d0ecff` | `#a6dcff` | `#74c6ff` | `#44aaf5` | `#2589e0` | `#1b6ec2` | `#1a579c` | `#164380` | `#112f5c` |
| Jukebox | `#fff0ee` | `#fdd8d3` | `#f9b4ab` | `#f48a7e` | `#ee6556` | `#e0392b` | `#c52a1d` | `#a51f12` | `#821810` | `#5c110b` |
| Live Tiles | `#fff0f8` | `#ffd9ee` | `#ffb3dc` | `#ff85c6` | `#ff56ac` | `#f43f9a` | `#ea1a85` | `#d80073` | `#98005a` | `#6b003f` |
| Night Drive | `#ffeaf6` | `#ffc9e8` | `#ff9fd8` | `#ff73c8` | `#ff4db9` | `#f02aa6` | `#d01589` | `#a80f6e` | `#820b56` | `#5a063b` |
| Orbit | `#e6fbff` | `#c3f3fb` | `#95e8f6` | `#63daef` | `#3cc9e4` | `#1fb0cd` | `#168fae` | `#0f6f8a` | `#0b566d` | `#083f51` |
| Pocket | `#f1f5e1` | `#e3ebc3` | `#d0dca0` | `#bccd7f` | `#a6bb60` | `#8aa14a` | `#6d8838` | `#4e6a2a` | `#3a5220` | `#273a16` |
| Quest Menu | `#eef2ff` | `#dae2ff` | `#bac8ff` | `#97abff` | `#7a92ff` | `#5a73f0` | `#4059d6` | `#2f43b4` | `#22338c` | `#172362` |
| Retro Desktop | `#f0f2ff` | `#dde1ff` | `#c3caff` | `#a9b3fb` | `#9aa6f8` | `#6e7beb` | `#4150cf` | `#1b22a2` | `#0e1274` | `#080b50` |
| Spotlight | `#eeedff` | `#dcdaff` | `#bfbbff` | `#a29cff` | `#8a82ff` | `#6a54f0` | `#5444d8` | `#4333b8` | `#34278f` | `#261c6b` |
| Text Mode | `#e6ffff` | `#ccffff` | `#a6ffff` | `#80ffff` | `#55ffff` | `#00bbbb` | `#0070b0` | `#0000aa` | `#000088` | `#000066` |

**Dark neutral scales**

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Arcade Cabinet | `#f2f4ff` | `#d5daf5` | `#aab2dd` | `#7d86bb` | `#3a4283` | `#232a64` | `#141a47` | `#0a0d2b` | `#070920` | `#04051a` |
| Big Wheel | `#f4effd` | `#d3c9ec` | `#b0a4d4` | `#6f6397` | `#413766` | `#2d2550` | `#201a3d` | `#150f2e` | `#0e0a20` | `#07041a` |
| Blades | `#f1f5ef` | `#cfd8c9` | `#a9b6a1` | `#6b7a63` | `#3a4534` | `#2b3427` | `#202820` | `#151b13` | `#0e130c` | `#080b07` |
| Channel Grid | `#f0f5f7` | `#cbd7dc` | `#a3b4bc` | `#5f747e` | `#36454c` | `#283339` | `#1f282d` | `#161d21` | `#0f1417` | `#090c0e` |
| Corkboard | `#f7eddc` | `#e3d5bd` | `#c4b49a` | `#8f7d65` | `#5a4a38` | `#443628` | `#34291e` | `#251c14` | `#1a130d` | `#110c08` |
| Cross Bar | `#eef3fb` | `#cbd6ea` | `#a2b1cb` | `#64769a` | `#364563` | `#27334f` | `#1b2540` | `#111830` | `#0a1024` | `#050917` |
| Jukebox | `#f8f0fc` | `#e0d1ee` | `#bda8d6` | `#8d76ac` | `#57467f` | `#3d2f63` | `#2c2150` | `#1d1639` | `#140f2a` | `#0b0719` |
| Live Tiles | `#ffffff` | `#e5e5e5` | `#b8b8b8` | `#8c8c8c` | `#454545` | `#2e2e2e` | `#1f1f1f` | `#050505` | `#030303` | `#010101` |
| Night Drive | `#f6eeff` | `#dccdf2` | `#bba5de` | `#7f64a3` | `#4b3570` | `#33224f` | `#24143b` | `#170a2b` | `#0f0620` | `#090315` |
| Orbit | `#e9f1fb` | `#cbd8e8` | `#9db0cc` | `#6a7fa3` | `#33466a` | `#1d2b4a` | `#101a33` | `#070b19` | `#050813` | `#03050c` |
| Pocket | `#f3ecff` | `#dccff2` | `#bfaedc` | `#8a76b0` | `#4d3d73` | `#3b2d5c` | `#2f2349` | `#241a38` | `#1a1228` | `#110b1b` |
| Quest Menu | `#f5f7ff` | `#d5dbf7` | `#b6c0f0` | `#6f7cc0` | `#36408a` | `#232c72` | `#161d58` | `#0c113d` | `#080c2c` | `#04061c` |
| Retro Desktop | `#eef0f8` | `#cdd2e6` | `#a8b0d0` | `#6a7396` | `#454c68` | `#363c56` | `#2b3048` | `#222639` | `#191c2b` | `#101220` |
| Spotlight | `#f3f4fb` | `#d3d5e8` | `#adb1cf` | `#6e739a` | `#434869` | `#323655` | `#252842` | `#181a30` | `#101224` | `#0a0b18` |
| Text Mode | `#ffffff` | `#55ffff` | `#aaaaaa` | `#7a7aff` | `#5555ff` | `#2020d0` | `#0000c0` | `#0000aa` | `#000088` | `#000066` |

**Light surfaces**

| Theme | body | text | dimmed | border |
|---|---|---|---|---|
| Arcade Cabinet | `#e9efff` | `#12163a` | `#46507f` | `#b9c6f0` |
| Big Wheel | `#fff7ea` | `#1d1236` | `#5a4a78` | `#e4d3bf` |
| Blades | `#eef2ee` | `#14210d` | `#4b5c40` | `#c9d2c5` |
| Channel Grid | `#f4f9fc` | `#10222d` | `#475d6b` | `#c9dde8` |
| Corkboard | `#fbf5e8` | `#2a1d12` | `#6b5638` | `#d9c9a8` |
| Cross Bar | `#edf4fb` | `#0e1f36` | `#42566f` | `#c3d3e6` |
| Jukebox | `#fdf4e3` | `#33191a` | `#6c4743` | `#e8d2b6` |
| Live Tiles | `#ffffff` | `#000000` | `#595959` | `#cfcfcf` |
| Night Drive | `#fdeef8` | `#2a0f3f` | `#6b3f7f` | `#efc3df` |
| Orbit | `#f1e8d2` | `#1b2233` | `#5b5238` | `#cbbd98` |
| Pocket | `#e3e6d6` | `#1d2a15` | `#4f5c40` | `#bcc2a8` |
| Quest Menu | `#f1e3bd` | `#2c1c0b` | `#5f4423` | `#c8ab72` |
| Retro Desktop | `#c0c0c0` | `#0a0a0a` | `#3c3c3c` | `#808080` |
| Spotlight | `#eef0fb` | `#15162f` | `#50537a` | `#cdd0ea` |
| Text Mode | `#c0c0c0` | `#0a0a20` | `#3a3a68` | `#808080` |

**What was measured** (all fifteen themes; the last column is the weakest case)

| Pair | Floor | Lowest measured | Where |
|---|---|---|---|
| `text` on `body` or white | 4.5:1 | 10.72:1 | Text Mode, light |
| `dimmed` on `body` or white | 4.5:1 | 5.64:1 | Pocket, light |
| brand 7 as text on `body` | 4.5:1 | 4.57:1 | Blades, light |
| white label on brand 7 | 4.5:1 | 5.04:1 | Live Tiles, light |
| dark 0 on dark 7 or dark 6 | 4.5:1 | 11.40:1 | Retro Desktop, dark |
| dark 2 on dark 7 or dark 6 | 4.5:1 | 5.13:1 | Text Mode, dark |
| brand 4 as text on dark 7 or dark 6 | 4.5:1 | 4.55:1 | Corkboard, dark |
| dark 7 label on brand 4 | 4.5:1 | 5.38:1 | Corkboard, dark |

A white label on the dark-mode fill fails in all fifteen (best 3.17:1, worst 1.23:1). Brand 4 is a light, neon step, so its label is the dark body color. A library that defaults filled buttons to white text needs that overridden (Mantine: `autoContrast`).

---

## Instrument set — Score, Rosewood, Silver

Three themes that change only the accent and the page tint. Text, borders and surfaces stay the component library's stock neutrals, which is what makes them cheap to add to an existing app.

| Theme | Character | Fill (light / dark) | Page tint light | Page tint dark |
|---|---|---|---|---|
| Score | near-black ink on a cool grey page, like printed music | step 7 `#161a21` / step 6 `#4e5663` | `#f6f7f9` | `#161a21` |
| Rosewood | amber on a warm off-white page, like a fretboard | step 7 `#b45309` / step 7 `#b45309` | `#fcf8f3` | `#1e1915` |
| Silver | flute blue on a cool off-white page | step 7 `#1d5fa8` / step 7 `#1d5fa8` | `#f5f8fb` | `#151a21` |

**Brand scales**

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Score | `#f6f7f9` | `#eef0f3` | `#dde1e6` | `#c3c9d1` | `#a7b0bd` | `#8d949e` | `#4e5663` | `#161a21` | `#11151b` | `#0b0e12` |
| Rosewood | `#fff8eb` | `#fff3e0` | `#fde3b8` | `#f9c98a` | `#f0a050` | `#e08a2e` | `#c96f12` | `#b45309` | `#8a3f00` | `#6b3100` |
| Silver | `#eef5fd` | `#e8f1fb` | `#cfe1f6` | `#a9c9ee` | `#6ea8e8` | `#4a8bd6` | `#2f73c0` | `#1d5fa8` | `#164a84` | `#10325a` |

Score's ink is near black, so two things differ from the other two. Its dark-mode fill is step 6, a lighter slate, because step 7 is the page itself. And its links are not ink: they use Silver's blue, `#1d5fa8` in light mode and `#a9c9ee` in dark. Score also replaces the stock dark neutrals with a cooled scale:

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Score dark neutrals | `#d5dbe3` | `#b4bcc8` | `#8f98a6` | `#5d6573` | `#3b424d` | `#2c333d` | `#1f242c` | `#161a21` | `#11151b` | `#0b0e12` |

Measured: a white label on the fill clears 4.5:1 in all six cases (lowest 5.02:1, Rosewood light), and Score's link clears it on the page in both modes (lowest 6.02:1). Two dark-mode fills sit close to their page: Score at 2.36:1 and Silver at 2.71:1, under the 3:1 a control edge needs. The label still identifies the button, but give those two a visible border if the button has no label.

---

## Signed-value set — Glass, Amber Terminal, Ledger

Three themes for interfaces full of signed numbers. Each carries `gain` and `loss` as text colors with their own subtle grounds, plus a `surface-selected` ground for the active row or nav item. Gain and loss are still hue-only signals: pair every signed figure with a sign and an arrow.

| Theme | Character |
|---|---|
| Glass | navy and blue under frosted panels, over a drifting blue, violet and teal field |
| Amber Terminal | amber phosphor on black; amber ink on paper by day |
| Ledger | green-ruled accounting paper; green ink on slate at night |

**Roles**

| Role | Glass light | Glass dark | Amber Terminal light | Amber Terminal dark | Ledger light | Ledger dark |
|---|---|---|---|---|---|---|
| background | `#f4f7fd` | `#050914` | `#fbf6ea` | `#0a0a0a` | `#f4f7f0` | `#0f1712` |
| surface | `#f9fbff` | `#0e162b` | `#fffdf7` | `#141210` | `#fbfdf8` | `#16211a` |
| surface-elevated | `#ffffff` | `#0f1830` | `#ffffff` | `#1f1b16` | `#ffffff` | `#1e2b22` |
| surface-selected | `#e3ebff` | `#142152` | `#fff8e1` | `#3d2800` | `#e6f4ea` | `#082412` |
| border (3:1 control edge) | `#62656f` | `#8a8d98` | `#8c7a55` | `#8a6a1a` | `#7d9180` | `#5f7a66` |
| text-primary | `#131722` | `#d1d4dc` | `#3b2a00` | `#ffb000` | `#1d2b1f` | `#e3efe5` |
| text-secondary | `#454a58` | `#b6bac6` | `#6b5320` | `#c78a00` | `#4a5e4c` | `#9cb3a1` |
| link | `#1a43bd` | `#a9c1ff` | `#8a5a00` | `#ffcc66` | `#1f6b3a` | `#7fd19b` |
| gain | `#005a50` | `#3dbfaf` | `#1f7a3a` | `#4ade80` | `#1f6b3a` | `#6fd08c` |
| loss | `#a11d2a` | `#ff8a86` | `#b42318` | `#ff6b6b` | `#a3262a` | `#ff7b72` |
| gain-subtle | `#e0f4f1` | `#12302d` | `#e3f3e6` | `#0f2416` | `#e2f1e5` | `#13281b` |
| loss-subtle | `#fde8ea` | `#3a1d22` | `#fbe4e1` | `#2c1212` | `#f8e3e2` | `#2f1716` |
| primary fill | brand 6 | brand 3 | brand 8 | brand 5 | brand 6 | brand 3 |

**Brand scales**

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Glass | `#e3ebff` | `#c2d3ff` | `#94b2ff` | `#7099ff` | `#4a7bff` | `#2962ff` | `#1e53e5` | `#1848cc` | `#143db3` | `#0f2f8a` |
| Amber Terminal | `#fff8e1` | `#ffecb3` | `#ffe082` | `#ffd54f` | `#ffca28` | `#ffb000` | `#d99100` | `#a86f00` | `#7a5000` | `#4d3200` |
| Ledger | `#e6f4ea` | `#c3e6cd` | `#9dd6ae` | `#6fc28a` | `#43ac68` | `#2b8f50` | `#1f6b3a` | `#17522c` | `#0f3a1f` | `#082412` |

**Dark neutral scales**

| Theme | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Glass | `#d1d4dc` | `#b6bac6` | `#9598a1` | `#787b86` | `#50535e` | `#2a3350` | `#16203a` | `#0a1124` | `#050914` | `#03060d` |
| Amber Terminal | `#ffb000` | `#f0a500` | `#d99600` | `#c78a00` | `#8a6a1a` | `#3a3020` | `#26211a` | `#0a0a0a` | `#060606` | `#030303` |
| Ledger | `#e3efe5` | `#c8dacb` | `#b0c7b4` | `#9cb3a1` | `#5f7a66` | `#2f4235` | `#22332a` | `#0f1712` | `#0a100c` | `#050806` |

**Glass's field.** Glass draws translucent panels over a two-stop gradient with three blurred color blobs. The roles above are the solid values; the field is: gradient `#f4f7fd` → `#e1e8f5` light, `#050914` → `#0a1124` dark; blobs `#5f93ff` · `#a186ff` · `#47cdbd` at 35% peak opacity light, `#2f6bff` · `#7b4dff` · `#12b8a8` at 30% dark; panels white at 70% light, `#0f172c` at 68% dark; menus and dialogs at 94%. Stronger blobs pushed links, gain and loss text under their floors where text sat on the bare field, so treat those opacities as the ceiling.

**What was measured** (all three themes, both modes; the last column is the weakest case)

| Pair | Floor | Lowest measured | Where |
|---|---|---|---|
| `text-primary` on background, surface or elevated | 4.5:1 | 7.63:1 | Amber Terminal, dark |
| `text-secondary` on background, surface, elevated or selected | 4.5:1 | 4.70:1 | Amber Terminal, dark |
| `link` on background, surface or elevated | 4.5:1 | 5.50:1 | Amber Terminal, light |
| `gain` on background, surface, elevated or its subtle ground | 4.5:1 | 4.67:1 | Amber Terminal, light |
| `loss` on background, surface, elevated or its subtle ground | 4.5:1 | 5.41:1 | Amber Terminal, light |
| `border` on background or surface | 3:1 | 3.11:1 | Ledger, light |
| background color as label on the primary fill | 4.5:1 | 5.72:1 | Glass, light |

A white label works on the light-mode fills and fails on all three dark-mode fills (worst 1.83:1), so label fills with the background color in dark mode, as the last row measures.
