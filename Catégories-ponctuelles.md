Une catégorie est **récurrente** par défaut : elle apparaît sur tous les mois. Une catégorie **ponctuelle** n'existe que sur un seul mois et n'apparaît ni avant ni après.

`POST /categories` accepte un champ `month` facultatif :

```json
{ "label": "Cadeaux", "month": "2026-12" }
```

| `month` | Catégorie |
|---|---|
| absent ou `null` | Récurrente |
| `"YYYY-MM"` | Ponctuelle, visible sur ce mois seulement |

Un mois mal formé renvoie une erreur `400`. Le mois est choisi à la création et ne peut plus être modifié : pour changer, il faut créer une nouvelle catégorie. Chaque catégorie renvoyée par l'API porte son `month` (`null` si elle est récurrente), ce qui permet à l'application de repérer les ponctuelles.

### Affichage par mois

`GET /categories?month=2026-12` renvoie les catégories récurrentes et les catégories ponctuelles de décembre 2026. Une ponctuelle de décembre est absente de `2026-11` et de `2027-01`. Ses dépenses comptent dans les totaux et dans le `ratio` de son mois, comme celles des récurrentes.

### Doublons de nom

Le nom d'une catégorie est unique par utilisateur, sans tenir compte de la casse ni des espaces. Une seule exception : deux catégories ponctuelles de **mois différents** peuvent porter le même nom, par exemple « Cadeaux » en décembre puis en mars.

| Catégorie créée ou renommée | Même nom qu'une catégorie... | Résultat |
|---|---|---|
| Ponctuelle | ponctuelle d'un autre mois | Acceptée |
| Ponctuelle | ponctuelle du même mois | `409` |
| Ponctuelle | récurrente | `409` |
| Récurrente | n'importe laquelle | `409` |

La règle est la même au renommage, avec le mois de la catégorie renommée.
