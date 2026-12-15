# Designwijzigingen voor development

Alle aanpassingen aan het design vanaf commit `c4cb555` (15/12/2026).
Per wijziging: pagina, sectie, wat er verandert en de waarde of het bestand.

<!-- Formaat per regel:
- **[Pagina] › [Sectie]**: wat er verandert. Waarde: … (bestand: …)
-->

## 15/12/2026

- **Home › Hero**: achtergrondfoto 50% donkerder, zodat de witte tekst WCAG AA haalt. Waarde: `filter: brightness(.5)` op `.home-hero__img`; scrim-gradient ongewijzigd. Gemeten contrast tekst/foto (5e percentiel): eyebrow 6.3:1, titel 5.6:1, intro 5.1:1 (desktop, laptop, mobiel). (bestand: `theme/styles.css`)
- **Home › Hero › Zoekbalk**: zoekbalk (Bestemming / Thema / Wanneer) loopt nu van de linker- tot de rechtermarge van de inhoud, gelijk met logo, herotekst en de knop "Maak een afspraak". Vroeger max. 980px breed en gecentreerd. Waarde: `.travel-search { width: calc(min(var(--maxw), 100%) - (var(--pad) * 2)) }`; op mobiel is de aparte breedte `calc(100% - 32px)` geschrapt, zodat ook daar de marge `--pad` geldt. (bestand: `theme/styles.css`)
- **Home › USP-balk onder de hero**: de getallen 01–04 zijn vervangen door icoontjes uit **Phosphor Icons, gewicht Light** (MIT-licentie, phosphoricons.com). Persoonlijk advies = `chats-circle`, 100% op maat = `compass`, Zorgeloos van A tot Z = `lifebuoy`, Ervaren sinds 1976 = `medal`. Inline SVG met `aria-hidden="true"`, 40×40px, kleur `var(--blue)`. De CSS-regel `.usp-strip span` is vervangen door `.usp-strip .usp-icon`. (bestanden: `index.html`, `theme/styles.css`)
- **Hele site › Em-dashes (—) verwijderd**: alle 646 em-dashes zijn weg, in alle pagina's, `scripts/site.js` en `theme/styles.css`. Regels:
  - Breadcrumbs: `Home — Bestemmingen` wordt `Home / Bestemmingen`.
  - Paginatitels (`<title>`): `Amalfikust — Jempi Travel` wordt `Amalfikust | Jempi Travel`.
  - Lijst "Niet inbegrepen" op de voorbeeldreizen: het streepje wordt `✕` (`&#10005;`), naast `✓` bij "Inbegrepen".
  - Tooltips op de reistijdbalk: `Mei — ideaal` wordt `Mei: ideaal`.
  - Korte labels (dagtitels, klimaat, reisnamen): dubbele punt, bv. `Serengeti: safari`, `Tropisch: warm het hele jaar…`, `De grote trek: Serengeti`.
  - Lopende tekst: per zin een komma, een dubbele punt of een nieuwe zin, bv. "Elke reis is een vertrekpunt. Wij maken er…"; tussenzinnen met twee streepjes worden komma's of haakjes.
  - Aankondigingsbalk bovenaan (site.js): `Infoavond 'Verre Reizen 2026' - donderdag 26 juni, 19u in ons kantoor.` (gewoon koppelteken met spaties).
  - Footer (site.js): `© 2026 Jempi Travel. Alle rechten voorbehouden`.
  - Developer: overal waar copy in het CMS staat dezelfde tekst gebruiken; `git diff` van deze wijziging toont elke zin.
- **Bestemmingen › Grid met bestemmingen**: alle kaarten zijn even hoog, in de verhouding 4:5 (staand), zoals de vroegere "tall"-kaarten. Vroeger: deels 1:1, deels 4:5. Waarde: `.dest-card { aspect-ratio: 4 / 5 }` en `.inspo-card { aspect-ratio: 4 / 5 }` (de donkere kaart "Laat je verhalen leiden"). De modifier `.dest-card--tall` heeft geen eigen stijl meer; de klasse in de HTML mag blijven of weg. (bestand: `theme/styles.css`)

## Gevonden, nog niet aangepast

- **Home › Hero › Zoekbalk (mobiel ≤760px)**: de zoekbalk wordt 632px hoog en ligt over de titel en de intro. Oorzaak: `.travel-search label { flex: 1 1 180px }` geeft elk veld in de kolomlayout 180px hoogte.
- **Home › Hero › Zoekbalk (reduced motion)**: met "beweging beperken" aan staat de zoekbalk niet meer gecentreerd. Oorzaak: `.reveal { transform: none !important }` in de reduced-motion-regel overschrijft `translateX(-50%)`.
