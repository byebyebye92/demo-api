# demo-api

Petite API Express utilisée pour le projet fil rouge CI/CD.

- `GET /health` : état du service
- `GET /api/hello` : message + version déployée

Lancer en local : `docker compose up -d --build` puis http://localhost:3000/api/hello
