Cette page justifie la configuration qui décide qui peut lire les réponses de l'API (CORS), ce que la page peut charger ou contacter (CSP) et comment les échanges sont chiffrés (HTTPS). L'état des lieux complet et les protections XSS et CSRF sont dans [Sécurité](Sécurité).

| Protection | Appliquée par | Configurée dans |
|---|---|---|
| CORS | Le navigateur, d'après les en-têtes de l'API | [`cors.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/cors.rs) |
| CSP | Le navigateur, d'après les en-têtes de la page | [`Caddyfile`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/Caddyfile) |
| HTTPS | Railway | Domaines des services ([détail](Déploiement)) |
| HSTS | Le navigateur, d'après les en-têtes de la page et de l'API | [`Caddyfile`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/Caddyfile) et [`main.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/main.rs) |

L'application mobile n'est pas concernée par le CORS et la CSP, qui n'existent que dans un navigateur.

## CORS

Par défaut, un navigateur interdit à une page de lire la réponse d'une autre origine (protocole, domaine et port). Le client et l'API ont deux origines différentes : l'API doit donc autoriser le client, et lui seul.

| Réglage | Valeur | Pourquoi |
|---|---|---|
| `Access-Control-Allow-Origin` | La valeur exacte de `CLIENT_ORIGIN` | `*` ouvrirait l'API à tous les sites, et le navigateur le refuse avec des cookies |
| `Access-Control-Allow-Credentials` | `true` | La session est dans un cookie, envoyé par `credentials: "include"` |
| `Access-Control-Allow-Methods` | `GET`, `POST`, `PUT`, `DELETE` | Les seules méthodes de l'API |
| `Access-Control-Allow-Headers` | `Content-Type`, `X-CSRF-Token` | Les seuls en-têtes envoyés par le client |

Trois choix s'écartent d'une configuration plus large :

- **`PATCH` et `Authorization` ne sont pas autorisés** : aucune route n'utilise `PATCH`, et la session passe par un cookie. Il faudra les ajouter si l'API change.
- **`Vary: Origin` n'est pas envoyé** : il sert quand la réponse dépend de l'origine. Ici, une seule est autorisée et la réponse est toujours la même.
- **Une origine refusée ne reçoit pas d'erreur** : l'API répond avec l'origine du client, et le navigateur bloque la lecture en constatant la différence.

### Preflight

Avant une requête non simple (`PUT`, `DELETE`, JSON, `X-CSRF-Token`), le navigateur demande l'autorisation avec une requête `OPTIONS`.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant A as API

    N->>A: OPTIONS /categories, Origin du client
    A-->>N: 204, origine, méthodes et en-têtes autorisés
    N->>A: POST /categories, cookie + X-CSRF-Token
    A-->>N: 201
```

Le CORS passe avant l'authentification : un preflight n'a jamais de cookie, il serait sinon refusé en `401`. La bibliothèque `tower-http` répond `200` ; `preflight_status` remplace ce statut par `204`, puisque la réponse n'a pas de contenu.

Le CORS protège la **lecture**. Il n'empêche pas toutes les requêtes de partir : c'est le rôle de la vérification de `Origin` et du [jeton CSRF](Sécurité#csrf).

## CSP

La CSP est la dernière barrière contre une XSS : même si un script arrive dans la page, le navigateur refuse de l'exécuter.

| Directive | Valeur | Pourquoi |
|---|---|---|
| `default-src` | `'self'` | Tout ce qui n'est pas précisé ailleurs (images, polices) vient du site |
| `script-src` | `'self'` | Ni script inline, ni script externe. Le build d'Expo n'en a pas besoin |
| `style-src` | `'self' 'unsafe-inline'` | React Native Web injecte ses styles dans la page (voir plus bas) |
| `connect-src` | `'self'` et `API_URL` | Un script ne peut pas envoyer les données ailleurs avec `fetch` |
| `object-src` | `'none'` | Aucun plugin |
| `base-uri` | `'self'` | Empêche de détourner les adresses relatives avec une balise `<base>` |
| `form-action` | `'self'` | Empêche d'envoyer un formulaire vers un autre site |
| `frame-ancestors` | `'none'` | Aucun site ne peut afficher l'application dans une iframe (clickjacking) |
| `upgrade-insecure-requests` | - | Les adresses en `http` de la page sont demandées en `https` |

**`'unsafe-inline'` pour les styles** : sans lui, 23 blocages sur la page d'accueil et une mise en page cassée, car React Native Web crée ses styles pendant l'exécution. Le risque est plus faible que pour les scripts : un style injecté peut modifier l'apparence, pas exécuter de code. `script-src` reste sans exception.

`X-Content-Type-Options: nosniff` complète la CSP : le navigateur respecte le type annoncé d'un fichier.

### Mise en service

La CSP a d'abord été envoyée en `Content-Security-Policy-Report-Only` : le navigateur signale les violations dans la console sans rien bloquer. Elle est maintenant active en ligne et dans les tests e2e, avec `CSP_HEADER: Content-Security-Policy`. En local, elle reste en `Report-Only` par défaut.

`upgrade-insecure-requests` n'a aucun effet en `Report-Only`.

## HTTPS

En ligne, Railway obtient et renouvelle les certificats, et redirige `http` vers `https`. Il transmet ensuite la requête en HTTP à Caddy ou à l'API, avec l'en-tête `X-Forwarded-Proto: https`. HTTPS est aussi nécessaire à la connexion, car le cookie de session est `Secure`.

`Strict-Transport-Security: max-age=31536000` (HSTS) demande au navigateur de n'utiliser que HTTPS pendant un an après une première visite. Caddy ne l'envoie qu'en HTTPS, directement ou derrière Railway. L'API l'envoie toujours, et le navigateur l'ignore en HTTP. Pendant cette durée, un retour en `http` rendrait le site inaccessible aux visiteurs déjà venus.

## Configuration par environnement

Le client et l'API doivent être des sous-domaines du même domaine : sur deux sites différents, le cookie `SameSite=Lax` ne serait pas envoyé.

| Variable | Service | En local | E2e | En ligne |
|---|---|---|---|---|
| `CLIENT_ORIGIN` | API | `http://localhost:8081` | `http://localhost:8082` | `https://app.coinbinder.fr` |
| `EXPO_PUBLIC_API_URL` | Build du client | `http://localhost:3000` | `http://localhost:3100` | `https://api.coinbinder.fr` |
| `API_URL` | Caddy | `http://localhost:3000` | `http://localhost:3100` | Reprise de `EXPO_PUBLIC_API_URL` par l'image |
| `SITE_ADDRESS` | Caddy | `:80` | `http://localhost, https://localhost` | `:80`, derrière Railway |
| `CSP_HEADER` | Caddy | `Report-Only` | active | active, fixée par l'image |

En CI, l'API des e2e écoute sur le port 3000. `API_URL` et `EXPO_PUBLIC_API_URL` doivent être identiques, sinon la CSP bloque les appels à l'API. Il n'y a pas d'environnement de staging.

## Tests

Les scénarios sont dans `e2e/tests/cors-csp.spec.ts` ([lancer les tests](Tests-e2e)) :

| Cible | Scénario | Attendu |
|---|---|---|
| CORS | Preflight du client | `204`, origine exacte, cookies, méthodes et en-têtes autorisés |
| CORS | Preflight de `https://evil.example` | Cette origine est absente de la réponse |
| CORS | Lecture de `/me` depuis le client, puis depuis un autre site | `200`, puis bloquée par le navigateur |
| CSP | En-tête de la page | Directives du tableau ci-dessus présentes, `script-src` sans exception |
| CSP | Ajout d'une catégorie et d'une dépense, changement de page | Aucune violation |
| CSP | Script inline, `onerror` et requête vers un autre site injectés dans la page | Tous bloqués |
| HTTPS | Même page en HTTP et en HTTPS | HSTS présent en HTTPS seulement |

Deux tests unitaires dans `cors.rs` couvrent aussi le preflight, devant une route qui répond `401`.

## Limites actuelles

- La redirection et les en-têtes ont été vérifiés à la main sur le vrai domaine. Les tests automatiques ne couvrent que la version locale.
- Les violations ne s'affichent que dans la console : aucune adresse ne les collecte (`report-to`).
- La CSP n'empêche pas un script du site lui-même, par exemple une dépendance compromise, de s'exécuter.
