Tous les totaux et les proportions sont calculés par l'API ; l'application les affiche sans les recalculer. Le paramètre `month` est obligatoire : absent ou mal formé, il renvoie une erreur `400`.

`GET /categories?month=2026-11` renvoie toutes les catégories. `amount` est le total du mois en centimes, et `ratio` la part de la catégorie, entre 0 et 1, dans le total hors Obligatoire. `ratio` vaut 0 pour Obligatoire ou si ce total est nul.

```json
[
  { "id": 1, "label": "Obligatoire", "amount": 36900, "ratio": 0.0 },
  { "id": 2, "label": "Courses", "amount": 30000, "ratio": 0.75 },
  { "id": 3, "label": "Loisirs", "amount": 10000, "ratio": 0.25 }
]
```

Le `ratio` est renvoyé brut, sans arrondi. L'application en tire le pourcentage affiché avec `Math.round(ratio * 100)`. Quand tous les `ratio` valent 0 (mois sans dépense hors Obligatoire), le visuel de répartition affiche un état vide et n'effectue aucune division.

`GET /summary?month=2026-11` renvoie les totaux globaux :

```json
{ "month": "2026-11", "expenses": 87921, "categories_expenses": 51021 }
```

| Champ | Contenu | Affichage |
|---|---|---|
| `expenses` | Toutes les dépenses du mois | En-tête |
| `categories_expenses` | Les dépenses du mois hors Obligatoire | Carte « Catégories » |

Un mois sans dépense n'est pas une erreur : les totaux valent 0, les catégories restent listées et leur liste de dépenses est vide.

La liste des dépenses reste fournie par `GET /categories/{id}/expenses`, qui renvoie un tableau de tous les mois. L'application le filtre sur le mois affiché. Après un ajout ou une suppression, elle recharge les totaux.
