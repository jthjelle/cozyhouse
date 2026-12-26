# Cosy House

Et 3D-livssimuleringsspill i nettleseren der barn lærer engelske ord ved å stelle et hus. Menyene er på norsk, spillet er på engelsk.

## Innhold

- **Huset:** kjøkken, soverom, bad, stue og hage, med 27 ting og 24 handlinger.
- **Ønsker:** figuren sier et engelsk ord, og spilleren finner riktig ting eller handling.
- **Butikken:** engelsk handleliste, telling, betaling og høflighetsfraser, med 16 matvarer.
- **Innredning:** kjøp, flytt, snu og selg møbler, og mal vegger og gulv.
- **Figuren:** velg navn, hår, hudfarge og klær.
- **Repetisjon:** ord spilleren bommer på, kommer oftere tilbake.

## Kjør spillet

Åpne `index.html` i en nettleser, eller start en lokal server:

```sh
python3 -m http.server 8000
```

Gå så til <http://localhost:8000>. Det trengs ingen installasjon eller bygging, men nettleseren må ha WebGL og internett.

### GitHub Pages

Velg **Settings → Pages → Deploy from a branch**, og deretter `main` og `/ (root)`.

## Teknisk

- Alt ligger i `index.html`: HTML, CSS og JavaScript.
- 3D-grafikken bruker [Three.js](https://threejs.org) r128 fra cdnjs. Skriften er Fredoka fra Google Fonts.
- Uttalen bruker nettleserens innebygde talesyntese og varierer mellom enheter.
- Framgangen lagres i `localStorage` i nettleseren og sendes ikke noe sted.
