<!-- Source: https://learn.glassworks.tech/projet-fil-rouge-2027/open-source -->

# Le paradigme open source

> [!WARNING] Exigence transversale
> L'open source est une exigence qui structure l'ensemble du projet, de l'analyse de marché jusqu'au modèle économique, en passant par l'architecture, l'organisation de l'équipe et le déploiement. **Le projet final sera évalué, entre autres, sur ses qualités en tant que projet open source.**

## Pourquoi l'open source ?

Une part considérable de l'infrastructure numérique mondiale repose sur des logiciels open source (Linux, Kubernetes, PostgreSQL, etc.). Un Tech-Lead / CTO doit donc savoir :

- **consommer** de l'open source de manière responsable : choix et compatibilité des licences, sécurité de la chaîne d'approvisionnement logicielle, suivi et maintenance des dépendances ;
- **produire** de l'open source : publier un code que d'autres peuvent comprendre, installer, auditer et améliorer ;
- **animer** une communauté : accueillir des contributeurs, prendre des décisions de manière transparente, gérer les demandes et les désaccords ;
- **vivre** de l'open source : construire un modèle économique viable autour d'un produit dont le code est librement accessible.

L'open source est aussi un levier stratégique : confiance (le code est auditable), souveraineté et absence de dépendance à un fournisseur (*vendor lock-in*), adoption plus rapide, attractivité auprès des développeurs et recrutement.

## Ce que l'on attend

Votre projet doit être pensé comme un projet open source **dès le départ** :

- le code source est hébergé dans un **dépôt public** (GitHub, GitLab, Codeberg, etc.), le plus tôt possible et au plus tard lors de la livraison du [vertical slice](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/vertical-slice) (jalon [J4](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/cadrage/j4)) ;
- le projet est publié sous une **licence approuvée par l'[OSI](https://opensource.org/licenses)**, choisie et justifiée en cohérence avec votre modèle économique (permissive comme MIT ou Apache 2.0, ou copyleft comme GPL ou AGPL), dont vous maîtrisez les conséquences ;
- un tiers doit pouvoir **installer et auto-héberger** votre solution à partir de votre seule documentation ;
- le projet doit être **ouvert aux contributions**, et vous devez chercher activement à en obtenir de l'extérieur de votre équipe ;
- dans votre analyse de l'existant, si un projet open source répond déjà en partie au problème, vous devez expliquer pourquoi vous créez un nouveau projet plutôt que de contribuer à celui-ci. Choisir d'y contribuer est aussi une option légitime, si elle est justifiée.

> [!TIP] Contributions croisées
> Les autres groupes de la promotion sont vos premiers contributeurs potentiels. Contribuer aux projets de vos camarades (issues, revues, *pull requests*, traductions, documentation) est vivement encouragé.

> [!NOTE] Open source ≠ source disponible
> Des licences comme la BSL (*Business Source License*) ou la SSPL rendent le code lisible sans être des licences open source au sens de l'OSI. Elles ne répondent donc pas à l'exigence du projet. En 2023, le passage de Terraform sous BSL a provoqué le *fork* communautaire OpenTofu.

## Le modèle économique

Un projet open source peut être rentable. Votre modèle économique doit **s'appuyer sur** le caractère ouvert de votre projet. Voici quelques modèles courants, que vous pouvez combiner :

| Modèle | Principe |
| --- | --- |
| **SaaS / hébergement géré** | Le logiciel est libre, mais vous vendez un service hébergé, maintenu et sécurisé, pour ceux qui ne veulent pas l'opérer eux-mêmes. |
| **Open core** | Le cœur du produit est open source ; certaines fonctionnalités avancées (souvent destinées aux entreprises : SSO, audit, conformité, multi-tenant…) sont sous licence commerciale. |
| **Support et services** | Contrats de support, SLA, intégration, personnalisation, formation, certification. |
| **Double licence** | Le code est publié sous licence copyleft (ex. AGPL) ; les entreprises qui ne souhaitent pas en respecter les obligations achètent une licence commerciale. |
| **Écosystème / marketplace** | Plugins, extensions, thèmes ou intégrations payants autour d'un cœur libre. |
| **Financement communautaire et public** | Sponsoring (GitHub Sponsors, Open Collective), mécénat d'entreprises, subventions et fonds publics (ex. NLnet, programmes européens). |

Ce modèle sera travaillé et évalué dans le livrable [Modèle économique et stratégie open source](https://learn.glassworks.tech/projet-fil-rouge-2027/livrables/modele-economique). Quel que soit votre choix, vous devrez justifier :

- ce qui est ouvert et ce qui ne l'est pas, et pourquoi ;
- en quoi votre modèle reste compatible avec votre licence et équitable envers votre communauté ;
- comment vous vous protégez face à un concurrent qui reprendrait votre code (et pourquoi ce risque est acceptable) ;
- comment le projet peut rester viable dans la durée (maintenance, sécurité, financement des mainteneurs).

## Critères d'évaluation open source

Votre projet sera notamment évalué sur les points suivants (liste non exhaustive, susceptible d'être précisée en cours d'année) :

**Licence et conformité**

- un fichier `LICENSE` avec une licence OSI justifiée ;
- la compatibilité des licences de vos dépendances (idéalement un inventaire, voire une SBOM) ;
- aucun secret (clés, mots de passe, tokens) dans le dépôt ni dans son historique Git.

**Documentation**

- un `README` clair : de quoi s'agit-il, pour qui, pourquoi, captures d'écran, démarrage rapide ;
- une documentation d'installation et d'auto-hébergement reproductible (ex. Docker Compose, chart Helm, etc.) ;
- une documentation d'architecture permettant à un nouveau contributeur de s'y retrouver.

**Accueil des contributeurs**

- un `CONTRIBUTING.md` : mise en place de l'environnement de développement, conventions, processus de *pull request* et de revue ;
- un `CODE_OF_CONDUCT.md` (ex. [Contributor Covenant](https://www.contributor-covenant.org/)) ;
- des modèles d'issues et de *pull requests* ;
- des issues étiquetées et accessibles aux nouveaux venus (`good first issue`, `help wanted`) ;
- la réactivité et la qualité des réponses aux issues et aux contributions.

**Gouvernance et transparence**

- une gouvernance explicite : qui sont les mainteneurs, comment les décisions sont prises, comment devenir mainteneur ;
- une feuille de route (*roadmap*) publique ;
- des échanges techniques menés en public (issues, discussions) plutôt qu'uniquement en privé.

**Qualité et sécurité**

- une intégration continue publique (tests, lint, build) exécutée sur chaque *pull request* ;
- un `SECURITY.md` décrivant la procédure de signalement responsable des vulnérabilités ;
- une gestion automatisée des mises à jour de dépendances (ex. Dependabot, Renovate) ;
- pour aller plus loin : un score [OpenSSF Scorecard](https://scorecard.dev/) et son évolution.

**Cycle de vie**

- un versionnage sémantique ([SemVer](https://semver.org/lang/fr/)), des *releases* taguées et un `CHANGELOG` ;
- un historique Git lisible (messages de commit explicites, ex. [Conventional Commits](https://www.conventionalcommits.org/fr/)).

**Communauté et adoption**

- des preuves d'intérêt et de participation extérieure : issues ouvertes par des tiers, *pull requests* externes, forks, retours d'utilisateurs ;
- un canal de communication pour la communauté (forum, Discord, Matrix, etc.).

> [!NOTE] remarque
> Le nombre d'étoiles GitHub ne compte pas. Vous devez démontrer qu'une personne extérieure à votre équipe *peut* comprendre, utiliser et faire évoluer votre projet, et que vous avez tout fait pour que cela arrive.
