Chaque utilisateur a son compte et ne voit que ses propres catégories et dépenses. Le contrat complet des routes est dans le [Swagger](https://koruji.github.io/COIN_BINDER/).

## Vue d'ensemble

```mermaid
flowchart TB
    subgraph client["Application"]
        direction LR
        porte["AuthGate<br/>choisit l'écran à afficher"] --- contexte["AuthContext<br/>sait qui est connecté"] --- requetes["request.ts<br/>envoie le cookie et le jeton CSRF, repère les 401"]
    end
    subgraph api["API"]
        direction LR
        compte["routes/auth.rs<br/>inscription, connexion, déconnexion"]
        garde["AuthUser (auth.rs)<br/>exige une session valide, et le jeton CSRF pour écrire"]
        donnees["Catégories, dépenses, totaux"]
        garde -->|"laisse passer"| donnees
    end
    subgraph base["Base PostgreSQL"]
        direction LR
        users[("users<br/>email et mot de passe haché")]
        session[("session<br/>empreinte du jeton et expiration")]
    end
    requetes -->|"/register, /login, /logout"| compte
    requetes -->|"toutes les données"| garde
    compte -->|"password.rs : Argon2id"| users
    compte -->|"session.rs : crée ou supprime"| session
    garde -->|"vérifie"| session
```

## Règles de l'API

| Route | Rôle | Réponse |
|---|---|---|
| `POST /register` | Crée un compte, sans ouvrir de session | `201` sans contenu |
| `POST /login` | Ouvre une session | `200`, le profil, le jeton CSRF et le cookie de session |
| `GET /me` | Renvoie le profil (`id`, `email`, `created_at`) et le `csrf_token` de la session | `200`, ou `401` sans session |
| `POST /logout` | Supprime la session et le cookie | `204`, ou `401` sans session |

`/register` et `/login` reçoivent `{ "email": "...", "password": "..." }`. À la création du compte :

| Champ | Règle | Erreur |
|---|---|---|
| `email` | Du texte avant et après un `@`. Espaces au début et à la fin retirés, casse ignorée | `400` « L’identifiant doit être une adresse email » |
| `email` | 254 caractères au plus | `400` « L'identifiant ne doit pas dépasser 254 caractères » |
| `email` | Pas déjà utilisé | `409` « Un compte existe déjà avec cet identifiant » |
| `password` | De 12 à 128 caractères | `400` « Le mot de passe doit faire entre 12 et 128 caractères » |

À la connexion, un identifiant inconnu et un mauvais mot de passe donnent la même réponse, `401` « Identifiant ou mot de passe incorrect ». Un hachage est vérifié dans les deux cas, pour que le temps de réponse ne révèle pas si le compte existe.

Toutes les routes de catégories, de dépenses et de totaux répondent `401` sans session valide. Les écritures, `/logout` compris, répondent `403` sans jeton CSRF : voir [Sécurité](Sécurité).

## Parcours

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant A as Application
    participant S as API
    participant B as Base

    Note over U,B: 1. Créer un compte
    U->>A: Email et mot de passe
    A->>S: POST /register
    S->>S: Vérifie les règles et hache le mot de passe
    S->>B: Enregistre l'email et le hachage
    S-->>A: 201, compte créé

    Note over U,B: 2. Se connecter (automatique après l'inscription)
    A->>S: POST /login
    S->>B: Lit le hachage du compte
    S->>S: Vérifie le mot de passe et tire un jeton au hasard
    S->>B: Enregistre l'empreinte du jeton, valable 7 jours
    S-->>A: 200, profil, jeton CSRF et cookie contenant le jeton de session
    A-->>U: Affiche les catégories

    Note over U,B: 3. Utiliser l'application
    A->>S: Chaque requête, avec le cookie (et le jeton CSRF pour écrire)
    S->>B: Cherche l'empreinte du jeton
    alt Session valide
        S-->>A: Les données de cet utilisateur
    else Session absente ou expirée
        S-->>A: 401
        A-->>U: Écran de connexion, aucune donnée
    end

    Note over U,B: 4. Se déconnecter
    U->>A: Se déconnecter
    A->>S: POST /logout, avec le cookie et le jeton CSRF
    S->>B: Supprime la session
    S-->>A: 204, cookie effacé
    A-->>U: Écran de connexion
```

## Mot de passe et session

- Le mot de passe est haché avec **Argon2id** et un sel aléatoire ([`password.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/password.rs)). Il n'est jamais stocké en clair.
- La session est un jeton aléatoire de 32 octets, valable **7 jours** ([`session.rs`](https://github.com/Koruji/COIN_BINDER/blob/develop/api/src/session.rs)). La base ne garde que son empreinte SHA-256 : une copie de la base ne donne donc aucun jeton utilisable.
- Le jeton est envoyé dans le cookie `session`, avec `HttpOnly` (illisible par un script), `Secure` (HTTPS uniquement, sauf `localhost` dans Chrome) et `SameSite=Lax`.
- Le CORS n'autorise que l'origine web définie par `CLIENT_ORIGIN` ([détail](CORS-CSP-HTTPS#cors)).

## Dans l'application

Au démarrage, l'application appelle `/me` :

| Réponse | Affichage |
|---|---|
| En attente | Logo centré |
| Profil reçu | L'application |
| `401` | L'écran de connexion |
| Serveur injoignable ou en erreur | « Données indisponibles » avec « Réessayer » |

Si la session expire en cours d'utilisation, le premier appel qui répond `401` ramène à l'écran de connexion et plus aucune donnée n'est affichée.

- **Se connecter** : les deux champs sont obligatoires. L'œil affiche ou masque le mot de passe.
- **Créer un compte** : « 12 caractères minimum » s'affiche tant que le mot de passe saisi est trop court. Une fois la longueur atteinte, le champ « Confirmer le mot de passe » apparaît après une pause de 0,6 s dans la saisie. Les deux mots de passe doivent être identiques. Une fois le compte créé, l'utilisateur est connecté directement.
- **Se déconnecter** : bouton de la page Paramètres.

## Limites actuelles

- Le nombre de tentatives de connexion n'est pas limité.
- Un mot de passe ne peut être ni modifié ni réinitialisé.
- Les sessions expirées sont refusées, mais restent dans la base.
- La CSP et HTTPS sont configurés mais pas encore en ligne : voir [CORS, CSP et HTTPS](CORS-CSP-HTTPS).
