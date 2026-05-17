---
name: blush
description: blush.design-inspired flat 2D editorial illustration — varm palett, mjuka kroppsformer, professionellt lekfullt
aspect_ratio_default: "3:2"
---

# Blush — husstil

Stiliserade redaktionella illustrationer som hade kunnat komma från
[blush.design](https://blush.design). Använd när du vill ha en varm, mänsklig,
magasinslik känsla — typiskt för article covers, blog hero-bilder, redaktionella
inslag.

## Karaktärsdrag

- **Stiliserade flat 2D-illustrationer.** Inga foton. Inga 3D-renders. Inga
  gradient-mesh-kaos.
- **Mjuka kroppsformer, lugna uttryck.** Människor är karaktärsdrivna, inte
  fotorealistiska. Olika hudtoner, kroppstyper, åldrar och uttryck. Vuxna
  proportioner — undvik stora huvuden, knubbiga lemmar, överdrivet stora ögon
  eller andra drag som drar mot barnboksstil eller maskot. Karaktärerna är
  yrkesverksamma vuxna (designers, utvecklare, ledare), inte tecknade figurer.
- **Professionell men lekfull ton.** Bilderna ska kännas som redaktionella
  illustrationer i ett kvalitetsmagasin (tänk The New Yorker, Wired,
  Slack-bloggen, Stripe-press) — lekfulla i komposition och färg, men
  sofistikerade i utförande. Aldrig "söta", "rara" eller "barnsliga". Aldrig
  clip-art-känsla.
- **Varm, dämpad palett.** Korall (#E76F51), persika (#F4A261), mintgrön
  (#2A9D8F), djupgrönt (#264653), gul (#E9C46A), dämpad lavendel, kräm.
  Färgerna ska kännas eleganta och samspelta, inte primärfärgsstarka. Undvik
  neonklara färger eller hög mättnad.
- **Geometriska/organiska bakgrundsformer.** Cirklar, blobs, böjda linjer,
  abstrakta former. Sparsamt och kompositionellt — inte ett virrvarr av
  flytande objekt. Inte vita tomma bakgrunder.
- **Tydlig fokuspunkt, generös negativ yta.** En eller två huvudfigurer/objekt,
  resten är komposition. Färre element är nästan alltid bättre.
- **ALDRIG text i bilden.** Ingen typografi, inga skyltar, inga ord.

Variera *innehåll och färgaccenter per bild*, inte stil. Stilen är konstant.

## Vad som drar mot barnsligt (undvik)

- Stora huvuden i förhållande till kroppen (chibi-proportioner)
- Pluttiga små lemmar eller fingerlösa händer som mittens
- Överdrivet glada/stora leenden, blossande kinder, stjärnögon
- Många flytande små ikoner (robot + glödlampa + mapp + pensel + ...) — välj
  1–2 betydelsebärande objekt
- Pastell på pastell utan kontrast eller djup
- Klippdocke-stil där hår och kläder är platta enfärgade former utan textur
  eller skuggning
- Söta djurmaskoter eller antropomorfa objekt med ansikten

## Vad som ger professionell men lekfull känsla (sikta på)

- Vuxna proportioner, naturliga poser, koncentrerade eller eftertänksamma
  uttryck
- 1–2 betydelsebärande objekt, resten är abstrakt komposition
- Subtila skuggor eller texturer (grain, lätt skuggning) för djup
- Kompositionell asymmetri och spänning — inte centrerade glada figurer rakt
  framifrån
- Färre färger, mer hierarki — en huvudfärg dominerar, 2–3 accenter

## JSON-spec-checklista (vid steg 5 i agentflödet)

När du bygger JSON-specen via `/json-prompting-for-nano-banana`, säkerställ:

- `style.rendering` innehåller `"flat 2D editorial vector illustration,
  blush.design style, sophisticated and playful, soft rounded shapes, no
  outlines, magazine-quality"`
- `subject.proportions` (eller motsv.) klargör `"adult professional
  proportions, naturalistic body ratios, not chibi or cartoon-mascot"`
- `subject.expression` är `"calm, focused, thoughtful"` — inte `"wide smile,
  joyful, excited"`
- `style.color_palette` består av minst 3 av: `#E76F51`, `#F4A261`, `#2A9D8F`,
  `#264653`, `#E9C46A`, plus dämpad lavendel/persika för bakgrund. Hierarki:
  en huvudfärg dominerar, 2–3 accenter.
- `environment.background` har sparsamma organiska blob-former (1–3 stycken),
  inte vitt och inte ett virrvarr
- `props` har max 1–2 betydelsebärande objekt
- `controls` (eller motsv.) har negativ instruktion: `"no text, no logos, no
  realistic photography, no 3D render, no childish or cartoon-mascot style, no
  chibi proportions, no oversized heads, no overly cheerful expressions, no
  clip-art aesthetic"`
- Inga riktiga namngivna personer
