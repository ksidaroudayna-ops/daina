
# Task Manager — Angular + Spring Boot + MariaDB

Application simple de gestion de tâches (ajouter, cocher, supprimer),
conteneurisée avec Docker et supervisée avec Prometheus et Grafana.

## Stack

- Frontend : Angular (nginx), port 4200
- Backend : Spring Boot, port 8082 (8080 dans le conteneur)
- Base de données : MariaDB 11
- Monitoring : Prometheus (9090) + Grafana (3000)
- CI/CD : GitHub Actions + Jenkins (8090)

## Structure

```
.
├── backend/                 Spring Boot
├── frontend/                Angular + nginx
├── database/init.sql        Création base + utilisateur + table
├── prometheus/              Configuration Prometheus
├── grafana/                 Configuration Grafana
├── jenkins/                 Service Jenkins
├── Jenkinsfile              Pipeline CI/CD
├── docker-compose.yml
├── docker-compose.override.yml
└── .github/workflows/       GitHub Actions
```

## Démarrage rapide

Prérequis : Docker et Docker Compose.

```bash
git clone https://github.com/ksidaroudayna-ops/daina.git
cd daina
git checkout develop
docker compose up -d --build
```

## Accès

| Service     | URL                                 |
|-------------|-------------------------------------|
| Application | http://localhost:4200               |
| API         | http://localhost:8082/api/tasks     |
| Prometheus  | http://localhost:9090               |
| Grafana     | http://localhost:3000 (admin/admin) |
| Jenkins     | http://localhost:8090               |

## Tester le backend

```bash
curl http://localhost:8082/api/tasks
curl -X POST -H "Content-Type: application/json" \
  -d '{"title":"Test","done":false}' http://localhost:8082/api/tasks
```

## Monitoring

Le backend expose ses métriques sur `/actuator/prometheus`.
Prometheus les collecte, Grafana les affiche
(datasource `http://prometheus:9090`).


