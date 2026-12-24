Pendant les attentes, l'application anime la pièce [`shared/coin-loader.gif`](https://github.com/Koruji/COIN_BINDER/blob/develop/shared/coin-loader.gif), copiée dans `client/assets/images`.

Un chargement de moins d'une seconde n'affiche aucun indicateur, pour éviter les sauts à l'écran : au changement de mois, les cartes précédentes restent affichées, non cliquables, jusqu'à l'arrivée des nouvelles. Au-delà d'une seconde, les affichages ci-dessous apparaissent (hors logo de lancement, immédiat). Sur l'accueil, le squelette et la pastille restent au moins 0,6 s. Ces durées sont réglées dans [`useDelayedFlag.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/hooks/useDelayedFlag.ts).

| Situation | Affichage |
|---|---|
| Lancement, pendant le chargement des polices et la vérification de la session | Logo centré |
| Premier chargement et changement de mois | Cartes en squelette et pastille « Chargement… » en haut de l'écran |
| Rechargement après un ajout, une suppression ou un déplacement | Données conservées et pastille « Mise à jour… » |
| Ajout d'une dépense ou d'une catégorie | Ligne en pointillés avec le nom saisi et « Ajout… » |
| Confirmation de suppression d'une dépense | Bouton « Suppression… » |
| Déplacement d'une dépense | Pièce de chargement sur la catégorie choisie |
| Suppression d'une catégorie vide | « Suppression… » sur la ligne concernée |
| Catégorie avec dépenses : déplacer ou supprimer | « Déplacement… » ou « Suppression… » dans le bouton choisi |
