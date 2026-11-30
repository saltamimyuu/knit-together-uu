# Knit Together · Stitch & Chat

Aanmeldsite voor de brei- en haakmeetup, gebouwd met [Astro](https://astro.build) en gehost op Netlify.

## Lokaal draaien

Vereist Node.js 18.20.8 of nieuwer.

```bash
npm install
npm run dev
```

`npm run build` maakt de statische site in `dist/`.

## Structuur

- `src/pages/index.astro`: de pagina
- `src/components/`: Hero, Card, EventFacts, SignupForm
- `src/data/event.ts`: datum, tijd, plek en contactmail op één plek
- `netlify/functions/submission-created.mjs`: stuurt de bevestigingsmail via Resend en zet de aanmelder als contact in Resend, in het segment uit `RESEND_SEGMENT_ID` (heeft eigen kopie van de eventdetails)

Het formulier werkt via Netlify Forms en alleen op de gedeployde site, niet met `npm run dev`.

## Navraag aanwezigheid (streekvervoerstaking)

- `src/pages/aanwezig.astro`: pagina achter de knoppen in de mail. `?antwoord=komt|misschien|niet&e=<email>` vult het formulier alvast in; versturen gebeurt pas na een klik, zodat mailscanners geen nep-antwoorden geven.
- Antwoorden komen in Netlify onder het formulier `aanwezigheid`.
- `mails/staking-navraag.html` en `.txt`: de broadcast voor het Resend-segment, met links naar https://uu.knittogether.nl/aanwezig.
