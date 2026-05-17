# kreativa

Cover-illustratör-agent för uxare.design. Genererar blush.design-stilade covers via
`nano-banana-pro`-skillen (Google Gemini 3 Pro Image) och uppdaterar artikelns
frontmatter med `coverImage` + `coverAlt` i både sv- och en-versionen.

## Beroenden

Kräver följande skills i Claude Code:

- `nano-banana-pro` (anthropic-skills)
- `json-prompting-for-nano-banana` (anthropic-skills)

## Förutsätter

Värdprojektets layout matchar uxare-design-web:

- Artiklar i `src/content/articles/{sv,en}/{slug}.mdx`
- Bilder i `public/images/articles/{slug}/cover.webp`
- Frontmatter-fält `coverImage` och `coverAlt`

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

```
Be Claude: "Skapa en cover för artikeln om X"
```

Agenten läser artikeln, bygger en JSON-spec via `/json-prompting-for-nano-banana`,
genererar bilden via `nano-banana-pro`, konverterar till webp och uppdaterar
frontmatter i båda språkversionerna.
