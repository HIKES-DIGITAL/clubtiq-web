# clubtiq.de

Vertriebsseite für Clubtiq (Astro 6 + Tailwind 4), gehostet auf GitHub Pages unter https://clubtiq.de.

```bash
npm install
npm run dev     # http://localhost:4321
npm run build   # statische Seite nach dist/
```

- Inhalte der Startseite (Funktionen, Preise, FAQ) stehen als Listen oben in `src/pages/index.astro`.
- Kontakt-Adresse und Formspree-Endpunkt: `src/config.ts`. Ohne Endpunkt öffnet das Formular eine vorausgefüllte E-Mail.
- Farben und Logo entsprechen der Verwalter-App (`hikes-fitness`, Produktfarben „Court“).
- Deploy: Push auf `main` → GitHub Action `.github/workflows/deploy.yml`. Die Domain steht in `public/CNAME`.
