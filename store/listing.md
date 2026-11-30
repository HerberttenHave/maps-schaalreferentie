# Chrome Web Store: teksten voor de vermelding

Invullen op https://chrome.google.com/webstore/devconsole (eenmalig 5 dollar registratie).
Upload: de nieuwste zip in `dist/` (nu `maps-schaalreferentie-1.2.4.zip`); een nieuwe versie gaat via het tabblad Package. Categorie: Productivity (of Tools). Taal: English.

De extensie en alle teksten hieronder zijn sinds 1.2.4 in het Engels. De koppen in dit bestand zijn Nederlands, wat je plakt is Engels.

## Naam (max 75 tekens, komt uit de manifest)

Maps scale reference

## Korte omschrijving (max 132 tekens, komt uit de manifest)

See how big something is on Google Maps: a place you know (your country, town or island) drawn at the scale of the map.

## Uitgebreide omschrijving

You look at a city on the other side of the world on Google Maps. Or an island, a port, a nature reserve. How big is it really? The scale bar in the corner helps little: "2 km" says not much if you have no feel for 2 km.

This extension draws a shape you do know in the bottom right corner of Google Maps, as a red outline at exactly the scale of the map you are looking at. The outline is transparent and you can drag it over any place on the map.

Add your own country, town or island and it becomes your reference. Zoom in and the outline grows with the map. When it no longer fits, the extension switches to the next smaller reference you have, down to a square of 100, 10 or 1 kilometre and a football pitch. So there is always a size you know next to what you are looking at.

What you can set

- Add any place in the world: a country, continent, region, town or island. Type for example Greenland, South Africa, Europe or Bali. Countries and continents are built in; other places are looked up at OpenStreetMap.
- The Netherlands is built in. With a Dutch address you also get your municipality, district and neighbourhood from the CBS maps (through PDOK), with a dot on your address.
- Save the current map view as a reference of your own: zoom until an area fills the screen and save it.
- Switch references on or off, choose the size of the panel and drag it to where you want it.
- Tap or click the name to select the frame. Then you can drag it over the map and use the arrows to pick a larger or smaller reference yourself.
- No installation, or on your phone? The same reference on a map of its own: https://herberttenhave.github.io/maps-schaalreferentie/web/

Works in the map, satellite and 3D view of Google Maps (approximate in 3D).

Privacy

The extension collects nothing and sends nothing to its maker. The only network traffic is a lookup you start yourself: a place name goes to OpenStreetMap (Nominatim), a Dutch address goes to PDOK (the Dutch government service for geo information). Your address and the outlines of your places stay on your own computer. Settings such as the panel size and saved map views are synced through your Chrome profile, as with any extension.

Sources: Natural Earth (countries and continents), OpenStreetMap, CBS Gebiedsindelingen 2024 and CBS Wijk- en buurtkaart 2024 through PDOK. Google Maps is a trademark of Google LLC; this extension is not affiliated with Google.

## Privacyverklaring (verplicht veld "Privacy practices")

- Single purpose: Shows a scale reference on Google Maps: a place the user knows, drawn at the scale of the map.
- Permission justification "storage": Stores settings and the reference places the user saved.
- Host permission api.pdok.nl / service.pdok.nl: Looks up the address and area outlines when the user enters a Dutch address.
- Data usage: "Location" aanvinken (het adres of de plaatsnaam die de gebruiker zelf invult), met de verklaring dat de data niet wordt verkocht, niet voor andere doelen wordt gebruikt en niet wordt doorgegeven behalve aan PDOK of OpenStreetMap voor de opzoeking.
- Remote code: No.
- Privacy policy URL: https://github.com/HerberttenHave/maps-schaalreferentie/blob/main/store/privacy.md

## Afbeeldingen

- Icoon 128 x 128: `extension/icons/icon128.png` (mag mooier; de store toont dit groot).
- Minstens één screenshot van 1280 x 800, PNG. Twee staan klaar in `store/screenshots/`, met Google Maps in het Engels: `1-netherlands-japan.png` (Nederland naast Japan) en `2-paris-new-york.png` (Parijs als eigen plaats naast New York). Nieuwe maken: `MSR_BROWSER="C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" MSR_PLACE="Paris" MSR_PLACE_URL="https://www.google.com/maps/@40.72,-73.97,10z?hl=en" node tools/screenshot.js <map>` (Google Chrome zelf laadt sinds versie 137 geen uitgepakte extensies meer vanaf de opdrachtregel, Edge wel). Het script schrijft `1-netherlands-japan.png` en `2-own-place.png`. Handmatig kan ook: F12, Ctrl+Shift+M, 1280 x 800, "Capture screenshot".
- Optioneel: promotietegel 440 x 280.

## Zichtbaarheid

Kies "Niet vermeld" (unlisted) als je hem alleen met bekenden wilt delen: alleen wie de link heeft kan installeren, er is geen zoekvermelding. Later omzetten naar openbaar kan altijd.
