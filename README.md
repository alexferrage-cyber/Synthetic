# Crew Day Briefing — version locale sans IA

Application web statique pour générer une synthèse de journée de vol depuis Google Calendar : vols, équipage, avion, TTM, départ maison/navette et METAR/TAF.

Cette version ne contient pas de module IA, pas de backend, pas de Worker et pas de clé API IA.

## Principe de confidentialité

- Les noms d’équipage sont lus depuis Google Calendar et affichés dans l’application.
- Les noms d’équipage restent dans le navigateur : ils ne sont pas envoyés à Claude, OpenAI ou autre IA.
- L’application ne stocke dans `localStorage` que les paramètres : Client ID Google, Calendar ID, H-2, H-55, seuil TTM, base, mots-clés.
- Le briefing généré n’est pas sauvegardé durablement dans `localStorage`.
- Les appels météo envoient uniquement les codes ICAO, par exemple `LFPG`, `EDDM`, `LFBD`, vers AviationWeather.
- L’application demande Google Calendar en lecture seule avec le scope `calendar.events.readonly`.

## Fonctionnalités

- Connexion Google Calendar en lecture seule.
- Lecture des événements sur la date choisie, avec extension jusqu’au lendemain matin.
- Détection des vols au format : `AF1822 (CDG-MUC) 320`.
- Parsing :
  - numéro de vol ;
  - départ / arrivée ;
  - STD / STA ;
  - type avion ;
  - version cabine ;
  - immatriculation si présente ;
  - équipage ;
  - découcher ;
  - temps d’arrêt.
- Parsing rotation type `MLR...` : HC, HDV, réengagement, indemnités.
- Calculs :
  - départ maison H-2h par défaut ;
  - départ navette H-55 min par défaut ;
  - TTM entre secteurs ;
  - temps de vol total ;
  - amplitude entre premier STD et dernière STA ;
  - alertes TTM court ;
  - alertes changement avion / version cabine ;
  - alertes changement équipage.
- METAR/TAF via AviationWeather avec décodage simple.
- Synthèse locale générée par règles, sans IA.
- Saisie manuelle pour tester sans connexion Google.

## Fichiers

```text
crew-day-briefing-local/
├─ index.html
├─ style.css
├─ app.js
├─ manifest.webmanifest
├─ .nojekyll
└─ README.md
```

## Déploiement GitHub Pages

1. Crée un dépôt GitHub, par exemple `crew-day-briefing`.
2. Envoie les fichiers à la racine du dépôt.
3. Dans GitHub : `Settings` → `Pages`.
4. Source : `Deploy from a branch`.
5. Branche : `main`, dossier `/root`.
6. Ouvre l’URL GitHub Pages générée.

## Configuration Google OAuth

1. Va dans Google Cloud Console.
2. Crée un projet.
3. Active `Google Calendar API`.
4. Configure l’écran de consentement OAuth.
5. Crée un identifiant `OAuth client ID` de type `Web application`.
6. Ajoute ton domaine GitHub Pages dans `Authorized JavaScript origins`, par exemple :
   - `https://TON_USER.github.io`
7. Copie le `Client ID` dans `Paramètres` de l’app.
8. Mets le Calendar ID :
   - `primary` pour l’agenda principal ;
   - ou l’adresse de l’agenda CrewMobile si les vols sont dans un agenda séparé.

## Recommandation

Le meilleur montage confidentialité est d’utiliser un agenda séparé contenant uniquement les vols. Ainsi, l’application ne lit pas les événements personnels de la journée.

## Limites connues

- Le parser est calibré sur les captures Google Calendar fournies. Si CrewMobile change le format, il faudra ajuster quelques regex.
- Le changement d’avion est certain seulement si l’immatriculation est présente et différente. Si seule la version cabine change, l’app signale un changement probable.
- Le décodage METAR/TAF est volontairement simple et ne remplace pas les outils opérationnels officiels.
- Si AviationWeather bloque les requêtes navigateur par CORS selon le contexte, la météo peut ne pas se charger ; le reste de l’app continue de fonctionner.
