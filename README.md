# Valuta rekenmachine met actuele koersen

PWA voor GitHub Pages.

## Wat doet deze versie?

- Rekent om tussen EUR, DKK, SEK en NOK.
- Haalt actuele referentiekoersen op via Frankfurter:
  `https://api.frankfurter.dev/v2/rates?base=EUR&quotes=DKK,SEK,NOK`
- Slaat de laatst opgehaalde koersen lokaal op.
- Werkt offline met de laatst opgeslagen koersen.
- Heeft vaste fallback-koersen als er nog nooit actuele koersen zijn opgehaald.

## GitHub Pages

1. Maak een repository aan, bijvoorbeeld `valuta`.
2. Upload deze bestanden naar de hoofdmap:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `README.md`
3. Ga naar **Settings → Pages**.
4. Kies:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Open de GitHub Pages-link in Safari op je iPhone.
6. Kies **Deel → Zet op beginscherm**.

## Let op

De gebruikte koersen zijn referentiekoersen. Banken, creditcards en wisselkantoren kunnen opslag rekenen.
