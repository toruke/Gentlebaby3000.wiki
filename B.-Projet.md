# 2. Projet
## A. Description textuelle complète
Notre projet permettrait aux parents d’être toujours alertés lorsque leur bébé pleure. Pour cela, on créera un babyphone récepteur qui restera dans la chambre du bébé, ainsi qu’au minimum deux babyphones émetteur pour les responsables de l’enfant.

Le projet mettra en place une gestion de la garde de l’enfant. Le parent de garde sera prévenu seulement quand le bébé pleure (et non pour des gazouillis) sur son propre babyphone. Lorsque ce parent entend les pleurs, il pourra appuyer sur un bouton servant d’accusé de réception. Si aucune réponse n’est donnée, l’alerte sera alors transmise à l’autre parent. 

Lorsque la personne de garde est intervenue auprès du bébé, elle pourra, via l’application, renseigner ce qu’elle a fait soit à partir d’éléments prédéfinis dans une liste, soit en l’écrivant manuellement. Cela permettra à l’autre parent, lorsqu’il reprend la garde, de savoir exactement ce qui s’est passé et la raison des nouvelles pleurs. 

De plus, si le parent non de garde souffre d’insomnie et va voir l’enfant, il pourra signaler son passage. Chaque jour, un rapport récapitulatif sera généré, gardant une trace complète de tous les événements afin de pouvoir les consulter si nécessaire.

## B. Maquettes ou schémas

### Diagramme de navigation global 
<img width="2000" height="1414" alt="maquette_chemin_1" src="https://github.com/user-attachments/assets/d8d3cd98-121f-42c0-a8f4-0eaff6d876c9" />

Ce schéma montre la structure de haut niveau, partant de la "Welcome page", passant par l'authentification (Inscription/Connexion) jusqu'aux sections principales (Accueil, Famille, Profile).

### Cartographie des fonctionnalités de l'espace Famille
<img width="2000" height="1414" alt="maquette_chemin_2" src="https://github.com/user-attachments/assets/0b9a596f-74d9-445a-ab14-d919b13316aa" />

Ce schéma zoome spécifiquement sur le module "Famille" et décompose chaque sous-menu (Dashboard, Activité, Tour de Garde, Gestion Famille, Planning) en actions précises (ex: "ajouter tache", "modifier rôle").


## C. Objectif / valeur ajoutée
L’objectif est de permettre aux parents de se relayer dans la garde du bébé. Le système garantit la sécurité du bébé, le partage de toutes les informations concernant ce qui s’est passé pendant la garde de l’autre.
Ainsi, la passation de garde se fera sans inquiétude, chaque parent étant sûr que l’autre a bien repris la relève. 


## D. Liste des contraintes
Il faut :
* Une police de caractères adaptée (taille ajustable selon les besoins)
* Un fort contraste et éviter les couleurs trop similaires
* Des icônes claires pour une meilleure visibilité
* Une WebApp accessible sur plusieurs systèmes d’exploitation (multi-OS)

