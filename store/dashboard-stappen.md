# Chrome Web Store: stappen in de Developer Dashboard

Dashboard: https://chrome.google.com/webstore/devconsole
Bestanden: nieuwste zip in `dist\` (nu `maps-schaalreferentie-1.2.4.zip`), screenshots in `store\screenshots\`, teksten in `store\listing.md`.

## 1. Item aanmaken

1. Klik rechtsboven op **New item** (Nieuw item).
2. Sleep de nieuwste zip uit `C:\Users\htenh\maps-schaalreferentie\dist\` in het vak, of klik Browse en kies het bestand. Klik **Upload**.
3. Het item opent met vier tabbladen links: Package, Store listing, Privacy, Distribution.

## 2. Store listing

- **Title**: komt uit de manifest (Maps scale reference).
- **Summary**: komt uit de manifest: See how big something is on Google Maps: a place you know (your country, town or island) drawn at the scale of the map.
- **Description**: de tekst onder "Uitgebreide omschrijving" in `store\listing.md` (van "You look at a city..." tot en met de regel over Google LLC).
- **Category**: Productivity > Tools (of Workflow & Planning als Tools ontbreekt).
- **Language**: English.
- **Store icon**: `extension\icons\icon128.png` (vaak al overgenomen uit de zip).
- **Screenshots**: `store\screenshots\1-netherlands-japan.png` en `store\screenshots\2-paris-new-york.png` (1280 x 800, Google Maps in het Engels).
- **Promo tile** en **video**: overslaan.
- **Official URL / Homepage**: https://github.com/HerberttenHave/maps-schaalreferentie
- **Support URL**: https://github.com/HerberttenHave/maps-schaalreferentie/issues
- Klik **Save draft** (rechtsboven).

## 3. Privacy

- **Single purpose**: Shows a place the user knows (a country, town or island) in the bottom right corner of Google Maps, drawn at the scale of the map, so the user can judge the size of what is on screen.
- **Permission justification, storage**: Stores settings (panel size, position, on or off) and the reference places the user saved.
- **Host permission justification** (api.pdok.nl, service.pdok.nl): Looks up the Dutch address the user entered at PDOK (the Dutch government service for geo information) and fetches the outlines of the municipality, district and neighbourhood. Only at the request of the user.
- **Are you using remote code?**: No.
- **Data usage**: alleen **Location** aanvinken (het adres of de plaatsnaam die de gebruiker zelf invult). Daaronder de drie verklaringen aanvinken: niet verkopen, niet voor andere doelen, niet voor kredietwaardigheid of leningen.
- **Privacy policy URL**: https://github.com/HerberttenHave/maps-schaalreferentie/blob/main/store/privacy.md
- Klik **Save draft**.

## 4. Distribution

- **Payment**: Free.
- **Visibility**: **Unlisted** (alleen met de link te vinden). Later kun je dit op Public zetten.
- **Distribution regions**: All regions.
- Klik **Save draft**.

## 5. Indienen

- Rechtsboven **Submit for review**. Laat "Publish automatically after it has passed review" aan staan, dan gaat hij vanzelf live.
- Google's review duurt meestal één tot enkele dagen; je krijgt een e-mail. Daarna staat de link op het tabblad Store listing bovenaan (chromewebstore.google.com/detail/...). Die link is de knop "Toevoegen aan Chrome" voor iedereen.

## Daarna

- De link in `store\whatsapp.md`, de README en de twee concept-mails vervangen door de store-link.
- Nieuwe versie uitbrengen: versienummer in `extension\manifest.json` ophogen, `tools\package.ps1` draaien, op het tabblad Package de nieuwe zip uploaden, opnieuw indienen.

## Nieuwe versie na goedkeuring (1.1.0 is ingediend, 1.2.4 staat klaar)

1. Open het item in de dashboard, tabblad **Package**, klik **Upload new package** en kies de nieuwste zip uit `dist\`.
2. Tabblad **Store listing**: zet **Language** op English, vervang de twee screenshots door de nieuwe uit `store\screenshots\` en plak de Engelse omschrijving uit `store\listing.md`. Tabblad **Privacy**: plak de Engelse teksten uit stap 3 hierboven.
3. **Submit for review**. Een update wordt meestal sneller beoordeeld dan een eerste versie.
