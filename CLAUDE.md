# RoM-prototype — archief

De live code van Regels op maat (voor bezoekers: "Digitale zandbak") staat in
`omgevingsdocumentenregister.nl/public/regels-op-maat/`. **Wijzig het daar**, met
de conventies uit de CLAUDE.md van die repo.

**Regels op maat wordt overgedragen aan andere mensen.** Deze repo hoort bij die
overdracht: het realisatieplan legt uit waarom het prototype zo gebouwd is. Schrijf
aanvullingen zo dat iemand zonder voorgeschiedenis ze kan volgen.

## Wat hier staat

- `docs/` — het [realisatieplan](docs/REALISATIEPLAN.md) met besluiten per fase, en
  de ontwerpen.
- `index.html`, `index-dso.html`, `data/`, `lib/`, `tools/` — de statische demo
  (alleen Broekhem 33). Archief; `lib/ocd-regeltekst.js` is een kopie, de bron staat in
  OCD (`ocd-api/assets/ocd-regeltekst.v1.js`).
- `public/` — alleen een 301 naar het register. De laatste losse site staat in
  commit `64b0e27`.

## Deploy

Git-gekoppeld aan Cloudflare Pages: een push naar `main` publiceert `public/`.
Nooit `wrangler pages deploy .` vanuit de root; dat zette op ponsenkaart.nl een
token publiek.
