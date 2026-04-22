# hubKosova Bus Booking

Platformë moderne për rezervimin e biletave të autobusëve për Kosovë dhe Shqipëri, e ndërtuar me HTML, CSS dhe JavaScript.

## Struktura e projektit

```text
index.html
contact.html
lines.html
line-details.html
map.html
schedule.html
booking-history.html
admin-login.html
admin.html
css/
  styles.css
js/
  app.js
  data.js
assets/
  images/
  icons/
README.md
```

## Funksionalitetet kryesore

- Kërkim linjash sipas `From`, `To`, dhe datës.
- Filtrim sipas kompanisë, çmimit maksimal dhe orës së nisjes.
- Të dhëna për komunat e Kosovës dhe bashkitë e Shqipërisë.
- Rezultate dinamike me kartela për kompani, orar dhe çmim.
- Mesazh `No routes found` kur nuk ka rezultate.
- Formular pasagjeri dhe mock checkout në faqen e detajeve.
- Seat picker grafik (zgjedh ulëset vizualisht).
- Gjenerim automatik i biletës në PDF pas pagesës mock.
- Faqe `booking-history.html` për historikun e biletave.
- Admin panel me login të ndarë (`admin-login.html` -> `admin.html`).
- Hartë interaktive në `map.html` me vizatim rruge.
- Dark mode toggle.
- Loading animation.
- Ruajtje e kërkimeve të fundit me `localStorage`.
- Dizajn responsive për desktop, tablet dhe mobile.

## Si ta përdorësh

1. Hap `index.html` në browser.
2. Zgjidh komunën e nisjes (`From`) dhe destinacionin (`To`).
3. Opsionale: zgjidh datën.
4. Kliko `Search` për të parë linjat.

## Shënim teknik

`js/data.js` përfshin listat e komunave dhe gjeneron automatikisht linja për çdo kombinim nisje-destinacion, me:

- orën e nisjes,
- orën e mbërritjes,
- çmimin,
- kompaninë e transportit.

## Kredenciale demo për admin

- Username: `admin`
- Password: `hubkosova123`
