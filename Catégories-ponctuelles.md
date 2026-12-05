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

### Dans l'application

**Créer.** Dans **Gérer les catégories**, un choix à deux positions se trouve sous le champ du nom : « Récurrente » (par défaut) et « Ponctuelle · » suivie du mois affiché, par exemple « Ponctuelle · déc. 2026 ». Le curseur glisse d'une position à l'autre et change de couleur : la couleur habituelle des catégories pour « Récurrente », une teinte plus claire pour « Ponctuelle ». Le bouton `+` crée la catégorie, et l'application n'envoie `month` (le mois affiché) que si « Ponctuelle » est sélectionnée. Le choix ne peut plus être modifié ensuite.

**Les repérer.** Une catégorie ponctuelle est signalée à trois endroits :

| Écran | Indication |
|---|---|
| Gérer les catégories, liste « Catégories existantes » | Pastille avec le mois (« Déc. 2026 ») à côté du nom |
| Accueil, carte « Catégories » | Barre plus claire (fond et remplissage, avec la même teinte que le choix de la création) et pastille avec le mois à côté du nom |
| Gérer les dépenses | Pastille « Ponctuelle » sur la ligne du nombre de dépenses |

Pour les lecteurs d'écran, le nom d'une ponctuelle sur l'accueil est annoncé « Nom, catégorie ponctuelle ».

**Changer de mois.** Au mois précédent ou suivant, la ponctuelle disparaît de l'accueil, de la gestion des catégories et du choix de catégorie lors du déplacement d'une dépense. Elle réapparaît en revenant sur son mois.

**Supprimer.** La suppression d'une ponctuelle suit la même règle que pour une récurrente : suppression directe si elle est vide, sinon choix entre déplacer ses dépenses vers Obligatoire et les supprimer. Voir [Dépenses](Dépenses#supprimer-une-catégorie).
