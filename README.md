# tamagotchi-service

API et interface du Tamagotchi as a Service du showroom Kubernetes
(<https://khalilaliouich.com>). Des créatures virtuelles vivent comme des pods ; chaque action
devient un événement Kafka (Strimzi) et une métrique Prometheus ; les données sont dans
PostgreSQL (CloudNativePG).

| Dossier | Rôle |
|---|---|
| `api/` | API Node.js (PostgreSQL, publication Kafka, métriques) |
| `frontend/` | Interface web servie par nginx |
| `api-deployment.yaml`, `frontend-deployment.yaml` | Manifestes lus par ArgoCD |

## Chaîne de déploiement

1. Un push sur `main` lance GitHub Actions (`.github/workflows/deploy.yaml`) sur un runner ARM64.
2. Le workflow vérifie l'API, construit les deux images et les envoie sur GHCR
   (`ghcr.io/kaliouich/tamagotchi-api` et `tamagotchi-frontend`, taguées avec le commit).
3. Il commite le nouveau tag dans les manifestes (`chore: deploy version … [skip ci]`).
4. ArgoCD (synchronisation automatique) déploie sur le cluster.

Aucun secret n'est stocké ici : le workflow n'utilise que le jeton `GITHUB_TOKEN` fourni par GitHub,
et le mot de passe de la base est lu dans un Secret Kubernetes généré par l'opérateur.
