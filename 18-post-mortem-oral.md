<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/post-mortem -->

# Post Mortem (oral)

> [!NOTE] Calendrier
> - **Soutenances** : Lun. 5 – jeu. 8 juil. 2027 *(horaires à confirmer)*
> - **Répétition** : [oraux blancs](https://learn.glassworks.tech/projet-fil-rouge-2027/planning) des 17 et 18 juin 2027, avec une présentation prête à 95 % et une démo déployée en production.
> - **Durée** : 20 à 25 minutes de présentation, suivies de 10 minutes de questions.
> - **Jury** : un intervenant de la formation et deux jurés extérieurs.

Le Post Mortem est la **présentation finale** de votre projet. Cette présentation orale **collective**, appuyée sur des supports visuels, doit être à la fois :

- **un pitch convaincant** : la problématique, la solution et sa valeur économique ;
- **une démonstration** de votre prototype, fonctionnel et **déployé en production** ;
- **une preuve de vos compétences de CTO / Tech-Lead**, tant en ingénierie qu'en gestion de projet.

> [!TIP] TL;DR
> Convainquez un jury qui ne connaît pas votre projet : qu'il répond à un vrai besoin, qu'il fonctionne, qu'il peut être rentable, et que vous avez les compétences pour le faire vivre.

## L'état d'esprit

Considérez cette soutenance comme une mise en situation : une présentation devant des investisseurs, la direction générale d'une entreprise ou un client. Deux des trois membres du jury découvrent votre projet. Votre comportement individuel et collectif, votre attitude et votre tenue comptent dans l'impression finale.

Vous n'êtes plus en troisième année, où la barre était « ça marche ». Nous voulons maintenant savoir **pourquoi** ça marche, en quoi cela répond à des besoins réels, et être certains que cela continuera à fonctionner et pourra évoluer sur le long terme. Démontrez votre capacité à réfléchir de manière stratégique, à concevoir sur le long terme, et à anticiper et réduire les risques.

## Structure recommandée

La présentation s'articule généralement en trois parties. Les durées sont indicatives.

### 1. Le produit *(environ 10 minutes)*

- **La problématique**, en deux phrases.
- **La solution**, en deux phrases.
- **La démonstration** : racontez une histoire ! Suivez un utilisateur, de son problème à sa résolution grâce à votre produit. Faites la démonstration **sur votre environnement de production**, pas sur votre poste de développement.
- **La mise en contexte** : étude de marché, opportunités, concurrents, alternatives open source.
- **Toute autre information importante** sur le produit : gestion des risques, sécurité, conformité (RGPD, accessibilité), etc.
- **Le modèle économique** : le prix de vente, les coûts de développement et d'exploitation, le *burn rate* et le point mort (quand, et avec combien de clients ?). Ces chiffres doivent être alignés avec votre étude de marché et cohérents avec votre infrastructure de production. Montrez comment votre modèle s'appuie sur le caractère open source du projet.

### 2. L'architecture *(environ 7 minutes)*

- **L'architecture de votre système** (schéma).
- **Votre infrastructure de déploiement** (schéma), et la manière dont elle répond à vos objectifs de disponibilité, de sécurité, de performance et de coût.
- **Les points remarquables** de votre démarche d'ingénierie : choix de conception, stratégie de tests, enseignements. Si vous avez réalisé quelque chose d'intéressant sur le plan technique, c'est ici qu'il faut le montrer : conception modulaire, entraînement d'un modèle d'IA, tests chez le client, etc.

### 3. L'ingénierie et la gestion de projet *(environ 7 minutes)*

- **La collaboration** : comment avez-vous travaillé ensemble ? Montrez des preuves des outils utilisés.
- **Vision, stratégie et KPI** : quels indicateurs avez-vous suivis, et comment ont-ils orienté vos décisions ?
- **Le projet open source** : licence, gouvernance, contributions reçues et accueillies, état de la communauté.
- **Qui a fait quoi ?**
- **La rétrospective** :
    - les points de friction rencontrés (techniques, organisationnels, humains) ;
  - les erreurs identifiées avant la mise en production, et les ajustements effectués ;
  - ce que vous feriez différemment ;
  - les améliorations et évolutions envisagées.

> [!TIP] Conseils
> - **Réutilisez votre travail de l'année.** Vos jalons du [dossier de cadrage](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/) et votre [modèle économique](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/modele-economique) contiennent déjà l'essentiel de vos schémas, chiffres et preuves.
> - **Un message par diapositive.** Un schéma clair vaut mieux qu'une liste à puces ; ne lisez pas vos supports.
> - **Prévoyez un plan B pour la démo** : une courte vidéo enregistrée, au cas où le réseau ou la production vous lâcherait.
> - **Répartissez la parole** : il est recommandé que chaque membre de l'équipe intervienne, sur la partie qu'il maîtrise le mieux.
> - **Préparez les questions** : le *burn rate*, le point mort, la sécurité et la montée en charge reviennent presque systématiquement.

## Compétences évaluées

Chaque critère est noté *acquis* (100), *partiellement acquis* (50) ou *non acquis* (0) ; une compétence est validée lorsque la majorité de ses critères sont acquis. Les critères sont appréciés à la discrétion du jury, en tenant compte du contexte de votre projet. Leur description complète figure sur la page [Compétences RNCP](https://learn.glassworks.tech/projet-fil-rouge-2027/competences-rncp).

| Compétence | Critères | Où le jury les cherche |
| --- | --- | --- |
| **C2.1** - Identifier une problématique | Problématique énoncée · Équilibre exploration / innovation · Retombées identifiées | Problématique, mise en contexte, modèle économique |
| **C2.2** - Concevoir la proposition de solution digitale | Scénarios d'usage crédibles · Potentiel d'évolution démontré | Démonstration, améliorations envisagées |
| **C2.3** - Catégoriser les fonctionnalités et les technologies clés | Hiérarchisation pertinente · Technologies critiques identifiées | Démonstration, architecture |
| **C2.4** - Produire une preuve de concept fonctionnelle | POC convaincante · Absence de bug bloquant · Technologies maîtrisées | Démonstration, questions du jury |
| **C3.2** - Piloter les méthodologies de tests et de validation | Erreurs identifiées · Ajustements cohérents · Arbitrages pragmatiques | Stratégie de tests, rétrospective |
