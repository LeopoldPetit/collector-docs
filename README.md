# collector-docs

Livrables écrits du projet **Collector.shop**, réalisé dans le cadre du bloc de compétences _"Superviser et assurer le développement des applications logicielles"_.

## Rôle dans le projet

Ce repo centralise toute la documentation transverse qui n'appartient pas à un service applicatif en particulier :

- Indicateurs qualité (ISO 25010) et justification anti dette technique
- Cycle de vie DevSecOps détaillé
- Cartographie des compétences et plan de formation
- Protocole d'expérimentation bac à sable (RabbitMQ, Keycloak, Minikube)
- Backlog complet et schémas d'architecture / CI/CD
- Plan de remédiation sécurité (phase 3)
- [Revue des six dépôts et matrice d'évaluation](docs/07-revue-projet-et-evaluation.md)
- [Backlog, architecture et chaîne CI/CD configurée](docs/05-backlog-architecture-cicd.md)

La revue fait foi pour l'état des branches examinées le 2 décembre 2026.
Les documents antérieurs peuvent contenir des mesures ou des descriptions historiques ;
elles ne constituent pas une preuve du déploiement ou de la CI actuelle.

## Contexte du projet

**US mère** : _"Publication d'un article par un vendeur avec contrôle automatique avant mise en vente"_.

Le prototype couvre : processus qualité (ISO 25010), pipeline CI/CD + tests, sécurité minimale, une fonctionnalité métier, et un plan de remédiation sécurité.

## Repos du projet

| Repo                                                                                         | Contenu                                                                         |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [`collector-infra`](https://github.com/LeopoldPetit/collector-infra)                         | Docker Compose, charts Helm, workflows CI/CD réutilisables, Vault, cert-manager |
| [`collector-catalog-api`](https://github.com/LeopoldPetit/collector-catalog-api)             | API métier NestJS (articles, catégories, orchestration du contrôle)             |
| [`collector-moderation-worker`](https://github.com/LeopoldPetit/collector-moderation-worker) | Worker de contrôle automatisé (consommateur RabbitMQ)                           |
| [`collector-frontend`](https://github.com/LeopoldPetit/collector-frontend)                   | App React (catalogue public + espace vendeur)                                   |
| [`collector-dashboard`](https://github.com/LeopoldPetit/collector-dashboard)                 | Dashboard générique et collecte de métriques Collector à raccorder              |
| `collector-docs`                                                                             | Ce repo — livrables écrits                                                      |

## Les 3 phases du projet

| Phase                                 | Contenu                                                                                                          | Repos concernés                                                                                 |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Phase 1 — Structuration               | Indicateurs qualité, cycle DevSecOps, schéma CI/CD, compétences/formation                                        | `collector-docs`, `collector-infra`                                                             |
| Phase 2 — Développement & déploiement | Backlog détaillé, archi technique, expérimentations, implémentation POC, pipeline CI/CD, sécurité, observabilité | `collector-infra`, `collector-catalog-api`, `collector-moderation-worker`, `collector-frontend` |
| Phase 3 — Remédiation                 | Analyse des résultats de tests/métriques, vulnérabilités, plan de remédiation priorisé                           | `collector-docs`                                                                                |

## Livrable final

Soutenance individuelle (20 min de présentation + 15 min d'échange) devant jury.

## Contrôles avant commit

Installer Python 3 et [pipx](https://pipx.pypa.io/stable/installation/), puis,
à la racine de ce clone :

```bash
pipx install pre-commit  # une seule fois
pre-commit install
pre-commit run --all-files  # contrôle manuel facultatif
```

Le hook contrôle automatiquement les fichiers indexés et bloque le commit en
cas d'échec. Si un contrôle corrige un fichier, vérifier la correction,
l'indexer avec `git add` et relancer le commit. Installer le hook dans chaque
clone. Il vérifie les espaces, fins de fichier et de ligne, la syntaxe YAML,
la taille des fichiers, les marqueurs de conflit et les clés privées ; il ne
remplace pas les autres validations ni la CI.
