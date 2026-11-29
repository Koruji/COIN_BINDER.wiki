## Stack

| Partie | Technologies |
|---|---|
| [`client/`](https://github.com/Koruji/COIN_BINDER/tree/develop/client) | Expo, React Native, expo-router, TypeScript, Jest |
| [`api/`](https://github.com/Koruji/COIN_BINDER/tree/develop/api) | Rust, axum, sqlx, SQLite |
| [`openapi.yaml`](https://github.com/Koruji/COIN_BINDER/blob/develop/openapi.yaml) | Contrat d'API partagé entre le client et l'API |
| [`shared/`](https://github.com/Koruji/COIN_BINDER/tree/develop/shared) | Ressources communes (logos, pièce de chargement) |

## Structure

```
.
├── api/            API REST en Rust
│   ├── migrations/ Schéma SQL (appliqué au démarrage)
│   └── src/        routes, modèles, erreurs, auth
├── client/         Application Expo / React Native
├── shared/         Logos et pièce de chargement
├── openapi.yaml    Contrat d'API
└── docker-compose.yml   Swagger UI sur le contrat
```
