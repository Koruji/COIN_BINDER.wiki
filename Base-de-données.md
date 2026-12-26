L'API enregistre ses données dans **PostgreSQL 18**, avec [`sqlx`](https://github.com/launchbadge/sqlx). Le schéma complet est dans [`api/migrations`](https://github.com/Koruji/COIN_BINDER/tree/develop/api/migrations).

## Schéma

```mermaid
erDiagram
    users ||--o{ session : ouvre
    users ||--o{ category : possede
    users ||--o{ expense : possede
    category ||--o{ expense : contient

    users {
        bigint id PK
        text email UK
        text password_hash
        timestamptz created_at
    }
    session {
        text token_hash PK
        bigint user_id FK
        timestamptz expires_at
        timestamptz created_at
    }
    category {
        bigint id PK
        bigint user_id FK
        text label
        bigint amount
        text month
        timestamptz created_at
    }
    expense {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        text month
        text label
        bigint amount
        timestamptz created_at
    }
```

- **Montants** : des entiers, en centimes.
- **Mois** : un texte `YYYY-MM`. `category.month` est vide pour une catégorie récurrente.
- **Dates** : `TIMESTAMPTZ`, à la seconde. Le JSON les renvoie en UTC, comme `2026-10-01T09:30:00Z`.
- **`category.amount`** : le cumul de tous les mois, tenu à jour par le trigger `expense_amount` à chaque ajout, modification ou suppression de dépense.

L'API valide les saisies, et la base refuse en plus un montant négatif ou nul, un libellé vide et un mois invalide. Supprimer un utilisateur ou une catégorie supprime ce qui en dépend.

## Bases

| | Développement | E2e | Tests de l'API |
|---|---|---|---|
| Service Docker | `db`, port 5432 | `db-e2e` | `db` |
| Base | `coin_binder` | `coin_binder_e2e` | Une base neuve par test |
| Données | Conservées dans le volume `db_data` | En mémoire, perdues à l'arrêt du conteneur | Supprimées après chaque test réussi |

En ligne, la base est hébergée par Railway et sauvegardée chaque nuit : voir [Déploiement](Déploiement).

En CI, un service PostgreSQL est démarré dans chaque job qui en a besoin.

L'API se connecte avec `DATABASE_URL`. L'identifiant et le mot de passe du dépôt ne servent qu'au développement et à la CI.

## Migrations

Les migrations sont appliquées au démarrage de l'API, dans l'ordre de leur numéro. `sqlx` enregistre l'empreinte de chacune et refuse de démarrer si une migration déjà appliquée a changé :

- pour modifier le schéma, ajouter un fichier `0002_….sql`, sans toucher aux précédents ;
- les fichiers `.sql` gardent des fins de ligne `LF` sur tous les systèmes, grâce à [`.gitattributes`](https://github.com/Koruji/COIN_BINDER/blob/develop/.gitattributes).

## Commandes utiles

Ouvrir la base de développement :

```bash
docker compose exec db psql -U coin_binder
```

La vider entièrement, puis recréer le schéma :

```bash
docker compose exec db psql -U coin_binder -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public"
docker compose restart api
```

`docker compose down` conserve les données. `docker compose down -v` supprime tous les volumes, donc la base de développement.

## Écrire une requête

- Les paramètres se notent `$1`, `$2`…, dans l'ordre des `.bind()`.
- `SUM` sur un `BIGINT` renvoie un `NUMERIC` : ajouter `::BIGINT` pour le lire en `i64`.
- Sans `ORDER BY`, l'ordre des lignes n'est pas garanti et peut changer après une modification.
- Le contenu des requêtes n'est pas vérifié à la compilation : chacune doit être couverte par un test.

Un test qui a besoin de la base utilise `#[sqlx::test]` et reçoit une base vide, avec le schéma :

```rust
#[sqlx::test]
async fn creates_a_trimmed_category_and_lists_it(pool: Db) {
```

## Limites actuelles

- Les données des anciennes bases SQLite ne sont pas reprises.
- Une migration n'a pas de retour en arrière automatique ([détail](Déploiement#retour-en-arrière)).
