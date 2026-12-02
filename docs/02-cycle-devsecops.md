# Cycle de vie DevSecOps détaillé — Collector.shop

> Description historique à recouper avec la [revue du 2 décembre 2026](07-revue-projet-et-evaluation.md). La CI distante, les protections de branches et le déploiement courant n'ont pas pu être vérifiés. Les mentions GHCR, Vault non intégré, absence de rate limiting, seuils et volumes de tests ci-dessous peuvent être dépassées.

Ce document détaille, pour chaque étape du cycle de vie, les mesures de sécurité prévues dans le plan général, leur état réel dans le POC et les preuves associées.

Statuts utilisés :

- **Réalisé** : en place et vérifié.
- **Partiel** : en place en partie, écart documenté.
- **Non réalisé** : prévu, pas encore mis en œuvre. Repris dans le [plan de remédiation](06-plan-remediation-securite.md).

## 1. Vue d'ensemble

```mermaid
flowchart LR
    P[Plan] --> C[Code]
    C --> B[Build]
    B --> T[Test]
    T --> R[Release]
    R --> D[Deploy]
    D --> O[Operate]
    O --> M[Monitor]
    M -. retour d'expérience .-> P
```

## 2. Détail par étape

### 2.1 Plan

| Mesure                                                                          | Statut  | Preuve ou écart                                                                                                          |
| ------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------ |
| Modélisation des menaces (STRIDE simplifié) sur le flux « publication article » | Partiel | Le flux est décrit dans le plan général (vendeur, API, RabbitMQ, worker, résultat). La matrice STRIDE n'est pas rédigée. |
| Périmètre fonctionnel sécurisé : seul un vendeur publie                         | Réalisé | `@Roles('vendeur')` sur `POST /articles`, `RolesGuard`, identifiant vendeur = claim `sub` du JWT.                        |

### 2.2 Code

| Mesure                                     | Statut     | Preuve ou écart                                                                              |
| ------------------------------------------ | ---------- | -------------------------------------------------------------------------------------------- |
| Linting dans le pipeline                   | Partiel    | Le workflow utilise `npm run lint --if-present` ; le frontend ne définit pas de script lint. |
| SAST avec règles de sécurité ESLint        | Partiel    | Lint actif. Les règles de sécurité spécifiques ne sont pas démontrées dans ce POC.           |
| Revue de code obligatoire via Pull Request | À vérifier | Les protections et règles GitHub ne sont pas vérifiées dans cette revue.                     |
| Conventions de commit                      | Réalisé    | Format `type(scope): description`, un commit par tâche du backlog.                           |

### 2.3 Build

| Mesure                                         | Statut     | Preuve ou écart                                                                                                                  |
| ---------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Scan des dépendances (SCA)                     | Configuré  | `npm audit --omit=dev --audit-level=high` est configuré ; résultat actuel non vérifié.                                           |
| Gestion des secrets                            | À vérifier | Exemples de développement et External Secrets existent ; aucune conclusion exhaustive sur l'absence de secrets ni leur rotation. |
| Secrets runtime                                | Partiel    | Vault est présent en développement ; External Secrets / GCP Secret Manager est configuré, sans preuve de déploiement vérifiée.   |
| Image de base minimale et utilisateur non-root | Réalisé    | Image `node:22-alpine`, `apk upgrade`, npm retiré de l'image d'exécution, `USER node`.                                           |

### 2.4 Test

| Mesure                                                              | Statut             | Preuve ou écart                                                                                                                                           |
| ------------------------------------------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tests unitaires avec couverture                                     | Réalisé localement | API : 27 tests, worker : 12 tests, frontend : 19 tests. Seuils configurés pour les trois services.                                                        |
| Tests d'intégration                                                 | Réalisé            | `articles.integration.spec.ts` : JWKS RSA local, vérification des 401 (sans token) et 403 (rôle acheteur).                                                |
| Tests de non-régression sécurité                                    | Réalisé            | Cas couverts dans le test d'intégration : accès non authentifié refusé, rôle insuffisant refusé, vendeur autorisé.                                        |
| Tests d'acceptation de bout en bout (Supertest sur le flux complet) | Partiel            | Le flux est validé manuellement (API, RabbitMQ, worker, résultat). Il n'est pas encore automatisé dans la CI.                                             |
| Test de charge                                                      | Historique         | Script k6 et résultat ancien ; nouvelle mesure nécessaire après pagination et throttling. Voir [indicateurs qualité](01-indicateurs-qualite-iso25010.md). |

### 2.5 Release

| Mesure                         | Statut      | Preuve ou écart                                                                                                                        |
| ------------------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Scan de l'image Docker (Trivy) | Configuré   | Trivy `CRITICAL,HIGH`, `exit-code 1`, ignore les failles sans correctif ; scan amd64 uniquement avant nouveau build multiarchitecture. |
| Publication de l'image         | Configurée  | Artifact Registry sur push `main`, puis promotion par tags. Publication et digest distants non vérifiés.                               |
| Signature des images           | Non réalisé | Pas de signature (cosign) à ce stade.                                                                                                  |
| Changelog                      | Non réalisé | Pas de fichier de changelog généré. Les messages de commit suivent la convention pour un futur changelog automatique.                  |

### 2.6 Deploy

| Mesure             | Statut      | Preuve ou écart                                                                                                                                            |
| ------------------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Déploiement Helm   | Configuré   | Chart générique et values par service validés statiquement ; déploiement courant non vérifié.                                                              |
| Images par tag SHA | Configuré   | Les values pointent vers Artifact Registry ; correspondance avec les images exécutées non vérifiée.                                                        |
| HTTPS / TLS        | Partiel     | Ingress NGINX exposé en HTTPS (`https://shop.localhost:8443`). Le `ClusterIssuer` cert-manager est fourni, mais les certificats Minikube sont auto-signés. |
| Network policies   | Non réalisé | Aucune `NetworkPolicy` dans les charts.                                                                                                                    |
| Secrets runtime    | Partiel     | External Secrets / GCP Secret Manager configuré ; fonctionnement courant non vérifié.                                                                      |

### 2.7 Operate

| Mesure                                           | Statut      | Preuve ou écart                                                                                                                    |
| ------------------------------------------------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Authentification et autorisation OIDC (Keycloak) | Réalisé     | Realm `collector-shop`, client public `collector-frontend`, rôles `vendeur` et `acheteur`. JWT vérifié côté API via JWKS (`jose`). |
| Durée de vie des tokens                          | Réalisé     | Access token de 300 secondes.                                                                                                      |
| Rotation des secrets                             | Non réalisé | Pas de rotation automatisée. Dépend de l'intégration Vault.                                                                        |
| Rate limiting sur l'API                          | Partiel     | Throttling GET liste et POST présent et testé localement ; stockage local et environnement multi-réplicas à vérifier.              |

### 2.8 Monitor

| Mesure                                                          | Statut      | Preuve ou écart                                                                |
| --------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------ |
| Logs centralisés (Loki)                                         | Configuré   | Configuration présente ; logs consultables selon les observations historiques. |
| Métriques (Prometheus)                                          | Configuré   | Métriques Ingress documentées historiquement ; collecte actuelle non vérifiée. |
| Dashboard Grafana                                               | Configuré   | Configuration et dashboard présents ; déploiement actuel non vérifié.          |
| Alerting sur anomalies (pics de 5xx, échecs d'authentification) | Non réalisé | Pas de règle d'alerte démontrée.                                               |

## 3. Synthèse

Les statuts et preuves à jour sont consolidés dans la [revue et son plan d'action](07-revue-projet-et-evaluation.md#5-plan-daction-priorisé).
