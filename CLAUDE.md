# Blijvenofgaan.nl

Statische website voor hoevertelikhetdekinderen.nl (Belpearl, Pearl), gehost via GitHub Pages. De repo heet nog `blijvenofgaan.nl` omdat hier eerst de site Blijven of gaan stond.

Sinds december 2026 staat hier alleen nog de pagina "Hoe vertel ik het de kinderen?" (`index.html`). Pearl is gestopt met "Blijven of gaan": die oude site (10-daagse, werkboek, Twijfelbingo, Scheidingscheck) staat bewaard in de branch `archief-blijven-of-gaan`.

## Structuur

- `index.html`: de hele pagina, HTML en CSS
- `scheiden-met-kinderen/index.html`: pagina "Scheiden met kinderen: waar begin je?", met link onderaan de homepage
- `ouderschapsplan-opstellen/index.html`: pagina "Ouderschapsplan opstellen", met link onderaan de homepage. De knop "Plan je gesprek" is tijdelijk: die gaat naar de prep challenge zodra die te koop is
- `assets/fonts/`: Fraunces (koppen) en Inter (tekst), zelf gehost
- `assets/img/pearl.jpg`: foto bij "Over mij"
- `404.html`, `10-daagse/`, `werkboek/`: sturen oude adressen door naar de homepage

## Werkafspraken

- Communiceer in het Nederlands, eenvoudig en niet-technisch uitgelegd.
- Zakelijk e-mailadres: **hello@pearlfamilycounseling.com**. Gebruik nooit meer het hotmail-adres in zakelijke communicatie of op de sites.
- Discretie: geen trackers, pixels of onnodige externe verzoeken (ook geen Google Fonts via Google; lettertypes zelf hosten).
- Privacy: gebruik nooit de achternaam van Pearl, niet op de site en niet in deze (openbare) repo. Alleen "Pearl" of "Belpearl" gebruiken.
- Teksten eerst ter review voorleggen aan Pearl voordat ze definitief online gaan.

## Domein

- `CNAME` bevat `hoevertelikhetdekinderen.nl` (zonder www). DNS staat bij mijn.host: vier A- en vier AAAA-records van GitHub Pages op het domein zelf, en `www` als CNAME naar `pearlnumoh.github.io`. GitHub Pages stuurt www door naar het adres zonder www.
- De records voor e-mail (MX, SPF, DKIM, DMARC, `mail`) en de `*`-records bij mijn.host niet aanpassen.
- blijvenofgaan.nl (ook bij mijn.host) wordt doorgestuurd naar https://hoevertelikhetdekinderen.nl.
