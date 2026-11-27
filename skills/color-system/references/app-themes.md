# App Themes — eight role-complete palettes (light + dark)

Eight web-app themes taken from shipped apps. Each one was built from OKLCH seeds and then solved against its own grounds to WCAG AA, so the hexes below are final values: copy them as they are. They fill the same role contract as the palettes in [palettes.md](palettes.md), with the triad for every color already worked out.

These are character themes. Reach for one when the app has a subject (a game, an archive, a notebook) and the neutral dashboard palettes would read as generic. For a dense data UI, Carbon ([carbon.md](carbon.md)) is still the default.

## Index

| Theme | Character | Reach for it when |
|---|---|---|
| [Tournament Hall](#tournament-hall) | brass on bottle-green felt and pale sage | Game clients, scoreboards, anything that should feel like a club room |
| [Walnut](#walnut) | amber-brown wood tones with a sage accent | Craft, hobby and catalogue apps that want warmth without orange |
| [Cobalt](#cobalt) | deep blue with gold trim and a teal third hue | Competitive or ranked surfaces; the closest of the set to a conventional blue app |
| [Heirloom](#heirloom) | oak green and amber on parchment, violet third hue | Archives, records, family and history apps |
| [Sepia](#sepia) | walnut brown and faded teal on warm cream; cool slate at night | Photo albums and memoir; swings its neutrals cool in dark mode |
| [Orchard](#orchard) | blossom pink with leaf green on a blush-white page | Lighter, friendlier record-keeping; the one pink-led palette here |
| [Journal](#journal) | fountain-pen blue and ochre on cream paper; warm brown "lamplight" dark mode | Diaries, logs, care trackers; dark mode stays warm instead of going grey |
| [Notebook](#notebook) | navy ink and ochre on cream paper; warm brown dark mode | Wikis, notes and long-form reading; ships eight highlighter pairs |

## Reading the tables

- **Roles** holds the neutrals and the hover fills. `surface-sunken` is the ground for wells, table headers and code blocks. `border` is a decorative divider; `border-strong` is the control edge that clears 3:1.
- **Triads** use the same columns as palettes.md: `fill` + `on-fill` for buttons, `subtle` + `subtle-border` + `emphasis` for badges and callouts, `as text` for the hue as a link on the page.
- The third brand hue is `info` in five themes. Heirloom, Sepia and Orchard carry a `tertiary` instead (a third identity color, not a status), so take `info` for those from the palette's own accent or from another library palette.
- Status colors (`error`, `success`, `warning`) ship a fill, a subtle ground, an emphasis label and a text value, but no `on-fill` and no `subtle-border`. The fill is the same in every theme by design. When a status fill needs a label, use white in light mode and the theme's `background` in dark mode; the measured floor for that is in the table below.

## What was measured

Every pair below was computed from the published hexes for all eight themes in both modes. The last column is the weakest case.

| Pair | Floor | Lowest measured | Where |
|---|---|---|---|
| `text-primary` on any of the four grounds | 4.5:1 | 9.54:1 | Notebook, dark |
| `text-secondary` on any of the four grounds | 4.5:1 | 5.07:1 | Heirloom, light |
| `on-fill` on `fill` (primary, accent, third hue) | 4.5:1 | 4.62:1 | Journal, light |
| `emphasis` on `subtle` (all six colors) | 4.5:1 | 6.14:1 | Tournament Hall, light |
| `as text` on background, surface or surface-sunken | 4.5:1 | 4.60:1 | Cobalt, light |
| `border-strong` on background or surface | 3:1 | 3.01:1 | Journal, light |
| status `fill` against `surface` (dots, bars, icons) | 3:1 | 3.83:1 | Walnut, light |
| white label on a status `fill`, light mode | 4.5:1 | 4.63:1 | Tournament Hall, light |
| `background` as label on a status `fill`, dark mode | 4.5:1 | 5.83:1 | Notebook, dark |

The reverse label choices fail: white on a dark-mode status fill reaches 2.38:1 at worst, and the page background on a light-mode status fill 3.44:1.

---

## Tournament Hall

Brass on bottle-green felt and pale sage. Game clients, scoreboards, anything that should feel like a club room.

| Role | Light | Dark |
|---|---|---|
| background | `#dde2da` | `#0b1d17` |
| surface | `#eaede6` | `#11291f` |
| surface-elevated | `#eaede6` | `#11291f` |
| surface-sunken | `#d0d8cd` | `#183629` |
| border | `#a3b2a2` | `#2e5443` |
| border-strong | `#828078` | `#69716c` |
| text-primary | `#0f271e` | `#ece9dd` |
| text-secondary | `#394f43` | `#b4c3b6` |
| primary-hover | `#c5a04e` | `#d4af5d` |
| accent-hover | `#366e44` | `#9fd3a9` |
| info-hover | `#356391` | `#9cc9f7` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#b98f33` | `#1b1405` | `#f7eacf` | `#dbc8a2` | `#664700` | `#6a4f0b` |
| accent | `#488055` | `#ffffff` | `#ddf2e0` | `#b7d3bb` | `#285935` | `#2e663c` |
| info | `#4675a4` | `#ffffff` | `#dcedff` | `#b5cde7` | `#275077` | `#305e8b` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#973f38` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#226929` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#825000` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#c99d3e` | `#1b1405` | `#392c0d` | `#5e4a1e` | `#e8c67e` | `#dfba63` |
| accent | `#87c293` | `#0b1d17` | `#1f3423` | `#37563d` | `#a5daaf` | `#8ec899` |
| info | `#85b6e9` | `#0b1d17` | `#1e2f41` | `#364f6a` | `#a3cffe` | `#8bbcef` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Walnut

Amber-brown wood tones with a sage accent. Craft, hobby and catalogue apps that want warmth without orange.

| Role | Light | Dark |
|---|---|---|
| background | `#e4ddd3` | `#1b130e` |
| surface | `#eee9e1` | `#261a13` |
| surface-elevated | `#eee9e1` | `#261a13` |
| surface-sunken | `#d6cdc0` | `#33241a` |
| border | `#ae9f8c` | `#58422f` |
| border-strong | `#897c6e` | `#706762` |
| text-primary | `#2a1b12` | `#f2e8da` |
| text-secondary | `#5a4637` | `#c7b39c` |
| primary-hover | `#c58d47` | `#d59c56` |
| accent-hover | `#396c52` | `#a1d1b6` |
| info-hover | `#3b638c` | `#a1c8f2` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#b97b2f` | `#1a0f05` | `#fce7d0` | `#e2c5a4` | `#6f4100` | `#774510` |
| accent | `#4b7e63` | `#ffffff` | `#def1e6` | `#b8d2c3` | `#2b5841` | `#2d6046` |
| info | `#4c759f` | `#ffffff` | `#deedfe` | `#b8cde4` | `#2c5073` | `#315981` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#923b34` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#1c6425` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#7e4b00` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#c98a3a` | `#1a0f05` | `#3e290f` | `#644622` | `#f4bf82` | `#e6ae5f` |
| accent | `#8abfa2` | `#1b130e` | `#203328` | `#395445` | `#a7d8bd` | `#90c6a8` |
| info | `#8ab5e3` | `#1b130e` | `#202f3f` | `#394f67` | `#a7cff8` | `#90bce9` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Cobalt

Deep blue with gold trim and a teal third hue. Competitive or ranked surfaces; the closest of the set to a conventional blue app.

| Role | Light | Dark |
|---|---|---|
| background | `#dde4ee` | `#0a1626` |
| surface | `#eaeff6` | `#10223a` |
| surface-elevated | `#eaeff6` | `#10223a` |
| surface-sunken | `#cdd8e7` | `#172f4e` |
| border | `#9fb1c9` | `#2f4d75` |
| border-strong | `#7e8288` | `#636c7e` |
| text-primary | `#0d1f38` | `#e7eef8` |
| text-secondary | `#384e6e` | `#aebfd6` |
| primary-hover | `#375eab` | `#74a1f3` |
| accent-hover | `#895b00` | `#eabd66` |
| info-hover | `#006f74` | `#82d4d9` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#2f6bd0` | `#ffffff` | `#dbecff` | `#b4cbf6` | `#284a8c` | `#1d4c9a` |
| accent | `#9b6c00` | `#ffffff` | `#fbe9c9` | `#e0c79b` | `#6c4400` | `#805200` |
| info | `#118186` | `#ffffff` | `#d4f2f3` | `#a9d4d6` | `#005a5e` | `#00666c` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#973f38` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#236a2a` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#845100` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#5f93e0` | `#06101e` | `#1d2d4b` | `#354c78` | `#a1cbff` | `#93b8f4` |
| accent | `#daa843` | `#0a1626` | `#3c2a03` | `#624810` | `#f1c36d` | `#e1af4a` |
| info | `#64c3c8` | `#0a1626` | `#103436` | `#235659` | `#88dbdf` | `#6ac9ce` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Heirloom

Oak green and amber on parchment, violet third hue. Archives, records, family and history apps.

| Role | Light | Dark |
|---|---|---|
| background | `#fbf6ec` | `#0f1612` |
| surface | `#fffdf8` | `#171e1a` |
| surface-elevated | `#ffffff` | `#202724` |
| surface-sunken | `#f2ece0` | `#09100d` |
| border | `#dcd7cd` | `#323a36` |
| border-strong | `#928d84` | `#616a66` |
| text-primary | `#241f14` | `#e7edea` |
| text-secondary | `#696356` | `#a1afa8` |
| primary-hover | `#366e44` | `#9fd3a9` |
| accent-hover | `#945300` | `#f6b56d` |
| tertiary-hover | `#68548c` | `#ccb9f1` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#488055` | `#ffffff` | `#ddf2e0` | `#b7d3bb` | `#285935` | `#346c42` |
| accent | `#a76400` | `#ffffff` | `#ffe6cb` | `#e7c39d` | `#753d00` | `#8c4b00` |
| tertiary | `#7a659e` | `#ffffff` | `#eee7fe` | `#cfc4e4` | `#544273` | `#665189` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#9c443c` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#2f7434` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#8a5700` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#87c293` | `#0f1612` | `#1f3423` | `#37563d` | `#a5daaf` | `#8ec899` |
| accent | `#e7a04c` | `#0f1612` | `#412707` | `#694417` | `#fdbc73` | `#eea753` |
| tertiary | `#baa4e2` | `#0f1612` | `#31293f` | `#514666` | `#d2bff8` | `#c0abe9` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Sepia

Walnut brown and faded teal on warm cream; cool slate at night. Photo albums and memoir; swings its neutrals cool in dark mode.

| Role | Light | Dark |
|---|---|---|
| background | `#fff5e3` | `#101418` |
| surface | `#fffcf3` | `#181c20` |
| surface-elevated | `#ffffff` | `#22262a` |
| surface-sunken | `#fbead5` | `#0b0f13` |
| border | `#e3d5c4` | `#34383d` |
| border-strong | `#998d7d` | `#63686d` |
| text-primary | `#2b1c06` | `#e8ebef` |
| text-secondary | `#726048` | `#a4acb4` |
| primary-hover | `#845334` | `#ebb89a` |
| accent-hover | `#246b73` | `#93d0d8` |
| tertiary-hover | `#804d6b` | `#e7b2cf` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#976445` | `#ffffff` | `#fbe6db` | `#e1c4b3` | `#6c4126` | `#815031` |
| accent | `#387d85` | `#ffffff` | `#d9f0f3` | `#b1d2d5` | `#17575d` | `#216970` |
| tertiary | `#935e7c` | `#ffffff` | `#fae4ef` | `#dfc1d0` | `#693c56` | `#7e4a68` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#9c443c` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#2f7434` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#8a5700` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#dba382` | `#101418` | `#3c291d` | `#624635` | `#f1bea0` | `#e1a988` |
| accent | `#7abec6` | `#101418` | `#193235` | `#305458` | `#9ad7de` | `#80c5cd` |
| tertiary | `#d79dbd` | `#101418` | `#3b2632` | `#604353` | `#eeb8d5` | `#dda3c3` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Orchard

Blossom pink with leaf green on a blush-white page. Lighter, friendlier record-keeping; the one pink-led palette here.

| Role | Light | Dark |
|---|---|---|
| background | `#fef4f3` | `#171216` |
| surface | `#fffcfc` | `#1f1a1e` |
| surface-elevated | `#ffffff` | `#292328` |
| surface-sunken | `#f5eae9` | `#110c11` |
| border | `#ded5d4` | `#3c363b` |
| border-strong | `#958d8c` | `#6c656b` |
| text-primary | `#261d1c` | `#eee9ed` |
| text-secondary | `#6c605f` | `#b2a7b0` |
| primary-hover | `#924067` | `#fba7cb` |
| accent-hover | `#466c2f` | `#abd297` |
| tertiary-hover | `#356391` | `#9cc9f7` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#a55179` | `#ffffff` | `#ffe0ee` | `#ebbbcf` | `#773053` | `#8e3d65` |
| accent | `#577e41` | `#ffffff` | `#e1f1da` | `#bdd2b2` | `#375822` | `#446a2c` |
| tertiary | `#4675a4` | `#ffffff` | `#dcedff` | `#b5cde7` | `#275077` | `#32618e` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#9c443c` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#2f7434` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#8a5700` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#eb90b9` | `#171216` | `#422231` | `#6b3c51` | `#ffadd2` | `#f297bf` |
| accent | `#96c07f` | `#171216` | `#24331b` | `#3f5433` | `#b1d89d` | `#9cc685` |
| tertiary | `#85b6e9` | `#171216` | `#1e2f41` | `#364f6a` | `#a3cffe` | `#8bbcef` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

## Journal

Fountain-pen blue and ochre on cream paper; warm brown "lamplight" dark mode. Diaries, logs, care trackers; dark mode stays warm instead of going grey.

| Role | Light | Dark |
|---|---|---|
| background | `#f8f2e2` | `#2a2418` |
| surface | `#fffaf0` | `#352d1e` |
| surface-elevated | `#fffaf0` | `#352d1e` |
| surface-sunken | `#efe6cf` | `#3e3524` |
| border | `#cdbf9c` | `#54492f` |
| border-strong | `#8f8c84` | `#7e766d` |
| text-primary | `#2a2621` | `#f0e6cc` |
| text-secondary | `#5f5645` | `#c4b89c` |
| primary-hover | `#355da9` | `#9ac4ff` |
| accent-hover | `#865c00` | `#e7bd6f` |
| info-hover | `#006f74` | `#82d4d9` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#466fbd` | `#ffffff` | `#dbecff` | `#b4cbf6` | `#284a8c` | `#335aa6` |
| accent | `#996d00` | `#ffffff` | `#f9e9cc` | `#dec79f` | `#6a4500` | `#7f5500` |
| info | `#118186` | `#ffffff` | `#d4f2f3` | `#a9d4d6` | `#005a5e` | `#006c72` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#9c443c` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#2f7434` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#8a5700` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#83b0ff` | `#2a2418` | `#1d2d4b` | `#354c78` | `#a1cbff` | `#89b7ff` |
| accent | `#d7a94f` | `#2a2418` | `#3b2b08` | `#614918` | `#eec476` | `#deaf56` |
| info | `#64c3c8` | `#2a2418` | `#103436` | `#235659` | `#88dbdf` | `#6ac9ce` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

**Six inks** — one identity color per person, pet or project, each solved for both modes. `ink` works as text on the page and as a fill under `on-ink`; `deep` is the pressed or hover state.

| Ink | Light ink | Light on-ink | Light deep | Dark ink | Dark on-ink | Dark deep |
|---|---|---|---|---|---|---|
| cobalt | `#1f3fdb` | `#ffffff` | `#142a9e` | `#94b1ff` | `#0a1042` | `#5573ee` |
| magenta | `#bb0073` | `#ffffff` | `#870a55` | `#ff8cd1` | `#3a0520` | `#e5589f` |
| teal | `#006c6e` | `#ffffff` | `#005153` | `#5ac2c1` | `#001e1e` | `#3da8a8` |
| amber | `#974d00` | `#ffffff` | `#703700` | `#e6a665` | `#2a0c00` | `#cc8d4c` |
| violet | `#7a41af` | `#ffffff` | `#592e81` | `#cb9ffb` | `#1f0634` | `#b186e1` |
| forest | `#037031` | `#ffffff` | `#005021` | `#7dc18c` | `#001e05` | `#64a873` |

Lowest measured: `ink` as text on background or surface 5.56:1, `on-ink` on `ink` 6.22:1.

## Notebook

Navy ink and ochre on cream paper; warm brown dark mode. Wikis, notes and long-form reading; ships eight highlighter pairs.

| Role | Light | Dark |
|---|---|---|
| background | `#fbf7ec` | `#2b251a` |
| surface | `#fffdf6` | `#342d1f` |
| surface-elevated | `#fffdf6` | `#342d1f` |
| surface-sunken | `#f1e8d0` | `#3c3425` |
| border | `#d6c9a6` | `#4f4631` |
| border-strong | `#948f82` | `#7f766b` |
| text-primary | `#2a2621` | `#ede2c8` |
| text-secondary | `#625948` | `#baae93` |
| primary-hover | `#143981` | `#a6d5ff` |
| accent-hover | `#815800` | `#e6bd78` |
| info-hover | `#2f6590` | `#98caf6` |

**Light triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#234a95` | `#fffaf0` | `#dbecff` | `#b4cbf6` | `#284a8c` | `#1c3a78` |
| accent | `#93690d` | `#ffffff` | `#f9e9cf` | `#dec7a3` | `#694500` | `#7e5500` |
| info | `#4077a3` | `#ffffff` | `#daeeff` | `#b3cee7` | `#215176` | `#2c628d` |
| error | `#ad524a` | — | `#ffe6e2` | — | `#8c352f` | `#9c443c` |
| success | `#3e8343` | — | `#e0f5e0` | — | `#1e6626` | `#2f7434` |
| warning | `#9a6500` | — | `#fdecd4` | — | `#7b4800` | `#8a5700` |

**Dark triads**

| Color | fill | on-fill | subtle | subtle-border | emphasis | as text |
|---|---|---|---|---|---|---|
| primary | `#a9c2f2` | `#14213d` | `#1d2d4b` | `#354c78` | `#a1cbff` | `#a9c2f2` |
| accent | `#d6a95b` | `#1a120a` | `#3b2b0d` | `#60491f` | `#edc47e` | `#dcaf61` |
| info | `#80b7e7` | `#1a120a` | `#1c3041` | `#335069` | `#9ed1fc` | `#86beee` |
| error | `#e6867b` | — | `#45221f` | — | `#ffaca0` | `#fb988d` |
| success | `#72b875` | — | `#1b351c` | — | `#98df9a` | `#85cc87` |
| warning | `#d09945` | — | `#3d290a` | — | `#f8bf6c` | `#e4ac59` |

**Eight highlighter pairs** — a ground and its label, for tags, sticky notes and colored blocks. Use the pairs together; a label is only measured against its own ground.

| Highlighter | Light ground | Light label | Dark ground | Dark label |
|---|---|---|---|---|
| yellow | `#ffd84d` | `#2b2300` | `#7c6100` | `#fff2bf` |
| lime | `#b6e35a` | `#1d2a00` | `#46740f` | `#efffd0` |
| sky | `#7cc4ff` | `#031e36` | `#1b68a0` | `#ddf1ff` |
| pink | `#ff9db1` | `#3a0614` | `#a02f52` | `#ffe3ea` |
| violet | `#b1a4ff` | `#17103f` | `#4a3fb0` | `#ede9ff` |
| teal | `#3fd1bc` | `#022b25` | `#0e6b60` | `#d3fff7` |
| orange | `#ffa94d` | `#2a1600` | `#8a4a00` | `#ffebd2` |
| sand | `#ebd7a8` | `#2b2210` | `#5a4a28` | `#f5e8c8` |

Lowest measured: label on its ground 5.12:1.
