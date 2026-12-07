<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/ -->

# Veille & Dossier de cadrage

Le dossier de cadrage démontre votre capacité à **identifier, motiver, organiser et piloter** la mise en œuvre d'une solution à la problématique que vous avez choisie. Il couvre notamment :

- un dispositif de veille structuré (sources, méthodologie, outils) ;
- un état de l'art du secteur (marché français et international, solutions commerciales et open source) ;
- l'architecture technique de la solution et les normes de programmation ;
- le choix justifié d'une méthode de gestion de projet (Agile, Scrum, Kanban, etc.) ;
- la planification des ressources et la définition des rôles ;
- des objectifs SMART et des KPI par partie prenante ;
- le plan de communication et le pilotage de l'équipe (rituels, reporting, escalade) ;
- l'ouverture du projet en open source : dépôt public, accueil des contributeurs, gouvernance.

Le modèle économique fait l'objet d'un livrable séparé : [Modèle économique et stratégie open source](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/modele-economique).

> [!NOTE] TL;DR
> Le dossier de cadrage se construit **progressivement** tout au long de l'année, en sept jalons courts (J1 à J7), chacun composé d'**artefacts** : schémas, tableaux, cartes, synthèses. Chaque jalon vous est présenté lors d'une séance précédente, pour vous laisser le temps d'y travailler, puis il est rendu, défendu à l'oral et évalué. En fin d'année, vous assemblez le tout en un dossier consolidé, archivé pour le jury final.

## Pourquoi ce format ?

Un long rapport rédigé d'une traite pousse au remplissage. On obtient des dizaines de pages génériques qui ne disent rien de vos capacités.

Un CTO doit savoir **synthétiser**, **trancher** et **convaincre**, par exemple en résumant une situation complexe en une phrase, un schéma ou un tableau de décision. C'est ce que ce dossier évalue.

### Les règles du jeu

1. **Des formats courts.** Chaque artefact a un format imposé (une phrase, un schéma, une page, un tableau…). Ce qui dépasse le format ne sera pas lu.
2. **Le visuel d'abord.** Schémas, cartes, matrices, tableaux. Les croquis faits à la main et photographiés sont les bienvenus. Un schéma clair vaut mieux que trois pages de texte.
3. **Des faits.** Entretiens datés, verbatims, chiffres sourcés, captures d'écran, liens vers votre dépôt. **Les affirmations génériques ne rapportent aucun point.**
4. **Une défense orale.** Vos artefacts sont discutés lors des points d'étape, en brouillon avant le rendu ou après celui-ci. N'importe quel membre du groupe peut être interrogé sur n'importe quel artefact. Ce que vous ne savez pas expliquer est considéré comme non produit.
5. **Un dossier qui évolue.** Chaque jalon peut faire évoluer les précédents. Vous pouvez changer d'avis sans être pénalisés, à condition de tracer et d'expliquer ce changement.
6. **Un usage de l'IA déclaré.** Vous pouvez utiliser l'IA, comme tout CTO. Elle ne remplace ni le terrain (elle n'a interrogé aucun de vos utilisateurs) ni vos décisions. Chaque jalon se termine par une courte **déclaration d'usage de l'IA** (2 à 3 lignes : pour quoi faire, avec quel outil), et vous restez responsables de l'ensemble du contenu.

### Évaluation individuelle

Les artefacts sont produits **en groupe**, sauf le bilan individuel de [J6](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j6) et l'ensemble de [J7](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j7). Le titre RNCP exige aussi une évaluation individuelle, qui repose sur :

- une **fiche « Contribution et regard critique »** par membre et par jalon (10 lignes maximum) :
    - ce que j'ai produit (avec liens vers les artefacts ou les commits) ;
  - une limite, un doute ou une décision du groupe que je remets en question ;
  - ce que j'en retiens ;
- la **défense orale** en point d'étape ;
- l'**historique Git** du dépôt.

La note du groupe sert de base ; la note individuelle peut être ajustée à partir de ces éléments.

### Format et dépôt

- **Rendu** : sauf mention contraire, chaque livrable est déposé sur l'espace **Learn**, au format **PDF**.
- **Page de garde** : chaque PDF comporte une page de garde indiquant :
    - le numéro du groupe ;
  - le nom du projet ;
  - le nom et le prénom de l'étudiant, tels qu'ils figurent dans son inscription auprès de l'école.
- **Dépôt Git** : chaque jalon de groupe est aussi rendu dans votre dépôt Git, selon les règles de la section [Le dossier `cadrage/` dans votre dépôt](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/#depot-git).
- **Pénalités** : un rendu en retard, un tag absent, mal nommé ou posé après la date de rendu, ou des fichiers absents des chemins attendus entraînent une pénalité, pouvant aller jusqu'à la note de 0 pour le jalon.
- Tant que votre dépôt n'est pas public (au plus tard à [J4](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j4)), partagez-le avec l'intervenant.
- Citez les personnes interrogées et publiez leurs comptes rendus **uniquement avec leur accord**. Sinon, gardez ces éléments hors du dépôt public (RGPD).

### Le dossier `cadrage/` dans votre dépôt

Toutes les ressources partagées qui concernent le projet (hors éléments personnels) se trouvent dans votre dépôt Git, dans le dossier `cadrage/`, avec un sous-dossier par jalon :

```text
cadrage/
├── jalon-1/
│   ├── README.md
│   ├── dupont-marie-contribution-critique.md
│   ├── martin-paul-contribution-critique.md
│   └── parties-prenantes.png
├── jalon-2/
│   └── …
```

- **Le `README.md` est le point d'entrée du jalon.** Il présente les artefacts et doit se lire directement sur GitHub (ou sur votre forge), sans téléchargement ni manipulation : du Markdown qui s'affiche correctement, des liens cliquables vers les preuves.
- **Les schémas « as code » d'abord.** Privilégiez les diagrammes écrits dans le `README.md` lui-même, en Mermaid par exemple, que GitHub affiche directement. Quand ce n'est pas possible (croquis photographié, matrice faite dans un outil de dessin), exportez une image dans le dossier du jalon et intégrez-la au `README.md` (`![Carte des parties prenantes](./parties-prenantes.png)`) pour qu'elle apparaisse dans le rendu. Joignez le fichier source (draw.io, Excalidraw) quand il existe.
- **Une fiche « Contribution et regard critique » par membre**, dans le dossier du jalon, nommée `nom-prenom-contribution-critique.md` (en minuscules, sans accents ni espaces, ex. `dupont-marie-contribution-critique.md`).
- **Deux sections obligatoires, à la fin du `README.md`** :
    - « Déclaration d'usage de l'IA » ;
  - « Contribution et regard critique », en dernier : la liste des fiches des membres, chacune sous forme de lien cliquable vers son fichier.
- **Un tag Git par jalon de groupe** (`jalon-1`, `jalon-2`, etc.), poussé sur votre dépôt avant la date de rendu. Il fige l'état du dépôt évalué.
- Les chemins attendus pour chaque jalon sont rappelés dans son encadré « Calendrier ».

## Vue d'ensemble des jalons

Chaque jalon vous est **présenté lors d'une séance précédente** (capsule, cours ou point d'étape), afin de vous laisser le temps d'y travailler avant la date de rendu.

| Jalon | Contenu | Présentation du jalon | Rendu le | Poids |
| --- | --- | --- | --- | --- |
| [J1](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j1) | Problème, terrain et marché | Kickoff du 29 oct., complétée si besoin le 20 nov. | Ven. 11 déc. 2026 | 15 % |
| [J2](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j2) | Utilisateurs, solution et architecture | Capsule du 9 déc. | Ven. 29 janv. 2027 | 20 % |
| [J3](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j3) | Organisation, plan et pilotage | Cours « Recrutement » et « Budget et pilotage » (janv. – févr.) *(à confirmer)* | Ven. 12 mars 2027 | 20 % |
| [J4](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j4) | Ouverture du dépôt | Point long des 8 et 9 mars | Jeu. 29 avr. 2027 | 15 % |
| [J5](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j5) | Preuves de pilotage et vie du projet | Tranche verticale (29 et 30 avr.) | Jeu. 10 juin 2027 | 15 % |
| [J6](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j6) | Exploitation et bilan | Démo à 60 % (10 et 11 juin) *(à confirmer)* | Fin août 2027 *(à confirmer)* | 5 % |
| [Dossier consolidé](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/dossier-consolide) | Assemblage final | *À confirmer* | Mar. 12 oct. 2027 | Non noté, archivé pour le jury |
| [J7](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j7) *(brouillon)* | Dispositif de veille (**individuel**) | Semaine du 20 sept. 2027 *(à confirmer)* | Octobre 2027, après le rendu final *(à confirmer)* | 10 % |

## Évaluation

### Échelle commune

Chaque critère est apprécié selon l'échelle suivante. Les points indiqués dans les grilles sont indicatifs : l'intervenant les adapte au contexte de votre projet.

| Niveau | Ce que cela signifie |
| --- | --- |
| **Insuffisant** | Absent, générique, non étayé ou impossible à défendre à l'oral. |
| **Fragile** | Présent, mais superficiel, peu étayé ou incohérent avec le reste du dossier. |
| **Solide** | Spécifique au projet, étayé par des faits, cohérent et défendu avec aisance. |
| **Remarquable** | Va au-delà : preuves fortes, synthèse exemplaire, choix audacieux mais argumentés. |

### Critères transversaux (5 points sur chaque jalon)

| Critère | Ce que l'on regarde |
| --- | --- |
| **Spécificité** | Le contenu est propre à votre projet et ancré dans des faits vérifiables. |
| **Synthèse** | Les formats sont respectés ; les visuels sont lisibles et utiles ; on comprend l'essentiel en quelques minutes. |
| **Appropriation** | Le groupe défend ses choix à l'oral ; les fiches individuelles sont sincères ; la déclaration d'usage de l'IA est présente. |
| **Prise en compte des retours** | *(à partir de J2)* Les remarques des points d'étape précédents ont été traitées, ou leur rejet est argumenté. |

### Compétences RNCP

Ce dossier contribue principalement à l'évaluation des compétences C1.1, C3.1, C4.2 et C4.3 du titre. Le détail des critères, et la correspondance entre livrables et compétences, figurent sur la page [Compétences RNCP](https://learn.glassworks.tech/projet-fil-rouge-2027/competences-rncp).
