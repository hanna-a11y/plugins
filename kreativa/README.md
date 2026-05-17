# kreativa

Bild-illustratör-agent för Claude Code. Genererar bilder (covers, hero-bilder,
OG/social, illustrationer, banners…) via `nano-banana-pro`-skillen (Google
Gemini 3 Pro Image) och hjälper dig placera resultatet där det ska vara.

Projekt-agnostisk: läser valfri projekt-config för defaults och frågar dig om
resten (path, format, stil).

## Beroenden

Kräver följande skills i Claude Code:

- `nano-banana-pro` (anthropic-skills)
- `json-prompting-for-nano-banana` (anthropic-skills)

## Installation

Från marketplace-repot (`hanna-a11y/plugins`):

```
/plugin marketplace add hanna-a11y/plugins
/plugin install kreativa@uxare-plugins
```

Eller lokalt:

```
/plugin marketplace add /path/till/plugins
/plugin install kreativa@uxare-plugins
```

## Användning

Be Claude om en bild — agenten triggar på allt från cover och hero till OG-
bild eller illustration:

```
"Skapa en cover för artikeln om X"
"Jag behöver en hero-bild för landningssidan"
"Generera en OG-bild för det här blogginlägget"
```

Agenten frågar vad som behövs och fyller i defaults från projekt-configen
om sådan finns.

## Stilar (presets)

Pluginet kommer med en eller flera namngivna stilar i `presets/`:

- **`blush`** — varm flat 2D editorial illustration, mjuka kroppsformer,
  dämpad palett. Lämplig för article covers och redaktionellt innehåll.

Lägg gärna till egna preset-filer i `presets/` när du vill ha en återkommande
stil. Formatet är en `.md`-fil med frontmatter (`name`, `description`,
`aspect_ratio_default`) följt av stilanvisningar och en JSON-spec-checklista.

## Projekt-config (valfri)

Vill du slippa svara på samma frågor varje gång i ett projekt — lägg till en
`kreativa`-sektion i projektets `CLAUDE.md`:

```
## kreativa
- defaultStyle: blush
- defaultAspectRatio: "3:2"
- outputDir: "public/images/{slug}/"
- defaultFilename: "cover"
- outputFormat: png
- convertScript: "node scripts/png-to-webp.mjs {input} 85"
```

Alternativt en JSON-fil i `.claude/kreativa.json` med samma fält. Alla fält
är valfria — agenten frågar om de som saknas.

### Exempel: uxare.design-konfig

Uxare-projektet använder:

```
## kreativa
- defaultStyle: blush
- defaultAspectRatio: "3:2"
- outputDir: "public/images/articles/{slug}/"
- defaultFilename: "cover"
- outputFormat: png
- convertScript: "node scripts/png-to-webp.mjs {input} 85"
```

Och svarar "ja, uppdatera frontmatter i båda språkversionerna" på agentens
sista fråga (steg 9) — då skriver agenten in `coverImage` och `coverAlt` i
både `src/content/articles/sv/{slug}.mdx` och `en/{slug}.mdx`.

### Exempel: scratch-projekt utan config

Be om en bild — agenten frågar om path, format och stil. Genererar PNG.
Frågar om någon fil ska uppdateras (säg nej och kopiera pathen själv).

## Arbetsflöde (vad agenten gör)

1. Förstår behovet (vad bilden ska vara, motiv, känsla).
2. Läser projekt-config om den finns.
3. Frågar om path, format, aspect ratio där config inte räcker.
4. Frågar (eller läser) vilken stil — listar tillgängliga presets.
5. Bygger en JSON-spec via `/json-prompting-for-nano-banana`.
6. Genererar bilden via nano-banana-pro.
7. Konverterar format om configen säger det.
8. Visar bilden inline och frågar om iteration.
9. Frågar om någon fil ska uppdateras med pathen.

## Agentminne

Agenten har persistent minne i `.claude/agent-memory/kreativa/` (projekt-
scoped, versionshanterat). Den lär sig dina stilpreferenser, vilka motiv som
återkommer, och vilka prompts som funkar bra. Lägg egna referensbilder i
`.claude/agent-memory/kreativa/style-references/` så använder agenten dem
som `--input` till nano-banana-pro.
