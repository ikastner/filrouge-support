<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/vertical-slice -->

# Vertical slice (tranche verticale)

> [!NOTE] Calendrier
> - **Évaluation** : Jeu. 29 – ven. 30 avr. 2027, 1 h par groupe : pitch court et démonstration, devant Kevin et un autre intervenant (Sion).
> - **Le même jour** : rendu de [J4 - Ouverture du dépôt](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j4). Votre dépôt devient public.

La tranche verticale (*vertical slice*) est une première version de votre application, dans laquelle **une seule fonctionnalité principale** est réalisée de bout en bout, à travers **toutes les couches** de votre architecture.

Imaginez votre plateforme comme un gâteau à plusieurs étages : chaque étage est une couche de votre architecture. Une architecture classique comporte par exemple :

- une base de données ;
- une API ;
- un front-end (web ou mobile).

En découpant une « tranche » de ce gâteau, on obtient un morceau de chaque étage. De la même manière, votre tranche verticale doit traverser **chaque couche** de votre architecture : l'utilisateur déclenche une action dans l'interface, l'API la traite, les données sont enregistrées, et le résultat revient jusqu'à l'utilisateur.

Vous n'avez pas besoin d'une plateforme complète. Il vous faut un ensemble de couches qui fonctionnent réellement ensemble, autour d'une fonctionnalité utile à vos utilisateurs.

> [!TIP] Quelle fonctionnalité choisir ?
> Choisissez une fonctionnalité **au cœur de votre proposition de valeur**, qui sollicite toutes les couches de votre architecture. Une page de connexion ou un simple CRUD ne suffisent généralement pas à démontrer l'intérêt de votre solution.

## Pourquoi ?

**Pour démarrer l'architecture pour de vrai.** La tranche verticale vous oblige à mettre en place tôt les fondations techniques du projet : structure du dépôt, environnements, intégration continue, configuration, déploiement. Elle vous force aussi à affronter les premiers obstacles d'intégration et de compatibilité entre les modules.

**Pour poser les bases de la collaboration.** Dans une équipe, chacun a ses responsabilités : front-end, back-end, données, infrastructure… La tranche verticale oblige ces responsabilités à se rencontrer : se mettre d'accord sur les interfaces (contrat d'API, format des données), sur la manière d'intégrer le travail de chacun, de relire le code et de livrer. Ce qui n'est pas réglé à ce stade devient beaucoup plus coûteux par la suite.

**Pour démontrer l'avancement au client.** Une fonctionnalité qui marche convainc bien plus qu'une maquette ou qu'un planning, et permet de recueillir tôt des retours concrets.

## Ce qui est attendu

- **Une fonctionnalité principale qui fonctionne de bout en bout**, démontrée en direct.
- **Toutes les couches de votre architecture** sont présentes et communiquent réellement entre elles (pas de données factices codées en dur pour simuler une couche manquante).
- **Les fondations de la collaboration sont en place** : dépôt partagé, conventions de branches et de revue de code, intégration continue qui s'exécute, interfaces entre les couches définies.
- **Le projet peut être lancé** par une autre personne que son auteur, en suivant le `README`.
- **Un pitch court** : le problème, la solution, et où en est le projet. À ce stade, votre pitch doit être solide !

## Évaluation

La tranche verticale relève de l'**évaluation continue**. Elle est appréciée à la discrétion des intervenants, en tenant compte de votre architecture et du contexte de votre projet. La grille suivante donne un ordre de grandeur.

| Critère | Ce que l'on regarde | Points |
| --- | --- | --- |
| Démonstration | La fonctionnalité fonctionne en direct, sans bug bloquant ; elle a du sens pour vos utilisateurs. | 6 |
| Intégration des couches | Toutes les couches de l'architecture sont présentes et communiquent réellement ; l'architecture réalisée est cohérente avec celle de [J2](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j2). | 6 |
| Fondations de la collaboration | Dépôt, conventions, revue de code, intégration continue et interfaces entre les couches sont en place et utilisés. | 4 |
| Pitch et défense | Le problème et la solution sont clairs ; l'avancement est présenté honnêtement ; les réponses aux questions sont précises. | 4 |
