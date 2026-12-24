La barre de navigation reprend les intercalaires d'un classeur : des onglets posés sur un bandeau continu. Chaque onglet n'affiche qu'une icône et ouvre une page.

## Onglets

| Ordre | Onglet | Page | Contenu |
|---|---|---|---|
| 1 | Menu | `/` | Accueil, ouvert au lancement |
| 2 | Historique | `/history` | Page en attente |
| 3 | Gestionnaire du foyer | `/household` | Page en attente, onglet masqué |
| 4 | Paramètres | `/settings` | Page en attente, avec le bouton « Se déconnecter » |

L'onglet « Gestionnaire du foyer » est réservé aux utilisateurs associés à un autre utilisateur. L'association n'existe pas encore et fera l'objet d'un sprint dédié : l'onglet est masqué par `hasHousehold={false}` dans [`_layout.tsx`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/app/_layout.tsx). Ce masquage n'est pas un contrôle d'accès, les droits devront être vérifiés par l'API.

Quand on change d'onglet, les pages déjà ouvertes gardent leur état : le mois choisi sur l'accueil est conservé au retour.

## Disposition

La disposition dépend de la plateforme et de la largeur de la fenêtre. Elle change aussi quand on redimensionne le navigateur.

| | Barre du bas | Barre latérale |
|---|---|---|
| Utilisation | Application mobile, et web sous 768 px de large | Web à partir de 768 px de large |
| Position | En bas, sur toute la largeur | À droite, bandeau sur toute la hauteur |
| Onglets | Se partagent la largeur | Hauteur de 84 px, centrés verticalement |
| Onglet actif | Monte (hauteur de 44 à 54 px) | S'avance vers la gauche (largeur de 60 à 74 px) |
| Icônes | 24 px | 32 px |
| Nom de l'onglet | Non affiché | Affiché au survol ou au focus |

Dans les deux cas, les onglets sont séparés de 4 px, sans ombre ni fond, et le bandeau mesure 24 px, auxquels s'ajoute la zone sûre du téléphone. La largeur minimale de la barre latérale est réglée dans [`useSideNav.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/hooks/useSideNav.ts).

L'onglet actif change de taille et de couleur en 0,28 s, sans rebond. Pour les lecteurs d'écran, chaque onglet porte son nom et indique s'il est sélectionné.

## Couleurs

Les couleurs viennent de [`theme.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/constants/theme.ts). L'application utilise pour l'instant le thème clair.

| Élément | Couleur du thème | Clair | Sombre |
|---|---|---|---|
| Onglet actif et bandeau | `text` | `#2E2618` | `#F4EFE3` |
| Onglet inactif | `tab` | `#A3947A` | `#5E5343` |
| Icône active | `tabActiveIcon` | `#C9B89B` | `#2E2618` |
| Icône inactive | `tabIcon` | `#C9B89B` | `#C9B89B` |

## Pages en attente

Les pages qui ne sont pas encore développées affichent leur titre, un classeur animé et le message « Page en maintenance... De nouveaux classeurs seront bientôt à votre portée. ».

Elles utilisent le composant [`PlaceholderScreen`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/components/PlaceholderScreen.tsx). L'animation est un GIF à fond transparent, avec une version par thème : `binder_loader_light.gif` et `binder_loader_dark.gif`, dans `client/assets/images`. Les couleurs étant intégrées aux GIF, un changement de palette demande de les refaire.

## Dans le code

| Fichier | Rôle |
|---|---|
| [`AppTabs.tsx`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/components/AppTabs.tsx) | Liste des onglets et disposition, avec les onglets de `expo-router/ui` |
| [`NavTab.tsx`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/components/NavTab.tsx) | Apparence d'un onglet, animation et nom au survol |
| `client/assets/images/nav_*.svg` | Icônes des onglets |

Pour ajouter un onglet, il faut créer sa page dans `client/src/app`, ajouter son icône dans [`icons.ts`](https://github.com/Koruji/COIN_BINDER/blob/develop/client/src/constants/icons.ts), puis un `TabTrigger` dans `AppTabs.tsx`. `expo-router/ui` est présenté comme expérimental par la [documentation Expo](https://docs.expo.dev/router/advanced/custom-tabs/) : à surveiller lors des montées de version.
