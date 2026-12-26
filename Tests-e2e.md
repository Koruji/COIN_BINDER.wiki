Les tests de bout en bout (e2e) pilotent l'application web dans un vrai navigateur, comme un utilisateur, face à la vraie API et à une vraie base PostgreSQL. Ils s'appuient sur [Playwright](https://playwright.dev) et se trouvent dans le dossier `e2e`.

## Ce qui est couvert

| Fichier | Parcours |
|---|---|
| `smoke.spec.ts` | L'accueil s'affiche avec le bouton « Gérer les catégories » |
| `auth.spec.ts` | Inscription, session conservée après rechargement, déconnexion, reconnexion, refus d'un mauvais mot de passe |
| `security.spec.ts` | Accès à `/me`, attributs du cookie, HTML saisi affiché comme texte, écritures refusées sans jeton CSRF ou depuis une autre origine ([détail](Sécurité#tests)) |
| `cors-csp.spec.ts` | Preflight, lecture de l'API réservée au client, CSP sans violation, script injecté bloqué, HSTS ([détail](CORS-CSP-HTTPS#tests)) |
| `categories.spec.ts` | Ajout d'une catégorie récurrente ou ponctuelle, renommage, annulation du renommage |
| `expenses.spec.ts` | Ajout, modification, suppression (avec confirmation) et déplacement d'une dépense |
| `one-month.spec.ts` | Pastille de mois sur la barre et tag « Ponctuelle » dans la gestion des dépenses, absents sur une catégorie récurrente |

Chaque parcours tourne deux fois : en navigateur de bureau (`desktop`) et avec un écran de téléphone (`mobile`, Pixel 7).

Avant eux, `auth.setup.ts` crée un compte depuis l'écran d'inscription et enregistre sa session dans `test-results/session.json`. Les parcours la réutilisent et démarrent donc connectés, sauf `auth.spec.ts` et `security.spec.ts`, qui partent sans session.

Le ratio de chaque catégorie n'est pas testé ici : la barre n'affiche aucun texte, et le calcul est déjà vérifié par les tests de l'API. La suppression d'une catégorie, le refus d'un doublon et le changement de mois ne sont pas encore couverts.

## Lancer les tests

```bash
cd e2e
npm install
npx playwright install chromium
npm test
```

Playwright démarre tout seul les serveurs dont il a besoin. En local, il réutilise l'API si elle tourne déjà. Le client, lui, est reconstruit à chaque lancement, pour ne jamais tester une ancienne version :

| | En local | En CI |
|---|---|---|
| API | `docker compose up api-e2e`, sur `http://localhost:3100` | `cargo run`, sur `http://localhost:3000` |
| Base | `db-e2e`, démarrée avec `api-e2e` | Service PostgreSQL du job |
| Client web | `expo export`, puis Caddy (`web-e2e`), sur `http://localhost:8082` et `https://localhost:8443` | idem |

Le client testé est donc le build de production, servi avec la CSP active. Docker est nécessaire, y compris en CI.

Il faut passer par `npm test` plutôt que `npx playwright test` : la commande supprime d'abord l'ancien conteneur `web-e2e`, qui peut rester allumé sous Windows et occuper le port.

Les e2e ont leur propre base, séparée de celle de développement ([détail](Base-de-données#bases)). Les tests créent des données au nom unique et ne les nettoient pas. La base est en mémoire : pour repartir d'une base vide, il suffit d'arrêter ses conteneurs.

```bash
docker compose stop api-e2e db-e2e
```

Après un lancement, `npx playwright show-report` ouvre le rapport HTML : chaque test y détaille ses étapes, avec une capture en cas d'échec.

## Écrire un test

Un test suit quatre temps : créer des données au nom unique, se placer dans l'état voulu, agir comme un utilisateur, puis vérifier ce qui est affiché.

- Les éléments se retrouvent par rôle et par libellé (`getByRole("button", { name: "Renommer Loisirs" })`), jamais par classe CSS. Sur le web, `accessibilityLabel` devient `aria-label` : un libellé modifié casse donc le test, et c'est voulu.
- Les attentes (`expect(...).toBeVisible()`) réessayent seules pendant quelques secondes. Il ne faut pas ajouter de pause fixe.
- Les étapes communes (créer un compte, créer des catégories, ouvrir les dépenses d'une catégorie) sont dans `tests/helpers.ts`.

## Intégration continue

Le workflow `ci-e2e.yml` lance ces tests sur chaque pull request qui touche l'API, le client, le dossier `e2e` ou `docker-compose.yml`, et à chaque push sur `main` ou `develop`. Le rapport HTML est conservé 14 jours dans les artefacts du run.
