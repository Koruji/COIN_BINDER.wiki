Les messages sont construits dans [`errors.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/utils/errors.ts) : la cause, puis un conseil. Chaque requête est abandonnée après 10 s sans réponse ([`request.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/api/request.ts)).

| Cause | Message |
|---|---|
| Serveur injoignable | Impossible de joindre le serveur. Vérifie ta connexion puis réessaie. |
| Pas de réponse en 10 s | Le serveur met trop de temps à répondre. |
| Erreur interne | Le serveur a rencontré un problème. Réessaie dans quelques instants. |
| Élément introuvable | Cet élément n’existe plus. Actualise pour voir les données à jour. |
| Saisie refusée (nom déjà pris, montant invalide…) | Message de l'API, sans bouton de relance |

Après un délai dépassé, l'action a pu être enregistrée : l'application recharge les données, annonce un résultat « non confirmé » et demande de vérifier la liste avant de réessayer. Pour un élément introuvable, « Réessayer » devient « Actualiser ».

| Situation | Affichage |
|---|---|
| Session absente ou expirée | Retour à l'écran de connexion |
| Écriture refusée (`403`), par exemple après une reconnexion dans un autre onglet | Message de l'API « requête refusée » : recharger la page |
| Connexion, inscription ou déconnexion impossible | Message au-dessus du bouton, saisie conservée |
| Premier chargement ou changement de mois impossible | Classeur « Données indisponibles » avec « Réessayer » |
| Rechargement impossible après une modification | Données conservées et pastille rouge « Mise à jour impossible » |
| Ajout d'une dépense impossible | Message et bouton d'ajout transformé en relance, saisie conservée |
| Modification d'une dépense impossible | Message « Modification impossible… » et crayon de validation transformé en relance, saisie conservée |
| Dépense modifiée introuvable | Liste rechargée, formulaire vidé et revenu à l'ajout, message « Modification impossible. Cet élément n’existe plus… » conservé |
| Suppression d'une dépense impossible | Message dans la confirmation et bouton « Réessayer » |
| Dépense à supprimer introuvable | Message « Suppression impossible. Cet élément n’existe plus… » dans la confirmation, bouton « Actualiser » : la confirmation se ferme et la liste est rechargée |
| Déplacement d'une dépense impossible | Message « Déplacement impossible… » sous la liste des catégories, la dépense reste dans sa catégorie |
| Catégorie cible introuvable | Message de l'API « Catégorie inconnue », la dépense reste dans sa catégorie |
| Dépense à déplacer introuvable | Message « Déplacement impossible. Cet élément n’existe plus… » et liste rechargée |
| Ajout d'une catégorie impossible | Ligne en échec avec « Réessayer » |
| Suppression d'une catégorie vide impossible | « Échec · Réessayer » sur la ligne |
| Catégorie à supprimer introuvable | « Actualiser » à la place de « Réessayer » : la liste est rechargée |
| Déplacement ou suppression d'une catégorie impossible | Message et « Réessayer » sur le bouton choisi |
