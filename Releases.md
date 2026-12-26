Une release publie une version figée du projet : une branche `release/X.Y`, un tag `vX.Y.Z` posé sur `main`, et une GitHub Release générée par le workflow `release.yml`.

## Branches

| Branche | Rôle |
|---|---|
| `develop` | Travail courant : toutes les fonctionnalités y sont fusionnées par pull request |
| `release/X.Y` | Préparation d'une version, créée depuis `develop`. Seuls les correctifs y sont acceptés |
| `main` | Versions publiées uniquement. Chaque commit de `main` est une release |

## Déroulé

1. **Geler `develop`.** Les pull requests en cours (dont les e2e) sont fusionnées et la CI est au vert.
2. **Créer la branche release** depuis `develop` à jour :
   ```bash
   git checkout develop && git pull
   git checkout -b release/0.1
   ```
3. **Aligner les versions** sur `X.Y.Z`, dans un seul commit :
   - `api/Cargo.toml`
   - `openapi.yaml` (`info.version`)
   - `client/package.json` et `client/package-lock.json`
   - `client/app.json` (`expo.version`)
4. **Corriger** sur la branche release si besoin, sans nouvelle fonctionnalité.
5. **Fusionner dans `main`.** La première fois, `main` est créée depuis `release/X.Y`.
6. **Poser le tag** sur `main` :
   ```bash
   git tag -a v0.1.0 -m "v0.1.0"
   git push origin v0.1.0
   ```
7. **Refusionner `release/X.Y` dans `develop`** si elle a reçu des correctifs, pour qu'ils ne soient pas perdus.

> Pousser une branche créée depuis `origin/develop` demande `git push -u origin <branche>`. Sans cela, elle reste rattachée à `develop` et le push est refusé.

## Ce que fait le workflow

Le workflow [`release.yml`](https://github.com/Koruji/COIN_BINDER/blob/main/.github/workflows/release.yml) se déclenche sur un tag `vX.Y.Z` (trois nombres, sans suffixe).

| Étape | Contenu |
|---|---|
| Vérification des versions | Le tag doit correspondre aux quatre fichiers de version. Sinon le workflow s'arrête |
| API | `cargo test` avec PostgreSQL, puis binaire Linux en release, archivé avec les migrations |
| Client web | Tests, puis `expo export --platform web`, archivé |
| E2E | La suite Playwright, comme en CI (voir [Tests e2e](Tests-e2e)) |
| Publication | GitHub Release avec les deux archives et des notes générées automatiquement |

La publication n'a lieu que si l'API, le client et les e2e réussissent. Une version qui commence par `0.` est marquée « pré-release ».

Le client web est construit avec l'URL d'API définie dans la variable de dépôt `API_URL` (Settings, Secrets and variables, Actions, Variables). Sans elle, il appelle `http://localhost:3000`.

## En cas d'échec

Si le workflow échoue après le tag, corriger sur `release/X.Y`, la refusionner dans `main`, puis supprimer et reposer le tag :

```bash
git tag -d v0.1.0
git push origin :refs/tags/v0.1.0
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
```

Une release déjà publiée sur GitHub doit être supprimée à la main avant de reposer le tag.

## Versions publiées

| Version | Contenu |
|---|---|
| `v0.1.0` | Sprint 1 : catégories (ajout, renommage, suppression, ponctuelles), dépenses, totaux et ratios du mois, navigation, tests e2e |
