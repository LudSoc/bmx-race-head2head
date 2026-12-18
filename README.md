# Head to Head BMX

**[🇬🇧 English](#english) · [🇫🇷 Français](#français)**

> 🏗️ Architecture de la suite (dépôts, flux de données, workflow hebdo, RGPD) : [docs/ARCHITECTURE.md](https://github.com/LudSoc/bmx-race-stats/blob/main/docs/ARCHITECTURE.md) · Suite architecture (repos, data flow, weekly workflow, GDPR): same link.


Part of [Sqorz Hub](https://ludsoc.github.io/bmx-race-hub/) — BMX Race statistics tools.

---

## English

Compare two BMX Race pilots head-to-head: victories, podiums, win rates, and direct confrontations over their careers.

### Features

- Search and select any two pilots from Sqorz data
- Overall wins, podiums and win rate per pilot
- Head-to-head record when they raced in the same category
- Year and category filters
- Transponder chrono duels via a table selector (final ranking, full lap, split, hill) when both pilots were timed
- Event-by-event results side by side (final ranking + chrono tables)
- Shareable URL (saves both selected pilots)

### Live

**[ludsoc.github.io/bmx-race-head2head](https://ludsoc.github.io/bmx-race-head2head/)**

### Tech

HTML/CSS/JS, no framework, no build step. Shared core (`BmxCommon`) loaded from bmx-race-stats. Data from the public [Sqorz API](https://our.sqorz.com) + UEC European races (JSTiming).

> Community project, not affiliated with Sqorz.

---

## Français

Comparez deux pilotes BMX Race face à face : victoires, podiums, taux de réussite et confrontations directes sur l'ensemble de leur carrière.

### Fonctionnalités

- Recherche et sélection de deux pilotes dans les données Sqorz
- Victoires, podiums et taux de victoire globaux par pilote
- Bilan des confrontations directes quand ils ont couru dans la même catégorie
- Filtres par année et par catégorie
- Duels chronos transpondeur via un sélecteur de tableau (classement final, tour complet, intermédiaire, butte) quand les deux pilotes sont chronométrés
- Résultats événement par événement côte à côte (classement final + tableaux chronos)
- URL partageable (mémorise les deux pilotes sélectionnés)

### Accès

**[ludsoc.github.io/bmx-race-head2head](https://ludsoc.github.io/bmx-race-head2head/)**

### Technique

HTML/CSS/JS, sans framework, sans étape de build. Socle partagé (`BmxCommon`) chargé depuis bmx-race-stats. Données issues de l'[API publique Sqorz](https://our.sqorz.com) + courses européennes UEC (JSTiming).

> Projet communautaire non officiel, non affilié à Sqorz.

## Licence

Ce projet est sous licence **GNU Affero General Public License v3 (AGPLv3)** — voir `LICENSE`.

Concrètement : vous pouvez utiliser, modifier et repartager ce code (y compris hébergé
sur le web), **à condition de repartager vos modifications sous la même licence**.
© 2026 ludovic.socie — versions antérieures au 14/09/2026 diffusées sous licence MIT.
