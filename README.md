# Cosy House

Et 3D-livssimuleringsspill i nettleseren der barn lærer engelske ord ved å stelle et hus. Menyene er på norsk, spillet er på engelsk.

Spill her: https://jthjelle.github.io/cozyhouse/

## Innhold

- **Huset:** kjøkken, soverom, bad, stue og hage, med 27 ting og 24 handlinger.
- **Ønsker:** figuren sier et engelsk ord, og spilleren finner riktig ting eller handling.
- **Nivåer:** Easy (enkeltord), Medium (hele setninger) og Hard (gåter og beskjeder i to trinn).
- **Butikken:** engelsk handleliste, telling, betaling og høflighetsfraser, med 16 matvarer.
- **Innredning:** kjøp, flytt, snu og selg møbler, og mal vegger og gulv.
- **Figuren:** velg navn, hår, hudfarge og klær.
- **Repetisjon:** ord spilleren bommer på, kommer oftere tilbake.

## Kjør spillet

Åpne `index.html` i en nettleser, eller start en lokal server:

```sh
python3 -m http.server 8000
```

Gå så til <http://localhost:8000>. Det trengs ingen bygging, men nettleseren må ha WebGL.

### GitHub Pages

Velg **Settings → Pages → Deploy from a branch**, og deretter `main` og `/ (root)`.

## Som app

Siden kan installeres som app fra Chrome på Android («Installer som app» øverst i spillet, eller Chrome-menyen). `manifest.webmanifest` styrer navn, ikon og fullskjerm, og `sw.js` lagrer filene for spilling uten nett. Endringer i `index.html` kommer av seg selv når nettbrettet er på nett. Endres filer i `vendor/`, `fonts/` eller `icons/`, må `VERSION` i `sw.js` økes.

## Teknisk

- Hele spillet ligger i `index.html`: HTML, CSS og JavaScript.
- 3D-grafikken bruker [Three.js](https://threejs.org) r128 (`vendor/`). Skriften er Fredoka (`fonts/`).
- Uttalen bruker nettleserens innebygde talesyntese og varierer mellom enheter.
- Framgangen lagres i `localStorage` i nettleseren og sendes ikke noe sted.
