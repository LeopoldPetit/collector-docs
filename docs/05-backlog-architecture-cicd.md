# Backlog, architecture et CI/CD — Collector.shop

État du code examiné le 2 décembre 2026 : voir les commits et les résultats dans la [revue](07-revue-projet-et-evaluation.md). Les configurations ne prouvent pas le déploiement effectif.

## 1. Backlog du prototype

| US  | Fonctionnalité et critères                                                                      | État                                                                                                          |
| --- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| US1 | Vendeur authentifié via Keycloak ; accès à la publication réservé au rôle vendeur.              | Connexion OIDC/PKCE et contrôle JWT implémentés ; création de compte autonome non démontrée.                  |
| US2 | Soumission d'un article validé par l'API ; création en `DRAFT` et émission `article.submitted`. | Implémenté ; insertion et publication non atomiques, photos absentes, frais de port gratuits refusés.         |
| US3 | Contrôle des champs et règles de modération ; émission d'un résultat avec motif.                | Implémenté et testé unitairement ; règles heuristiques, acquittement automatique des messages.                |
| US4 | Mise à jour du statut et suivi vendeur.                                                         | Transition conditionnelle implémentée ; le détail d'un article non publié reste accessible sans autorisation. |
| US5 | Catalogue public des articles publiés.                                                          | Implémenté avec pagination et limitation de débit ; mesures après changement à réaliser.                      |
| US6 | Pipeline avec tests, analyse et scans.                                                          | Configuré ; preuves de CI courante et règles de protection non vérifiées.                                     |
| US7 | Orchestration, exposition HTTPS et déploiement.                                                 | Chart Helm et manifests GKE présents ; déploiement et certificat non vérifiés.                                |
| US8 | Logs et métriques consultables.                                                                 | Stack configurée ; collecte courante et dashboard à vérifier.                                                 |
| US9 | Notifications selon les centres d'intérêt.                                                      | Hors périmètre du prototype ; évolution produit.                                                              |

Le parcours complet avec PostgreSQL, Keycloak et RabbitMQ réels reste à démontrer. Les tests d'intégration API utilisent des doubles pour la base, la messagerie et le JWKS.

## 2. Architecture configurée

```mermaid
flowchart LR
    U["Visiteur / vendeur"]
    subgraph Edge["Entrée"]
        ING["Ingress NGINX<br/>HTTPS / cert-manager"]
    end
    subgraph K8S["Kubernetes : namespace collector"]
        FE["Frontend React"]
        KC["Keycloak<br/>OIDC"]
        API["API NestJS<br/>Prisma"]
        MQ["RabbitMQ"]
        WK["Worker NestJS"]
        JOB["Job migration Prisma"]
        SEC["Secrets Kubernetes"]
    end
    DB[("PostgreSQL externe<br/>Cloud SQL attendu")]
    GSM["GCP Secret Manager"]
    ESO["External Secrets<br/>Workload Identity"]

    U -->|HTTPS| ING
    ING --> FE
    ING --> API
    ING --> KC
    FE -->|API / OIDC PKCE| ING
    API -->|JWKS| KC
    API -->|SQL| DB
    KC -->|SQL| DB
    API -->|article.submitted| MQ
    MQ --> WK
    WK -->|résultat| MQ
    MQ --> API
    JOB -->|migration SQL| DB
    GSM --> ESO --> SEC
    SEC -.-> API
    SEC -.-> WK
    SEC -.-> KC
    SEC -.-> MQ
    SEC -.-> JOB
```

- Compose démarre uniquement les dépendances locales ; Vault y fonctionne en mode développement et n'est pas connecté aux applications.
- Les values et manifests Kubernetes visent un projet GCP et des hôtes précis. Cloud SQL, réseau privé, registre, IAM et Workload Identity sont des prérequis extérieurs au dépôt ; ils ne sont pas provisionnés par ses manifests.
- Les manifests actuels ne constituent pas une configuration Minikube prête à déployer. Le Job Helm installe Prisma depuis npm à l'exécution et nécessite donc un accès réseau.
- Le contexte Kubernetes consulté lors de la revue pointait vers `cesi-projet-indiv`, mais les manifests visent `collector-project-516507` : confirmer le contexte et les droits avant toute action.

### Observabilité

```mermaid
flowchart LR
    ING["Ingress NGINX<br/>:10254"]
    SM["ServiceMonitor"]
    PROM["Prometheus"]
    POD["Logs des pods"]
    PT["Promtail"]
    LOKI["Loki"]
    GRAF["Grafana"]
    PROM -->|scrape| SM --> ING
    POD --> PT --> LOKI
    GRAF -->|requêtes| PROM
    GRAF -->|requêtes| LOKI
```

Le dashboard utilise les métriques Ingress et les logs ; il n'établit pas l'existence de métriques natives API/worker. Ses requêtes Loki ciblent `default`, alors que les manifests GKE utilisent `collector`. Grafana cible `grafana.localhost` avec un émetteur auto-signé. Adapter et vérifier ces éléments, les datasources et les cibles Prometheus. Les alertes par défaut et Alertmanager sont désactivés.

## 3. CI/CD configurée

```mermaid
flowchart TD
    PR["PR ou push main"] --> T["Workflow infra @main<br/>npm ci, lint et tests si disponibles"]
    T --> AUD["npm audit --omit=dev<br/>seuil high"]
    AUD --> BUILD["Build amd64"]
    BUILD --> SCAN["Trivy HIGH / CRITICAL<br/>ignore-unfixed"]
    SCAN -->|push main| PUB["Build amd64 + arm64<br/>Artifact Registry : SHA et staging"]
    SCAN -->|PR| END["Fin workflow réutilisable"]
    PUB --> END
    END --> SONAR["Sonar API / worker selon leur workflow"]
    REL["Release publiée"] --> ENV["Environnement GitHub prod"]
    ENV --> CHECK["Vérifier commit sur main<br/>et image du SHA"]
    CHECK --> TAG["Tags prod et version<br/>sur le digest existant"]
    TAG -.-> DEP["Déploiement Helm manuel<br/>non réalisé par le workflow"]
```

Les services appellent le workflow infra via `@main`, pas nécessairement la branche infra revue. Le lint et les tests utilisent `--if-present` ; le frontend ne définit pas de script lint. La publication sur `main` intervient avant le job Sonar de l'API. Trivy ignore les vulnérabilités sans correctif et scanne l'image amd64 locale avant un nouveau build multiarchitecture.

Les values ciblent le dépôt Artifact Registry `docker`, tandis que le workflow utilise `collector` par défaut : vérifier les variables et les images réellement disponibles. La promotion ajoute des tags mais ne déploie pas l'application. Les protections de branche, les approbations et les résultats de CI distants restent à vérifier.

## 4. Tests et preuves

| Type               | Vérification locale du 2 décembre 2026                                                          | Limite                                                                                   |
| ------------------ | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Tests automatiques | API : 27 tests, dont intégration ; worker : 12 ; frontend : 19.                                 | Résultats locaux sur les branches examinées ; preuves de CI à relever.                   |
| Intégration        | API : tests HTTP, authentification et autorisation avec JWKS local.                             | Base et messagerie simulées ; pas de flux distribué complet.                             |
| Infra              | `docker compose config --quiet`, `helm lint`, rendu des trois services et `k6 inspect` réussis. | Validation statique seulement, sans démarrage ni déploiement.                            |
| Charge             | Ancien résultat : p95 GET 466 ms, POST 679 ms, 0 % d'erreur sur 9 173 requêtes.                 | Historique, avant pagination et throttling ; worker arrêté, résultats bruts à retrouver. |

Avant soutenance : confirmer le bon contexte et les droits, collecter les runs CI et les rapports de scan, prouver TLS et au moins une collecte d'observabilité, démontrer acceptation/rejet et rejouer k6 sur un environnement isolé. Le script crée des articles, désactive la vérification TLS et peut produire des 429 avec les limites actuelles.

La consigne ne pénalise pas l'absence de déploiement CI en préproduction ; la grille valorise néanmoins l'exécution en environnement managé ainsi que la démonstration de disponibilité et de montée en charge. Consulter la [matrice et le plan priorisé](07-revue-projet-et-evaluation.md).
