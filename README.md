# RoomBook – API de réservation de salles conteneurisée

Architecture : un reverse proxy nginx (port 8000) devant une API Flask, une base PostgreSQL et un cache Redis.
Deux réseaux : `frontend` (proxy, api) et `backend` (api, db, cache). Seul le proxy publie un port.

## Lancer le projet en trois commandes

```bash
git clone https://github.com/abouelfatahdouae4-sys/roombook.git && cd roombook
cp .env.example .env        # puis renseigner les valeurs
docker compose up -d --build
```

Tester : `curl http://localhost:8000/salles`

## Outils

- Adminer (profil `outils`) : `docker compose --profile outils up -d` puis http://localhost:8080
- Mise à l'échelle : `docker compose up -d --scale api=3` puis `docker compose restart proxy`
- Publication de l'image : `docker compose build` puis `docker compose push api`
