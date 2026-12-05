### Règles de l'API

Une dépense est créée avec les champs suivants, tous obligatoires :

```json
{ "category_id": 1, "month": "2026-11", "label": "Courses", "amount": 8900 }
```

| Champ | Règle | Message d'erreur |
|---|---|---|
| `category_id` | Catégorie existante de l'utilisateur | `Catégorie inconnue` |
| `month` | Format `YYYY-MM` | `Le mois doit être au format YYYY-MM` |
| `label` | Non vide, les espaces au début et à la fin étant retirés | `Le libellé est obligatoire` |
| `amount` | Entier en **centimes**, supérieur à 0 (`8900` = 89,00 €) | `Le montant saisi doit être supérieur à 0.` |

Une règle non respectée renvoie une erreur `400` et aucune dépense n'est créée. À la modification, les règles du libellé, du montant et de la catégorie s'appliquent aussi. `category_id` y est facultatif, et le mois n'est pas modifiable.

Les montants sont des entiers dans l'API comme dans la base. Dans la liste des catégories, `amount` porte sur le mois demandé. Les routes de lecture, de création et de modification d'une catégorie renvoient quant à elles le cumul de tous les mois.

### Dans l'application

Le bouton **Gérer les dépenses** d'une catégorie ouvre le détail du mois affiché : nombre de dépenses, total et liste. Pour une [catégorie ponctuelle](Catégories-ponctuelles), une pastille « Ponctuelle » est affichée à côté du nombre de dépenses.

- **Ajouter** : saisir un libellé et un montant. La dépense est enregistrée dans la catégorie, pour le mois affiché, et la liste est mise à jour.
- **Modifier** : l'icône crayon charge la dépense dans le formulaire du bas. Son titre devient « Modifier la dépense » et le bouton `+` devient un crayon. La ligne reste dans la liste, entourée de pointillés orangés avec la mention « En modification », et ses autres actions sont masquées. Le crayon du formulaire enregistre le libellé et le montant : la ligne affiche alors la pièce de chargement et « Modification… », puis la liste et le total de la catégorie sont mis à jour. « Annuler » quitte la modification sans rien enregistrer, et cliquer sur le crayon d'une autre ligne change de dépense. Les règles de saisie sont celles de l'ajout, et l'enregistrement passe par `PUT /categories/expenses/{id}`.
- **Supprimer** : l'icône corbeille ouvre une confirmation qui rappelle le libellé et le montant de la dépense. « Annuler » ferme la fenêtre sans rien supprimer. « Supprimer » appelle `DELETE /categories/expenses/{id}` : pendant l'appel, le bouton affiche « Suppression… », puis la liste et le total de la catégorie sont mis à jour. L'API répond `204` si la dépense est supprimée, `404` si elle n'existe plus.
- **Déplacer** : l'icône en forme de flèches remplace la liste par le choix de la catégorie cible. Toutes les autres catégories du mois sont proposées, Obligatoire comprise, avec leur nombre de dépenses. « Annuler » revient à la liste sans rien changer. Un clic sur une catégorie appelle `PUT /categories/expenses/{id}` avec le même libellé, le même montant et le nouveau `category_id` : la dépense garde son mois, disparaît de l'ancienne catégorie et apparaît dans la nouvelle, et les deux totaux sont recalculés au rechargement. Si aucune autre catégorie n'existe, le choix l'indique.

Le montant se saisit avec une virgule ou un point, avec ou sans le symbole `€` : `89`, `89€` et `89,00` enregistrent tous 89,00 €. L'application refuse la saisie, sans appeler l'API, dans les cas suivants :

| Saisie | Message |
|---|---|
| Libellé vide | `Le libellé est obligatoire` |
| Montant vide, nul ou négatif | `Le montant saisi doit être supérieur à 0.` |
| Plus de 2 chiffres après la virgule (`89,999`) | `Le montant ne doit pas avoir plus de 2 chiffres après la virgule.` |
| Autre saisie non reconnue (`abc`, `1 000`) | `Le montant saisi n'est pas valide.` |

Les erreurs renvoyées par l'API sont affichées sous le formulaire, ou dans la fenêtre de confirmation pour une suppression. Si la dépense modifiée n'existe plus (`404`), la liste est rechargée, le formulaire se vide et revient à l'ajout, et le message reste affiché. Si la dépense à supprimer n'existe plus (`404`), le bouton de la confirmation devient « Actualiser » : un clic ferme la confirmation et recharge la liste.

Pour un déplacement, le message « Déplacement impossible. … » s'affiche dans le choix de la catégorie et la dépense reste dans sa catégorie d'origine. Si la dépense n'existe plus (`404`), la liste est rechargée en arrière-plan. Si la catégorie cible n'existe plus, l'API répond `400` « Catégorie inconnue » : le message de l'API est affiché tel quel, sans rechargement.

### Supprimer une catégorie

Dans **Gérer les catégories**, une catégorie sans aucune dépense est supprimée directement. Sinon, l'application propose de déplacer ses dépenses vers Obligatoire ou de les supprimer. La croix de la fenêtre annule. Le choix porte sur les dépenses de **tous les mois** : un message de prévention le signale quand certaines sont hors du mois affiché.

La suppression passe par `DELETE /categories/{id}` : `204` si la catégorie est supprimée, `404` si elle n'existe plus. La base supprime avec elle toutes ses dépenses. Pour « Déplacer vers Obligatoire », l'application met d'abord à jour chaque dépense (`PUT /categories/expenses/{id}`) puis supprime la catégorie ; si une étape échoue, la catégorie est conservée et une partie des dépenses a pu être déplacée. La catégorie Obligatoire n'apparaît pas dans cet écran, et l'API ne la protège pas encore : sa gestion est prévue dans un prochain sprint.

Les icônes de cet écran viennent de [Bootstrap Icons](https://icons.getbootstrap.com) (paquet `bootstrap-icons`).
