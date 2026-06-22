# Crew Day Briefing V2.2 — sans IA

Version locale GitHub Pages, sans IA.

## Changements V2.2

- La **synthèse est affichée en haut** de la page, juste après le bloc de chargement.
- La synthèse se génère automatiquement après chargement de la journée.
- La météo METAR/TAF se charge automatiquement après récupération des vols si une URL de proxy météo est configurée.
- Le bouton METAR/TAF reste disponible pour forcer un rechargement météo.
- Aucun appel Claude/OpenAI. Aucun backend IA.
- Les noms d’équipage restent uniquement côté navigateur.

## Proxy météo

Dans Paramètres, coller l’URL Cloudflare Worker. Les deux formats sont acceptés :

```text
https://fancy-fog-d723.alex-ferrage.workers.dev
```

ou

```text
https://fancy-fog-d723.alex-ferrage.workers.dev/weather
```

Le Worker reçoit uniquement des codes ICAO, par exemple LFPG, LPPT, LFML.

## Déploiement GitHub Pages

Remplacer les fichiers du dépôt GitHub Pages par :

- `index.html`
- `style.css`
- `app.js`
- `manifest.webmanifest`
- `.nojekyll`

Puis attendre la mise à jour GitHub Pages.
