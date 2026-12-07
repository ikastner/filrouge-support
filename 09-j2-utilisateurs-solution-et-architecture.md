<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j2 -->

# J2 - Utilisateurs, solution et architecture

> [!NOTE] Calendrier
> - **Présentation du jalon** : Mer. 9 déc. 2026 (capsule : analyse de la problématique, proposition d'une solution)
> - **Rendu** : Ven. 29 janv. 2027
> - **Format** : Six artefacts courts et visuels, lisibles en quelques minutes.
> - **À joindre** : Une fiche « Contribution et regard critique » par membre, et la déclaration d'usage de l'IA (voir [les règles du jeu](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/#les-r%C3%A8gles-du-jeu)).
> - **Tag Git** : `jalon-2`, poussé sur votre dépôt avant la date de rendu.
> - **Fichiers attendus** : `cadrage/jalon-2/README.md`, lisible directement sur GitHub, qui présente les six artefacts, et dans le même dossier les sources des visuels (parcours, maquettes, schémas d'architecture). Les ADR sont dans le dossier de votre choix (ex. `docs/adr/`), indiqué dans le `README`. Dans `cadrage/jalon-2/`, une fiche `nom-prenom-contribution-critique.md` par membre, listée et liée dans la section finale « Contribution et regard critique » du `README.md`. Voir la section [Le dossier `cadrage/` dans votre dépôt](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/#depot-git).
> - **Attention** : Un rendu en retard, un tag absent, mal nommé ou posé après la date de rendu, ou des fichiers absents des chemins indiqués entraînent une pénalité, pouvant aller jusqu'à la note de 0 pour le jalon.

Ce jalon montre comment votre solution répond aux besoins identifiés en J1 et comment elle est construite.

| Artefact | Format attendu |
| --- | --- |
| **Types d'utilisateurs** | Une fiche d'une demi-page par type d'utilisateur (avec les sous-catégories éventuelles), construite à partir de vos entretiens de J1 (citez-les). Indiquez lesquels votre POC sert, et lesquels il ne sert pas encore. |
| **Parcours utilisateur avant / après** | Un schéma du cas d'usage principal : aujourd'hui, puis avec votre solution. Les points de douleur sont visibles. |
| **Maquettes** | Wireframes du cas d'usage principal. Des croquis à la main suffisent. |
| **Exigences hiérarchisées** | Un tableau : exigence → fonctionnalité → priorité (ex. MoSCoW) → justification (lien vers le terrain). Le périmètre du POC est indiqué. |
| **Architecture** | Un schéma de contexte et un schéma des conteneurs (à la manière des niveaux 1 et 2 du [modèle C4](https://c4model.com/)). Le rôle de chaque brique en une ligne. Les technologies critiques sont identifiées. |
| **Décisions d'architecture** | Un tableau de **5 décisions structurantes maximum**, avec cinq colonnes : le sujet, le choix retenu, les alternatives envisagées, **une phrase** qui explique pourquoi, et un **lien vers l'[ADR](https://adr.github.io/) correspondante** dans votre dépôt Git. Exemples de sujets : monolithe ou micro-services ; base relationnelle ou orientée documents ; PWA ou application native ; LLM hébergé ou auto-hébergé. |

| Critère | Ce que l'on regarde | Points |
| --- | --- | --- |
| Utilisateurs et parcours | Ancrés dans le terrain de J1, cas d'usage crédible. | 4 |
| Hiérarchisation des exigences | Priorités justifiées, périmètre du POC réaliste. | 3 |
| Architecture | Lisible, cohérente avec les exigences, techniquement exacte. | 4 |
| Décisions d'architecture | Décisions structurantes et propres au projet ; alternatives réelles ; justification pertinente et assumée. | 4 |
| Critères transversaux | Voir [les critères communs](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/#crit%C3%A8res-transversaux-5-points-sur-chaque-jalon). | 5 |
