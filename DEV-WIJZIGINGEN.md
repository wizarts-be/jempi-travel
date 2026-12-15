# Designwijzigingen voor development

Alle aanpassingen aan het design vanaf commit `c4cb555` (15/12/2026).
Per wijziging: pagina, sectie, wat er verandert en de waarde of het bestand.

<!-- Formaat per regel:
- **[Pagina] › [Sectie]**: wat er verandert. Waarde: … (bestand: …)
-->

## 15/12/2026

- **Home › Hero**: achtergrondfoto 50% donkerder, zodat de witte tekst WCAG AA haalt. Waarde: `filter: brightness(.5)` op `.home-hero__img`; scrim-gradient ongewijzigd. Gemeten contrast tekst/foto (5e percentiel): eyebrow 6.3:1, titel 5.6:1, intro 5.1:1 (desktop, laptop, mobiel). (bestand: `theme/styles.css`)
- **Home › Hero › Zoekbalk**: zoekbalk (Bestemming / Thema / Wanneer) loopt nu van de linker- tot de rechtermarge van de inhoud, gelijk met logo, herotekst en de knop "Maak een afspraak". Vroeger max. 980px breed en gecentreerd. Waarde: `.travel-search { width: calc(min(var(--maxw), 100%) - (var(--pad) * 2)) }`; op mobiel is de aparte breedte `calc(100% - 32px)` geschrapt, zodat ook daar de marge `--pad` geldt. (bestand: `theme/styles.css`)
- **Home › "Waarom je droomreis boeken met Jempi Travel?"** (vervangt de USP-balk onder de hero en de versie met de getallen 01–04): reden van de klant: de opbouw met grote getallen 01–04 in vier kolommen is dezelfde als op reizenmeyers.be. Nieuwe opbouw:
  - Links de eyebrow "Waarom Jempi" en de titel (t-h2, "Jempi Travel?" cursief); de titel blijft op desktop staan tijdens het scrollen (`position: sticky; top: 140px`).
  - Rechts de vier redenen in een raster van 2×2. Elke reden heeft een icoon in een ronde beige badge (64px, icoon 30px, kleur `--choc`), daaronder titel (t-h4) en tekst (16px, `--choc-80`). Geen getallen, geen lijnen.
  - Iconen uit **Phosphor Icons, Light** (MIT, phosphoricons.com): Zorgeloos van A tot Z = `lifebuoy`, Bijzondere bestemmingen = `globe-hemisphere-west`, Kennis & ervaring = `medal`, De persoonlijke toets = `chats-circle`. Inline SVG met `aria-hidden="true"`.
  - Teksten: die van de klant, ongewijzigd, op één em-dash na ("tropische rust: wij bezorgen…").
  - ≤980px: titel boven de redenen (2 kolommen). ≤560px: 1 kolom.
  - Klassen: `.why`, `.why__grid`, `.why__head`, `.why__list`, `.why__item`, `.why__icon`. `.usp-strip` is geschrapt. (bestanden: `index.html`, `theme/styles.css`)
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
- **Bestemming (alle detailpagina's) › USP-strook "Waarom Jempi" (nieuw)**: korte versie van de vier USP's van de homepage, onderaan elke bestemmingspagina tussen "Andere reizen" en de CTA-band met foto. Bewust kort, omdat ze op elke detailpagina staat; de volledige teksten blijven op de homepage. Op staging staat op de detailpagina's nog de oude, lange versie met 01–04 en een em-dash: die vervangen door deze strook.
  - Eén rij van vier items. Per item: blauw icoon links (30px, `--blue`), rechts de titel (display-font, `clamp(17px, 1.4vw, 19px)`, `--choc`) met daaronder één korte zin (14.5px, `--choc-80`). Geen eyebrow, geen getallen, geen lijnen tussen de items.
  - Korte zinnen (uit de tekst van de klant gehaald):
    - Zorgeloos van A tot Z: "Jempi organiseert, jij geniet."
    - Bijzondere bestemmingen: "Van dichtbij tot rond de wereld."
    - Kennis & ervaring: "Reisexperten, elk in hun eigen regio."
    - De persoonlijke toets: "Samen zoeken we de reis die bij jou past."
  - Iconen uit **Streamline Plump, line** (streamlinehq.com), bewust een andere set dan op de homepage: Zorgeloos van A tot Z = `beach`, Bijzondere bestemmingen = `earth-1`, Kennis & ervaring = `star-medal`, De persoonlijke toets = `chat-two-bubbles-oval`. Inline SVG, `stroke="currentColor"`, `aria-hidden="true"`. Licentie CC BY 4.0: vermelding van Streamline nodig (bv. in de footer of colofon), of een Streamline-licentie.
  - Achtergrond cream, lijn erboven (`1px solid var(--choc-08)`), padding `clamp(32px, 4vw, 48px)` boven en onder.
  - ≤980px: 2×2. ≤560px: 1 kolom.
  - Sectie: `<section class="usp-mini bg-cream" id="waarom">`. Klassen: `.usp-mini`, `.usp-mini__list`, `.usp-mini__item`, `.usp-mini__title`. Best één herbruikbaar blok in het CMS, zodat het op elke bestemming hetzelfde is. (bestanden: `bestemming-*.html`, `theme/styles.css`)

- **Home › Hero › Zoekbalk (mobiel ≤760px), bugfix**: de zoekbalk werd 632px hoog en lag over de titel en de intro, omdat `.travel-search label { flex: 1 1 180px }` in de kolomlayout elk veld 180px hoog maakte. Nu op mobiel `.travel-search label { flex: 0 0 auto; }`: elk veld is zo hoog als zijn inhoud. (bestand: `theme/styles.css`)
- **Home › Hero › Zoekbalk (reduced motion), bugfix**: met "beweging beperken" aan stond de zoekbalk niet gecentreerd, omdat `.reveal { transform: none !important }` de `translateX(-50%)` overschreef. Nu gecentreerd zonder transform: `left: 0; right: 0; margin-inline: auto;` (breedte ongewijzigd). De regels `.travel-search.reveal { transform: translate(-50%, 22px) }` en `.travel-search.reveal.is-in { transform: translateX(-50%) }` zijn geschrapt; de gewone `.reveal`-animatie doet de rest. (bestand: `theme/styles.css`)
