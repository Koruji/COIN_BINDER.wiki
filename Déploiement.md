L'application est en ligne sur [Railway](https://railway.com), en Europe (Amsterdam) :

- client : [app.coinbinder.fr](https://app.coinbinder.fr)
- API : [api.coinbinder.fr](https://api.coinbinder.fr/health)

## Vue d'ensemble

```mermaid
flowchart LR
    N[Navigateur] -->|https| W[web : Caddy]
    N -->|https| A[api : Rust]
    A -->|réseau privé| P[(Postgres)]
    B[backup : chaque nuit] -->|réseau privé| P
    B --> S[(backups : stockage)]
```

| Service | Dossier | Image | Rôle |
|---|---|---|---|
| `web` | `/client` | [`client/Dockerfile`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/Dockerfile) | Sert le build web avec Caddy |
| `api` | `/api` | [`api/Dockerfile`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/Dockerfile) | API, applique les migrations au démarrage |
| `Postgres` | - | Modèle PostgreSQL 18 de Railway | Base de données, sans accès depuis Internet |
| `backup` | `/backup` | [`backup/Dockerfile`](https://github.com/Koruji/COIN_BINDER/blob/develop/backup/Dockerfile) | Sauvegarde la base chaque nuit |
| `backups` | - | Stockage Railway | Garde les sauvegardes, sans accès public |

Le domaine est chez OVH. Pour `app` comme pour `api`, la zone DNS contient un `CNAME` vers Railway et un `TXT` `_railway-verify` qui prouve la propriété du domaine. Railway obtient et renouvelle les certificats HTTPS.

## Mettre en ligne

Un push sur la branche suivie par Railway reconstruit les services et les remplace. Avant de basculer, Railway attend une réponse correcte de `/health` pour `api` et de `/` pour `web`. Sinon, l'ancienne version reste en ligne.

Pour vérifier après coup : l'état des services dans Railway, puis [`/health`](https://api.coinbinder.fr/health), qui doit répondre `ok`.

## Variables

Elles se règlent dans l'onglet **Variables** de chaque service. `${{…}}` est une référence : Railway fournit la valeur, qui n'est jamais copiée.

| Service | Variable | Valeur |
|---|---|---|
| `api` | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
| `api` | `CLIENT_ORIGIN` | `https://app.coinbinder.fr`, sans `/` final |
| `api` | `PORT` | `3000`, pour le contrôle de santé |
| `web` | `EXPO_PUBLIC_API_URL` | `https://api.coinbinder.fr` |
| `web` | `PORT` | `80`, pour le contrôle de santé |
| `backup` | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
| `backup` | `BUCKET`, `ENDPOINT`, `REGION`, `ACCESS_KEY_ID`, `SECRET_ACCESS_KEY` | `${{backups.…}}`, avec le même nom |
| `backup` | `RETENTION_DAYS` | `30` |

`EXPO_PUBLIC_API_URL` est figée dans le build : la changer demande de reconstruire `web`. L'image en déduit l'adresse autorisée par la CSP, et sa construction échoue si la variable manque.

## Sauvegarde

Chaque nuit à 3 h UTC, [`backup.sh`](https://github.com/Koruji/COIN_BINDER/blob/develop/backup/backup.sh) :

1. copie la base avec `pg_dump` ;
2. vérifie que le fichier est lisible ;
3. l'envoie dans `backups`, dossier `daily` ;
4. supprime les sauvegardes de plus de 30 jours.

La moindre erreur arrête le script : une sauvegarde ratée ne supprime donc jamais les anciennes.

- **Vérifier** : service `backup`, onglet **Cron Runs**. Chaque passage doit être réussi.
- **Sauvegarder tout de suite** : même onglet, **Run now**.
- **Télécharger** : stockage `backups`, dossier `daily`, clic droit sur le fichier, **Download**.

> Une sauvegarde contient les e-mails et les mots de passe hachés. Ne pas la mettre dans le dépôt, et supprimer la copie locale après usage.

## Restauration

### 1. Préparer et contrôler le fichier

Docker est nécessaire. Les commandes se lancent dans le dossier du fichier téléchargé, à renommer `backup.dump`.

```bash
docker run -d --name restore -e POSTGRES_PASSWORD=restore postgres:18
docker cp backup.dump restore:/tmp/backup.dump
docker exec restore pg_restore --exit-on-error --single-transaction --no-owner -U postgres -d postgres /tmp/backup.dump
docker exec restore psql -U postgres -c "SELECT count(*) FROM users"
```

PostgreSQL met quelques secondes à démarrer : si la troisième commande ne se connecte pas, la relancer. Le nombre d'utilisateurs doit être cohérent. Rien n'a encore changé en production.

### 2. Remplacer la base en ligne

> Cette étape efface les données actuelles. Lancer d'abord une sauvegarde avec **Run now**, pour pouvoir revenir en arrière.

1. Arrêter l'API pour que personne n'écrive : service `api`, menu `⋮` du déploiement actif, **Remove**.
2. Dans un second terminal, ouvrir un tunnel privé vers la base. Au premier usage, l'outil demande d'enregistrer une clé SSH. Il affiche ensuite les identifiants de connexion :
   ```bash
   npx @railway/cli login
   npx @railway/cli link
   npx @railway/cli connect Postgres --tunnel-only --port 5433
   ```
3. Dans le premier terminal, restaurer. Le mot de passe demandé est celui affiché par le tunnel :
   ```bash
   docker exec restore pg_restore --no-owner -f /tmp/backup.sql /tmp/backup.dump
   docker exec -it restore psql -h host.docker.internal -p 5433 -U postgres -d railway -W -1 -v ON_ERROR_STOP=1 -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION pg_database_owner" -f /tmp/backup.sql
   ```
4. Relancer l'API : service `api`, menu `⋮` du dernier déploiement, **Redeploy**. Vérifier `/health`, puis se connecter à l'application.
5. Fermer le tunnel avec `Ctrl+C`, puis supprimer le conteneur et le fichier :
   ```bash
   docker rm -fv restore
   ```

`-1` regroupe tout dans une transaction : en cas d'erreur, la base reste comme avant.

## Retour en arrière

Si une nouvelle version pose problème : service concerné, onglet **Deployments**, menu `⋮` d'un ancien déploiement, **Rollback**. L'image et les variables de ce déploiement sont remises en place, sans reconstruction. L'offre actuelle garde les images 72 heures.

- **Le code doit être corrigé ensuite** : le prochain push remet en ligne la dernière version de la branche. Au-delà de 72 heures, annuler le commit avec `git revert` et pousser.
- **La base ne revient pas en arrière.** Si la version à annuler contenait une migration, l'ancienne API refuse de démarrer, car elle ne connaît pas cette migration. Corriger alors avec une nouvelle version, ou restaurer une sauvegarde faite avant la migration, ce qui perd les données saisies depuis.
- **Avant de publier une migration**, lancer une sauvegarde avec **Run now**.

## Coûts

L'offre Hobby coûte 5 $ par mois et inclut 5 $ de consommation. L'hébergement a une alerte par e-mail à 5 $ et une limite à 10 $ : une fois atteinte, Railway arrête tous les services, base comprise. L'assistant IA de Railway est compté à part et consomme aussi le crédit.

## Limites actuelles

- Railway suit encore `feature/23/deployment`, sans attendre la CI. Il doit passer sur `main` après la release `0.2.0`.
- Les sauvegardes sont chez le même hébergeur que la base : en télécharger une de temps en temps.
- Une sauvegarde ratée n'envoie pas d'alerte propre au projet : consulter **Cron Runs**.
- La restauration a été testée sur des bases locales, pas sur la base en ligne ni à travers le tunnel.
- Chaque version passe directement en production : il n'y a pas d'environnement de staging.
