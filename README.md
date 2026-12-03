# MASTER+ — comparateur de masters

Application web pour rechercher un master, consulter sa fiche détaillée et comparer ses indicateurs d'admission entre 2023 et 2024, à partir des données ouvertes MonMaster.

Projet universitaire en équipe (SAE 301/303).

![Page d'accueil de MASTER+](docs/accueil.png)

![Recherche de masters](docs/recherche.png)

## Fonctionnalités

- Recherche multi-mots-clés par mention et établissement
- Fiche détaillée par formation avec comparatif 2023 / 2024
- Graphiques SVG générés dynamiquement (candidatures, propositions, admissions)
- Suggestions de masters similaires
- Logos des établissements via MonMaster

## Technologies

Node.js · Express · JavaScript (modules ES) · HTML / CSS · SVG · Docker · données CSV MonMaster

## Lancer le projet

Prérequis : Node.js 18 ou plus récent.

```bash
npm install
npm start
```

Puis ouvrir http://localhost:3000.

Avec Docker :

```bash
docker build -t masterplus .
docker run -p 3000:3000 masterplus
```

## API

| Route | Description |
|---|---|
| `GET /api/search?q=informatique` | Recherche de formations (données 2024) |
| `GET /api/master/:id` | Fiche d'une formation (2024) |
| `GET /api/master/:id/comparatif` | Comparatif 2023 / 2024 |
| `GET /api/health` | État du serveur |

## Architecture

```
accueil.html, tools.html, index.html   accueil, recherche, fiche master
module/     logique front : orchestration, appels API, visualisation
serveur/    serveur Express, routes et lecture des CSV
data/       jeux de données MonMaster
styles/     feuille de style
```

## Équipe

[@Shii0te](https://github.com/Shii0te), avec FabiusAhossi, Mathis et Silouu.
