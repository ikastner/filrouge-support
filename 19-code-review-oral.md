<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/code-review -->

# Code review (oral)

> [!NOTE] Calendrier
> - **Épreuve** : Lun. 5 – jeu. 8 juil. 2027, avec les soutenances Post Mortem *(horaires à confirmer)*
> - **Format** : **Individuel**, autour d'une table, devant votre code. Aucun support de présentation n'est requis.
> - **Durée** : 15 minutes environ.

La code review est une épreuve **individuelle**, au cours de laquelle vous présentez **le meilleur code que vous ayez jamais produit** : un module, une fonctionnalité ou un composant que vous avez développé pendant le projet.

Vous devez y raisonner en **Tech-Lead**, et être capable :

- d'expliquer **pourquoi** ce code existe : à quel besoin il répond, et quelle est sa place dans l'ensemble du projet (architecture, modules avec lesquels il interagit, décisions qui l'ont façonné) ;
- d'expliquer clairement **comment** il fonctionne ;
- de porter un **regard critique** sur ses défauts et sur la manière dont il pourrait être amélioré.

Vous devez démontrer une maîtrise totale de votre code, et répondre aux questions sur vos choix de conception, vos techniques de programmation et le fonctionnement de votre code. **L'épreuve est déterminante pour la validation du Bloc CC1** (compétences CC1.1, CC1.2 et CC1.3).

> [!TIP] TL;DR
> Montrez votre meilleur code, et prouvez que vous savez pourquoi il est là, comment il marche, et comment il pourrait être meilleur.

## Révisez vos fondamentaux

C'est **la principale occasion** de mettre à l'épreuve les compétences techniques acquises au cours de vos cinq années de formation. Révisez les concepts et les principes que vous avez appris en matière d'architecture, de conception, de sécurité et de déploiement, par exemple :

- **conception** : programmation orientée objet, principes SOLID, DRY, KISS, YAGNI, *design patterns*, séparation des responsabilités ;
- **architecture** : architecture en couches ou hexagonale, découpage en modules, contrats d'API, gestion des dépendances ;
- **sécurité** : authentification et autorisation, validation et encodage des entrées, injections, [OWASP Top 10](https://owasp.org/www-project-top-ten/), gestion des secrets ;
- **données** : modélisation, normalisation, index, transactions ;
- **qualité et tests** : tests unitaires et d'intégration, couverture, stratégie de validation ;
- **déploiement** : intégration et déploiement continus, conteneurs, configuration par environnement.

**Lorsque vous choisissez votre code, préparez-vous à expliquer les fondements théoriques qui s'y rapportent.** Si vous présentez une API REST, attendez-vous à des questions sur HTTP, l'idempotence ou les codes de statut ; un composant front-end, sur le cycle de rendu et la gestion de l'état ; une requête complexe, sur le plan d'exécution et les index.

## Choisir son code

- **Du code que vous avez écrit vous-même.** L'historique Git du dépôt en témoignera.
- **Du code qui a de la substance** : des choix de conception à défendre, une vraie difficulté résolue. Évitez le code généré, le *boilerplate* ou un simple CRUD.
- **Du code que vous maîtrisez entièrement.** Si une partie a été écrite avec l'aide d'une IA, vous devez pouvoir en expliquer et en justifier chaque ligne.
- **Préparez votre environnement** : le code ouvert dans votre éditeur, le projet qui fonctionne, et la capacité de naviguer rapidement vers les tests, la configuration ou le pipeline de CI associés.

> [!NOTE] Peu de code produit ?
> Si vous avez produit peu ou pas de code pendant le projet, vous pouvez choisir un autre sujet d'ingénierie (infrastructure, pipeline de déploiement, sécurité, données…). Vous devez alors démontrer la même maîtrise : explications détaillées, fondements théoriques et preuves de la mise en œuvre (démonstration des outils utilisés, des livrables produits, etc.).

## Ce que le jury vérifie

| Point vérifié | Ce que l'on regarde |
| --- | --- |
| **Architecture logicielle** | Justification des choix : *patterns*, découpage, modules ; place du code dans l'ensemble du projet. |
| **Normes de programmation** | Standards respectés, lisibilité, maintenabilité. |
| **Qualité du code** | Nommage, structure, commentaires, conventions. |
| **Sécurité** | Authentification, encodage, protection contre les failles connues. |
| **Tests** | Tests unitaires et d'intégration, couverture, stratégie de validation. |
| **CI/CD** | Pipeline configuré et utilisé. |
| **Débogage** | Méthode d'investigation, identification et correction des problèmes. |
| **Évolutivité** | Capacité à faire évoluer le code ; recommandations d'amélioration. |
| **Fondements théoriques** | Maîtrise des concepts et principes qui sous-tendent le code présenté. |
| **Vocabulaire technique** | Précision et maîtrise du vocabulaire. |
| **Attitude face à la critique** | Acceptation des remarques, regard critique sur son propre code, propositions d'amélioration. |

## Compétences RNCP

Chaque critère est noté *acquis* (100), *partiellement acquis* (50) ou *non acquis* (0) ; une compétence est validée lorsque la majorité de ses critères sont acquis. Les critères sont appréciés à la discrétion du jury, en tenant compte du contexte de votre projet et de votre contribution. Voir aussi la page [Compétences RNCP](https://learn.glassworks.tech/projet-fil-rouge-2027/competences-rncp).

| Compétence | Critères d'évaluation |
| --- | --- |
| **CC1.1** - Concevoir l'architecture d'une solution et produire un document de référence de l'architecture et des normes de programmation | - **Normes de programmation** univoques, non contradictoires, structurées et hiérarchisées.<br>- **Règles et métriques de validation** du code (lisibilité, expressivité, maintenabilité), cohérentes avec les standards de l'industrie.<br>- **Architecture** présentée avec pédagogie (schémas, diagrammes), permettant de s'approprier rapidement la vision d'ensemble ; choix simplement motivés ; liens vers des sources pour approfondir. |
| **CC1.2** - Développer une solution (bonnes pratiques de sécurité, programmation client/serveur, sécurisation des liaisons) | - **Fonctionnalités** : l'ensemble des fonctionnalités programmées fonctionne.<br>- **Standards du langage** respectés.<br>- **Lisibilité** : le code est assez clair pour se passer de commentaire sur son intention, et assez commenté pour comprendre son fonctionnement et le faire évoluer.<br>- **Sécurité** : aucune faille de sécurité connue. |
| **CC1.3** - Améliorer une solution tout au long de son cycle de vie | - **Capacité d'évolution** évaluée à partir de la qualité du code et des fonctionnalités existantes.<br>- **Évolutions proposées** techniquement réalisables, et permettant des évolutions futures.<br>- **Meilleur équilibre** entre les objectifs de cybersécurité et les ressources à mobiliser. |

> [!TIP] astuce
> Pour CC1.1, appuyez-vous sur les normes de programmation et la documentation d'architecture de votre dépôt : votre `CONTRIBUTING.md` et vos décisions d'architecture (voir [J2](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j2) et [J4](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j4)).
