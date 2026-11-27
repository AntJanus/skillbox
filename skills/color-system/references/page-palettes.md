# Page Palettes — twelve styles for sites and landing pages (light + dark)

Twelve palettes taken from finished page designs, each built around a named visual style. They are for content pages: a blog, a portfolio, a landing page, a one-off report. Each gives the page grounds, two text values, a rule color and one or more accents, in both modes. They do not carry status colors or triads; for an application UI use [app-themes.md](app-themes.md) or [palettes.md](palettes.md).

Most pair with a specific type treatment and lose character without it, so read the one-line description as part of the palette.

| Palette | Leads with | Character |
|---|---|---|
| [Swiss Red](#swiss-red) | light | black on paper and one signal red; nothing else |
| [Risograph](#risograph) | light | fluorescent pink over blue on cream stock, with an overprint navy |
| [Bauhaus](#bauhaus) | light | primary red, yellow and blue on cream, black rules |
| [Synthwave](#synthwave) | dark | neon pink and cyan on midnight purple; a pastel lilac day mode |
| [Solarpunk](#solarpunk) | light | moss green and sun gold on greenhouse cream; a night-garden dark mode |
| [Dark Academia](#dark-academia) | light | parchment, walnut and brass with oxblood links; a lamp-lit dark mode |
| [Art Deco](#art-deco) | light | gold leaf on ivory programme paper by day, on black lacquer by night |
| [Blueprint](#blueprint) | light | a whiteprint by day (blue line on white) and a cyanotype by night (white line on Prussian blue) |
| [Nordic Noir](#nordic-noir) | dark | cold slate and ice blue with one sodium-lamp amber; an overcast light mode |
| [Cinematic](#cinematic) | dark | tungsten amber on near-black, cream titles; a warm paper light mode |
| [Survey Map](#survey-map) | light | topographic sheet: paper, water blue, contour brown, a red route |
| [Deep Space](#deep-space) | dark | sun gold, nebula violet and cyan on a navy void; a pale blue-grey day mode |

**Reading the tables.** `accent (as text)` is the hue as a link or label on the page. `accent-fill` with `on-accent-fill` is a button or block. `band` with `on-band` is a full-width dark section (masthead, footer, hero) that keeps its color in both modes. `rule` is a divider and is not held to a contrast floor.

**What was measured** (all twelve palettes, both modes; the last column is the weakest case)

| Pair | Floor | Lowest measured | Where |
|---|---|---|---|
| `text-primary` on background or surface | 4.5:1 | 8.54:1 | Dark Academia, light |
| `text-secondary` on background or surface | 4.5:1 | 5.50:1 | Solarpunk, light |
| any `(as text)` accent on background or surface | 4.5:1 | 4.83:1 | Bauhaus, light |
| `link` on background or surface | 4.5:1 | 7.50:1 | Cinematic, light |
| `on-accent-fill` on `accent-fill` | 4.5:1 | 5.58:1 | Bauhaus, light |
| `on-band` on `band` | 4.5:1 | 11.77:1 | Solarpunk, light |
| `focus` ring on background | 3:1 | 5.66:1 | Art Deco, light |

---

## Swiss Red

Black on paper and one signal red; nothing else. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f6f5f1` | `#0f0f0f` |
| surface | `#ffffff` | `#181818` |
| text-primary | `#111111` | `#f2f2f2` |
| text-secondary | `#555555` | `#a6a6a6` |
| rule | `#cfcdc6` | `#333333` |
| accent (as text) | `#d0021b` | `#ff4d4d` |
| accent-fill | `#d0021b` | `#d0021b` |
| on-accent-fill | `#ffffff` | `#ffffff` |

## Risograph

Fluorescent pink over blue on cream stock, with an overprint navy. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f5f0e6` | `#15131c` |
| surface | `#ebe3d3` | `#211e2a` |
| text-primary | `#1f2a3d` | `#f1eadd` |
| text-secondary | `#364f6a` | `#b9b1c6` |
| rule | `#1f2a3d` | `#f1eadd` |
| accent (as text) | `#b0126d` | `#ff7ac8` |
| accent-fill | `#0068a8` | `#ff5cba` |
| on-accent-fill | `#ffffff` | `#15131c` |
| band | `#002284` | `#0c0a11` |
| on-band | `#f5f0e6` | `#f1eadd` |

Print inks, for shapes and halftones only, never text: pink `#ff48b0`, blue `#0078bf`, yellow `#ffe800`.

## Bauhaus

Primary red, yellow and blue on cream, black rules. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f4eee2` | `#141414` |
| surface | `#fbf8f1` | `#1f1f1f` |
| text-primary | `#141414` | `#f4eee2` |
| text-secondary | `#4d4a44` | `#b9b3a6` |
| rule | `#141414` | `#f4eee2` |
| accent (as text) | `#c62b1d` | `#ff6a55` |
| accent-fill | `#c62b1d` | `#c62b1d` |
| on-accent-fill | `#ffffff` | `#ffffff` |
| focus | `#1d4aa0` | `#f2b705` |

Shape colors: red `#c62b1d`, yellow `#f2b705`, blue `#1d4aa0` (`#86adff` as text in dark).

## Synthwave

Neon pink and cyan on midnight purple; a pastel lilac day mode. Designed dark-first.

| Role | Light | Dark |
|---|---|---|
| background | `#fbeefe` | `#0b0320` |
| surface | `#ffffff` | `#1b0a40` |
| text-primary | `#26073f` | `#f5ecff` |
| text-secondary | `#56367a` | `#cdbcf2` |
| rule | `#d6b9f2` | `#4b2a8a` |
| accent (as text) | `#b0126b` | `#ff3ea5` |
| link | `#8a0f57` | `#2ee6ff` |
| accent-fill | `#b0126b` | `#ff3ea5` |
| on-accent-fill | `#ffffff` | `#1a0230` |
| accent-2 (as text) | `#006b78` | `#2ee6ff` |
| accent-3 (as text) | `#7a5000` | `#ffd23f` |

## Solarpunk

Moss green and sun gold on greenhouse cream; a night-garden dark mode. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f5eed8` | `#0d1b14` |
| surface | `#fbf7ea` | `#132519` |
| text-primary | `#2c4234` | `#d3dbc4` |
| text-secondary | `#56634f` | `#a3b398` |
| rule | `#d6c9a1` | `#2f4a38` |
| accent (as text) | `#2e6a31` | `#a9d67c` |
| accent-2 (as text) | `#7f5300` | `#f2c14e` |
| accent-fill | `#f2c14e` | `#f2c14e` |
| on-accent-fill | `#2a1f00` | `#2a1f00` |
| band | `#1c3326` | `#182d20` |
| on-band | `#eef1dc` | `#eef1dc` |

## Dark Academia

Parchment, walnut and brass with oxblood links; a lamp-lit dark mode. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f1e7d2` | `#17110d` |
| surface | `#f8f1e1` | `#241a13` |
| text-primary | `#4d3c2e` | `#dccfb4` |
| text-secondary | `#6b5645` | `#b3a185` |
| rule | `#b9a27f` | `#3a2c20` |
| accent (as text) | `#74520c` | `#d6ad55` |
| link | `#7a2320` | `#e2bf6e` |
| band | `#2b1a14` | `#120c09` |
| on-band | `#f0e2c2` | `#f0e2c2` |

## Art Deco

Gold leaf on ivory programme paper by day, on black lacquer by night. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f3ecdb` | `#0b0e14` |
| surface | `#fbf7ec` | `#131822` |
| text-primary | `#2d2920` | `#ddd3bc` |
| text-secondary | `#574e40` | `#b0a58d` |
| rule | `#c9b48a` | `#4a4230` |
| accent (as text) | `#735310` | `#dcb86c` |
| band | `#11151d` | `#07090d` |
| on-band | `#efe4c8` | `#efe4c8` |
| focus | `#0b5cad` | `#8cc2ff` |

Gold on the band is `#dcb86c` in both modes; decorative gold leaf (rules, sunbursts) is `#b8923f` light, `#c9a256` dark.

## Blueprint

A whiteprint by day (blue line on white) and a cyanotype by night (white line on Prussian blue). Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#e9eff4` | `#0a3160` |
| surface | `#f6f9fb` | `#0c3a6c` |
| text-primary | `#0f2f52` | `#eef6ff` |
| text-secondary | `#33587e` | `#b9d5f0` |
| rule | `#1d5a95` | `#cfe6ff` |
| accent (as text) | `#0a5c9e` | `#8fdcff` |
| accent-2 (as text) | `#b42318` | `#ffa394` |

## Nordic Noir

Cold slate and ice blue with one sodium-lamp amber; an overcast light mode. Designed dark-first.

| Role | Light | Dark |
|---|---|---|
| background | `#e6eaee` | `#0b1016` |
| surface | `#f4f6f8` | `#141c26` |
| text-primary | `#25313e` | `#c3cdd8` |
| text-secondary | `#4b5868` | `#8e9bab` |
| rule | `#c3ccd6` | `#263241` |
| accent (as text) | `#2c4d6f` | `#9cc3e6` |
| accent-fill | `#2c4d6f` | `#9cc3e6` |
| on-accent-fill | `#ffffff` | `#0b1016` |
| accent-2 (as text) | `#8a5412` | `#e0a85a` |

## Cinematic

Tungsten amber on near-black, cream titles; a warm paper light mode. Designed dark-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f5f1e8` | `#0c0c0f` |
| surface | `#fbf8f1` | `#121216` |
| text-primary | `#25231f` | `#efe9dc` |
| text-secondary | `#57524a` | `#aaa396` |
| rule | `#ddd5c3` | `#26262e` |
| accent (as text) | `#8a4f06` | `#e8ae52` |
| accent-fill | `#8a4f06` | `#e8ae52` |
| on-accent-fill | `#fff8ec` | `#1a1206` |
| link | `#364f6a` | `#f0c27a` |

## Survey Map

Topographic sheet: paper, water blue, contour brown, a red route. Designed light-first.

| Role | Light | Dark |
|---|---|---|
| background | `#f2ede0` | `#0e161d` |
| surface | `#faf7ef` | `#152029` |
| text-primary | `#1c1d1a` | `#ece6d6` |
| text-secondary | `#4b4940` | `#b1b8b3` |
| rule | `#d8ccb0` | `#2b3a45` |
| accent (as text) | `#1f5a85` | `#8cc4ea` |
| accent-2 (as text) | `#b0341f` | `#ff8f73` |
| accent-3 (as text) | `#3d6a2c` | `#a6cb8c` |

## Deep Space

Sun gold, nebula violet and cyan on a navy void; a pale blue-grey day mode. Designed dark-first.

| Role | Light | Dark |
|---|---|---|
| background | `#eef1f7` | `#03060f` |
| surface | `#ffffff` | `#0c1633` |
| text-primary | `#26314f` | `#c9d1ec` |
| text-secondary | `#47527a` | `#a3aed3` |
| rule | `#c3cbdc` | `#26356a` |
| accent (as text) | `#855700` | `#ffcf6e` |
| accent-fill | `#855700` | `#ffcf6e` |
| on-accent-fill | `#ffffff` | `#1b1200` |
| accent-2 (as text) | `#4b33c7` | `#b0a3ff` |
| accent-3 (as text) | `#0a6386` | `#86dcff` |
