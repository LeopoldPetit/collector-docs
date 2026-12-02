# Indicateurs qualité ISO 25010 — Collector.shop

Ce document présente les quatre indicateurs retenus pour piloter la qualité du POC. Les valeurs sont des mesures locales ou historiques, pas des résultats CI courants ; voir la [revue](07-revue-projet-et-evaluation.md) pour les révisions et limites.

Les valeurs ci-dessous sont mesurées sur les branches de travail courantes :

- `collector-catalog-api` : `edbcb5b`
- `collector-moderation-worker` : `27ec719`
- `collector-frontend` : `f83cdb5`

## 1. Synthèse

| #   | Indicateur                                        | Caractéristique ISO 25010            | Seuil                           | Valeur mesurée                                                   | Statut                                               |
| --- | ------------------------------------------------- | ------------------------------------ | ------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------- |
| 1   | Couverture de tests (%)                           | Fiabilité, Maintenabilité            | Seuils propres à chaque service | API : 88,73 % statements ; worker : 59,34 % ; frontend : 83,55 % | Seuils locaux respectés                              |
| 2   | Dette technique, duplication, complexité          | Maintenabilité                       | Quality Gate SonarCloud         | Valeurs détaillées actuelles non relevées                        | À vérifier en CI                                     |
| 3   | Temps de réponse API p95 sous charge              | Efficacité de performance, Fiabilité | GET < 500 ms, POST < 800 ms     | Historique : GET 466 ms, POST 679 ms, 0 % d'erreur               | Non remesuré après pagination et limitation de débit |
| 4   | Vulnérabilités par sévérité (dépendances + image) | Sécurité                             | 0 critique, 0 haute             | Rapports actuels non vérifiés                                    | À mesurer ; Trivy ignore les failles sans correctif  |

## 2. Indicateur 1 — Couverture de tests

Mesure réalisée avec `npx jest --coverage` (API et worker) et `vitest run --coverage` (frontend).

| Service                       | Tests           | Statements | Branches | Functions | Lines   | Seuil bloquant |
| ----------------------------- | --------------- | ---------- | -------- | --------- | ------- | -------------- |
| `collector-catalog-api`       | 27 (2 suites)   | 88,73 %    | 70 %     | 82,75 %   | 87,70 % | Oui (Jest)     |
| `collector-moderation-worker` | 12 (2 suites)   | 59,34 %    | 72,72 %  | 76,92 %   | 63,63 % | Oui (Jest)     |
| `collector-frontend`          | 19 (5 fichiers) | 83,55 %    | 80 %     | 78,57 %   | 85 %    | Oui (Vitest)   |

Lecture :

- L'API respecte tous ses seuils. Le seuil est bloquant en CI.
- Le worker respecte ses propres seuils, moins exigeants que ceux de l'API ; augmenter la couverture utile.
- Les seuils frontend sont respectés ; `src/api.ts` n'est pas couvert dans cette mesure.

## 3. Indicateur 2 — Dette technique, duplication, complexité

- Analyse SonarCloud branchée sur les pipelines (organisation `leopoldpetit`).
- Les anciens passages des PR API #10 et worker #3 sont historiques. Le workflow API attend le Quality Gate ; celui du worker ne l'attend pas explicitement.
- Les métriques détaillées (dette en minutes, duplication en %, complexité cyclomatique, issues par sévérité) doivent être reportées depuis le tableau de bord SonarCloud au moment de la soutenance. Elles ne sont pas encore figées dans ce document.

## 4. Indicateur 3 — Temps de réponse API sous charge

Test historique k6 sur le script `collector-infra/load-tests/articles.js`, cluster Minikube, via l'Ingress. Il précède les changements de pagination et de limitation ; il ne valide pas les branches actuelles.

| Scénario        | VUs | Endpoint         | p95 mesuré | Seuil    | Erreurs |
| --------------- | --- | ---------------- | ---------- | -------- | ------- |
| `get_articles`  | 20  | `GET /articles`  | 466 ms     | < 500 ms | 0 %     |
| `post_articles` | 5   | `POST /articles` | 679 ms     | < 800 ms | 0 %     |

Bilan : 9 173 requêtes, environ 83 requêtes par seconde, 0 % d'erreur. Environ 1 730 brouillons ont été créés pendant le test.

Point d'attention historique : environ 360 Ko par réponse sans pagination et 2,7 Go reçus. Une pagination et une limitation existent désormais dans le code, mais leur effet n'a pas été remesuré. Le script historique produit maintenant potentiellement des 429 ; définir un scénario adapté et mesurer les réponses métier.

## 5. Indicateur 4 — Vulnérabilités par sévérité

Deux sources, toutes deux utilisées en CI :

- **Dépendances npm** : `npm audit --omit=dev --audit-level=high` est configuré. Un ancien relevé à zéro ne prouve pas l'état actuel.
- **Images Docker** : Trivy avec `CRITICAL,HIGH` et `exit-code 1` dans le workflow réutilisable ; `ignore-unfixed: true` exclut les vulnérabilités sans correctif. Seule l'image amd64 construite localement est scannée avant publication multiarchitecture. Rapports et CI courante non vérifiés.

Historique : le scan a détecté des failles sur l'image API (`node:22-alpine` : paquets système, dépendances npm embarquées dans npm). Elles ont été traitées : image de base mise à jour, `apk upgrade`, npm retiré de l'image d'exécution, Prisma CLI épinglé en `5.22.0`, utilisateur `node`.

## 6. Justification anti dette technique

Chaque indicateur bloque une dérive précise avant qu'elle ne s'accumule :

- **Couverture** : le seuil bloquant empêche la fusion de code non testé. Le code du POC reste modifiable sans régression invisible.
- **SonarCloud** : les données et le statut du Quality Gate restent à relever sur les révisions retenues.
- **Performance** : le test de charge est reproductible et chiffré. Une régression de p95 est détectable avant la mise en production.
- **Vulnérabilités** : le scan bloque selon ses filtres ; il ne prouve pas l'absence de CVE, notamment sans correctif.
