Cette page décrit les protections contre le vol de session, l'exécution de code saisi (XSS) et les requêtes envoyées à l'insu de l'utilisateur (CSRF). Le compte et la session eux-mêmes sont décrits dans [Authentification](Authentification).

## État des lieux

| Point vérifié | Écart constaté | Correction |
|---|---|---|
| Accès sans session | Aucun : `401` | - |
| Cookie de session | Aucun : `HttpOnly`, `Secure`, `SameSite=Lax` | - |
| Écriture en `GET` | Aucun : les `GET` ne font que lire | - |
| Affichage des saisies | Aucun : ni `innerHTML`, ni `dangerouslySetInnerHTML` dans le client | Test ajouté |
| Longueur des saisies | Libellé de dépense et email sans maximum | 50 et 254 caractères |
| Origine des écritures | Non vérifiée par l'API | `403` si `Origin` n'est pas `CLIENT_ORIGIN` |
| Jeton CSRF | Absent | `403` sans jeton valide |
| Origine autorisée par le CORS | Aucun : `CLIENT_ORIGIN` exacte, avec les cookies, jamais `*` | Test ajouté |
| Réponse au preflight | `200` au lieu de `204` | `204` |
| CSP | Absente | Configurée dans Caddy, active en ligne et dans les e2e |
| HTTPS | Absent : ni redirection, ni HSTS | Actif en ligne : redirection par Railway, HSTS envoyé par Caddy et l'API |

Les choix faits pour les quatre dernières lignes sont expliqués dans [CORS, CSP et HTTPS](CORS-CSP-HTTPS).

## CSRF

Le navigateur joint le cookie de session à une requête même si une autre page la déclenche. Le cookie prouve donc qui est l'utilisateur, pas que la demande vient de l'application. Trois protections se complètent :

| Protection | Bloque | Limite |
|---|---|---|
| `SameSite=Lax` | L'envoi du cookie avec les écritures d'un autre site | Un sous-domaine compromis fait partie du même site |
| Vérification de `Origin` | Les écritures d'une autre origine, sur toutes les routes | Une requête sans `Origin` est acceptée, car l'application mobile peut ne pas l'envoyer |
| Jeton `X-CSRF-Token` | Les écritures avec la session mais sans la preuve | Ne protège pas d'une XSS |

```mermaid
sequenceDiagram
    participant E as Site tiers
    participant A as Application
    participant S as API

    A->>S: POST /login
    S-->>A: Cookie de session + csrf_token (JSON)
    Note over A: Garde le jeton en mémoire
    A->>S: POST /categories, cookie + X-CSRF-Token
    S-->>A: 201
    E->>S: POST /categories, cookie sans jeton
    S-->>E: 403, rien n'est modifié
```

- **Fabrication** : le jeton est l'empreinte SHA-256 de `csrf:` suivi du jeton de session ([`session.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/session.rs)). Il est lié à la session et recalculé à chaque vérification, donc jamais stocké.
- **Obtention** : `/login` et `/me` le renvoient dans le champ `csrf_token`. L'application le garde en mémoire, et le récupère par `/me` après un rechargement. Un cookie lisible par le client n'aurait marché ni sur mobile, ni avec une API sur un autre domaine.
- **Vérification** : `AuthUser` l'exige sur chaque `POST`, `PUT` et `DELETE` ([`csrf.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/csrf.rs)). Une nouvelle route est protégée dès qu'elle utilise `AuthUser`.
- **`/login` et `/register`** n'ont pas encore de session : seule l'origine y est vérifiée.

Sans session, une écriture répond `401`. Avec une session mais sans jeton valide, `403` « requête refusée ».

## XSS

Un texte comme `<img src=x onerror="alert(1)">` est une saisie valide : il est enregistré tel quel et affiché comme du texte. Les composants `<Text>` de React Native échappent leur contenu, sur le web comme sur mobile. Il ne faut donc jamais insérer une saisie avec `innerHTML` ou `dangerouslySetInnerHTML` ; si du HTML devenait nécessaire, il devrait passer par DOMPurify.

L'API valide le type et la longueur des saisies, mais ne retire pas les balises : c'est l'affichage qui les rend inoffensives.

## Tests

Les scénarios sont dans `e2e/tests/security.spec.ts` ([lancer les tests](Tests-e2e)) :

| Cible | Scénario | Attendu |
|---|---|---|
| Authentification | `/me` sans session, puis connecté | `401`, puis `200` |
| Cookie | Attributs après connexion | `HttpOnly`, `Secure`, `SameSite=Lax`, invisible dans `document.cookie` |
| XSS | `<img src=x onerror="alert(1)">` en nom de catégorie et en libellé de dépense | Affiché comme texte, aucune alerte |
| CSRF | Les six écritures de catégories et de dépenses, avec la session mais sans jeton | `403`, données inchangées |
| Origine | Les mêmes écritures, avec le jeton mais depuis une autre origine | `403`, données inchangées |
| Témoin | Une écriture avec la session et le jeton | `201` |

Les scénarios CORS, CSP et HSTS sont dans [CORS, CSP et HTTPS](CORS-CSP-HTTPS#tests).

## Limites actuelles

- La CSP limite les dégâts d'une éventuelle XSS, mais seulement sur le web.
- Après une reconnexion dans un onglet, les autres gardent l'ancien jeton : leurs écritures répondent `403` jusqu'au rechargement de la page.
- `SameSite=Lax` suppose que le client et l'API sont sur le même site. Sur deux sites différents, il faudrait `SameSite=None; Secure`.
