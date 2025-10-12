## **Description :**
Cette épic constitue la fondation de tout le système GentleBaby3000. Elle gère le cycle de vie des comptes utilisateurs, définit la structure familiale autour de l'enfant, et surtout, orchestre la connexion sécurisée des **appareils physiques**. Le système repose sur une architecture "Un bébé (babyphone récepteur) - Plusieurs gardiens (babyphones émetteurs)".

Le processus commence lorsqu'un **Tuteur** crée le compte, le noyau familial, et **associe le babyphone récepteur** au profil de l'**Enfant**. Chaque **Membre** invité à rejoindre le cercle familial doit **associer son propre babyphone émetteur** à son compte pour pouvoir participer aux tours de garde. La gestion des rôles et permissions s'étend donc non seulement aux droits dans l'application, mais aussi au contrôle de quels appareils sont autorisés à se connecter au réseau de surveillance.

### **Fonctionnalités principales :**

*   **Création du noyau familial et association du bébé :** Inscription du Tuteur, création du profil de l'**Enfant** et **jumelage du babyphone récepteur**.
*   **Gestion des accès utilisateurs et appareils :** Processus d'invitation sécurisé pour ajouter des **Membres**, qui doivent chacun **associer leur babyphone émetteur**.
*   **Administration des permissions :** Attribution des rôles (Tuteur/Membre) et gestion de la liste des appareils autorisés.
*   **Gestion des comptes et des appareils :** Chaque utilisateur gère son profil et son babyphone émetteur ; le Tuteur a une vision globale de tous les appareils connectés.

## **Objectifs :**

*   **Inscription du Tuteur :** Un nouveau utilisateur peut créer un compte et devient automatiquement le Tuteur d'une nouvelle famille.
*   **Association du babyphone récepteur (Bébé) :** Le Tuteur peut jumeler de manière sécurisée un babyphone récepteur au profil de l'enfant.
*   **Gestion multi bébés :** Le Tuteur peut ajouter plusieurs profils Enfant (plusieurs babyphones récepteurs) si la famille a plusieurs enfants.
*   **Connexion/Déconnexion :** Tout utilisateur inscrit peut se connecter et se déconnecter de manière sécurisée.
*   **Invitation de Membres :** Le Tuteur peut envoyer une invitation à une nouvelle personne pour rejoindre la famille.
*   **Acceptation d'invitation et association d'un émetteur :** Une personne invitée peut accepter l'invitation, créer son compte et **jumeler son babyphone émetteur** personnel.
*   **Gestion des rôles et des appareils :** Le Tuteur peut visualiser/modifier le rôle de chaque personne et **voir la liste des appareils émetteurs associés**.
*   **Application des permissions :** Le système applique correctement les permissions (ex: un Membre ne peut pas supprimer la famille ou un appareil récepteur).
*   **Édition du profil utilisateur :** Chaque utilisateur peut modifier ses informations personnelles.
*   **Gestion de l'appareil émetteur :** Chaque utilisateur peut voir le statut de son babyphone émetteur et le réinitialiser si nécessaire.
*   **Réinitialisation de mot de passe :** Un utilisateur peut demander et effectuer une réinitialisation sécurisée de son mot de passe.
*   **Multi appareils (applications) :** Un utilisateur peut être connecté simultanément sur plusieurs applications mobiles/web avec le même compte.
*   **Révocations d'accès :** Le Tuteur peut retirer un Membre de la famille, **désactivant ainsi son babyphone émetteur** du système.

---

## US-101 – Inscription tuteur 

En tant que nouvel utilisateur, je veux pouvoir créer un compte afin de contrôler mon accès à l’application et de devenir tuteur d’une nouvelle famille.

### Description

L’utilisateur doit pouvoir s’inscrire à l’application. Il doit rentrer son nom, adresse mail et mot de passe. Le premier inscrit doit saisir le numéro de série du babyphone pour devenir tuteur. Les autres utilisateurs rejoignent l’application via un lien d’invitation fourni par le tuteur.

### Critères d’acceptation 

* **Inscription réussie** : Vu qu’aucun compte n’existe pour la famille, l’utilisateur saisit son nom, adresse mail, un mot de passe valide. Alors le compte est créé, il devient tuteur et un identifiant familial unique est généré.
* **Email non conforme** : L’utilisateur tente de s’inscrire, mais l’adresse mail est soit déjà associée à un compte ou soit qu’elle n’est pas valide (pas @) alors l’application affiche un message d’erreur. 
* **Mot de passe non conforme** : L’utilisateur saisit un mot de passe trop faible (moins de 8 caractères, pas de majuscule ou pas de chiffre), alors l’application affiche un message d’erreur. 

### Analyse technique
* Backend : API d'inscription avec génération de token JWT
* Base de données : schéma Utilisateur, Famille, ProfilEnfant
* Sécurité : hashage mot de passe (bcrypt)
* Validation email côté backend

### Décomposition en sous-tâches
1.	Interface formulaire d'inscription
2.	API POST /api/auth/register
3.	Service de création de famille

### Priorité : Elevée


## US-102 – Création profil de l’enfant

En tant que tuteur je peux créer un profil de mon enfant afin de le relier à mon compte.

### Description

L’utilisateur doit pouvoir renseigner les informations de son enfant (prénom, nom, date de naissance, genre (M-F-X))

### Critères d’acceptation

* **Création du profil réussie** : En tant que tuteur, je sais rentrer les données de mon enfant alors son profil apparait dans mon compte.
* **Date de naissance non conforme** : Lorsque je rentre la date de naissance, celle-ci n’est pas valide (jj/mm/yyyy).

### Priorité : Elevée

## US-103 – Association du babyphone récepteur (Bébé)

En tant que tuteur, je veux jumeler un babyphone récepteur au profil de mon enfant, afin de connecter l’appareil au système et d'assurer la surveillance.

### Description :

Le tuteur peut jumeler un babyphone récepteur de manière sécurisée à un profil Enfant à partir du numéro de série (6 chiffres).

### Critères d’acceptation :

* **Association réussie** : Étant donné qu’un babyphone récepteur est disponible, le tuteur saisit son numéro de série et valide l’association. L’appareil est alors lié au profil de l’enfant et apparaît dans la liste des appareils. L'appareil confirme aussi le jumelage réussi (LED verte fixe).
* **Numéro de série invalide** : Lorsque le tuteur souhaite associer un appareil, et que le numéro de série est inexistant ou erroné, alors l’application affiche un message d’erreur.

### Analyse technique

* Protocole de jumelage sécurisé 
* Communication appli → récepteur via Wi-Fi/BLE
* Stockage identifiant unique du récepteur en base
* Gestion état de connexion de l'appareil

### Décomposition en sous-tâches
1.	Interface de jumelage avec code manuel
2.	API de génération de codes de jumelage
3.	Endpoint de confirmation du récepteur
4.	Interface liste des appareils

### Priorité : Elevée

## US-104 – Gestion multi-bébés

En tant que tuteur, je veux pouvoir créer plusieurs profils enfant, afin de gérer plusieurs babyphones récepteurs si ma famille a plusieurs enfants.

### Description

Le Tuteur peut gérer plusieurs profils d’enfants, chacun lié à un babyphone récepteur distinct.

### Critères d’acceptation

* **Ajout d’un nouvel enfant** : Le tuteur ayant déjà un enfant configuré, sait cliquer sur  “Ajouter un enfant” et rentrer ses informations, et le profil du nouvel enfant est créé et un babyphone récepteur peut lui être associé.

### Priorité : Faible

## US-105 – Connexion

En tant qu’utilisateur inscrit, je veux pouvoir me connecter afin de sécuriser mon accès et de protéger mes données.
### Description 
Tout utilisateur inscrit peut se connecter de manière sécurisée.
### Critères d’acceptation
* **Connexion réussie** : Un utilisateur qui possède un compte valide, sait saisir ses identifiants, et se retrouve connecté à son espace personnel.
* **Identifiants incorrects** : Un utilisateur tente de se connecter, mais saisit un email ou mot de passe incorrect, alors un message d’erreur apparaît.
### Priorité : Elevée

## US-106 – Déconnexion

En tant qu’utilisateur inscrit, je veux pouvoir me déconnecter, afin de sécuriser mon accès et de protéger mes données.
### Description
Tout utilisateur inscrit peut se déconnecter de manière sécurisée.
### Critères d’acceptation 
* **Déconnexion réussie** : Un utilisateur qui est connecté, sait cliquer sur “Se déconnecter”, et il est déconnecté et redirigé vers l’écran de connexion.

### Priorité : Elevée

## US-107 – Invitation de Membres

En tant que tuteur, je veux pouvoir inviter d’autres personnes à rejoindre la famille, afin de partager la garde du bébé et l’accès à l’application.

### Description

Le tuteur peut inviter des membres (ex : autre parent, proche) via l’adresse mail.

### Critères d’acceptation

* **Invitation envoyée avec succès** : Le tuteur étant connecté, saisit le mail de la personne à inviter et un lien d’invitation lui est envoyé (durée 2h).

### Analyse technique

* Service d'envoi d'emails transactionnels
* Génération de tokens d'invitation uniques
* Gestion état des invitations (pending/accepted/expired)
* Validation des doublons côté backend

### Décomposition en sous-tâches

1.	Interface gestion des invitations
2.	API POST /api/family/invitations
3.	Service d'envoi d'email
4.	Template email d'invitation
5.	API annulation d'invitation

### Priorité : Elevée

## US-108 – Acceptation d’invitation et association d’un émetteur

En tant que personne invitée, je veux accepter l’invitation, créer mon compte et jumeler mon babyphone émetteur, afin de rejoindre la famille et de connecter mon appareil au système.

### Description 

Un utilisateur invité par un tuteur peut accepter une invitation, s’inscrire et jumeler son babyphone émetteur.

### Critères d’acceptation

* **Invitation acceptée** : La personne a reçu un lien d’invitation, et quand elle clique dessus, elle sait se créer un compte. Elle rejoint alors la famille comme membre.
* **Invitation refusée** : La personne a reçu une invitation, mais elle la refuse ou l’ignore, alors elle n’apparaît pas dans la famille.
* **Jumelage émetteur réussi** : Le membre nouvellement inscrit et connecté, il saisit le numéro de série de son babyphone émetteur, et il est associé à son profil utilisateur.

### Analyse technique

* Validation token d'invitation
* Création compte avec contrainte d'email correspondant
* Attribution automatique du rôle Membre
* Jumelage spécifique aux appareils émetteurs

### Décomposition en sous-tâches

1.	Page d'acceptation d'invitation
2.	API validation token invitation
3.	Formulaire inscription invité
4.	Processus jumelage émetteur

### Priorité : Elevée

## US-109 – Gestion des rôles et des appareils
En tant que tuteur, je veux pouvoir voir les rôles ainsi que les appareils émetteurs associés, afin de garder le contrôle sur la famille et les appareils.

### Description

Le tuteur peut consulter la liste des rôles et les appareils connectés. 

### Critères d’acceptation 

* **Consultation des rôles et appareils** : Le tuteur connecté, peut accéder à la gestion de la famille, et voir la liste des membres, leurs rôles et leurs appareils émetteurs.

### Analyse technique

* Système de rôles et permissions en backend
* Middleware de vérification des permissions
* API de modification des rôles
* Propagation des changements de permissions

### Décomposition en sous-tâches

1.	Interface gestion des membres (Tuteur seulement)
2.	API modification rôles
3.	Middleware de permissions
4.	Service de révocation de membre
5.	Tests de sécurité des permissions

### Priorité : Moyenne

## US-110 – Modification des rôles 

En tant que tuteur, je veux pouvoir modifier les rôles des membres afin de garder le contrôle sur la famille.
### Description
Le tuteur peut changer les rôles (Tuteur/Membre). Mais un membre ne peut pas supprimer une famille ni un babyphone récepteur.
### Critères d’acceptation :
Modification de rôle par un tuteur : Un tuteur peux changer le rôle d’un membre  (ex. Tuteur secondaire), la modification sera alors enregistrée et appliquée.
Restriction pour un Membre : Quand un membre tente de modifier les rôles, l’application refuse et affiche une erreur.
### Priorité : Moyenne


## US-111 – Édition du profil utilisateur
En tant qu’utilisateur, je veux modifier mes informations personnelles afin de garder mon profil à jour.
### Description
Chaque utilisateur peut modifier son nom, son adresse mail et son mot de passe.
### Critères d’acceptation
* **Modification réussie** : Un utilisateur connecté peut mettre à jour son profil et le sauvegarder, et les modifications sont visibles immédiatement.
* **Erreur de saisie** : Un utilisateur saisit une donnée invalide (ex : email mal formaté, mot de passe invalide) quand il tente de sauvegarder, alors l’application affiche un message d’erreur.
### Priorité : Moyenne

## US-112 – Gestion de l’appareil émetteur
En tant qu’utilisateur, je veux voir le statut de mon babyphone émetteur et pouvoir le réinitialiser, afin de m’assurer qu’il fonctionne correctement.
### Description
Chaque utilisateur peut contrôler l’état de son babyphone émetteur (en ligne, hors ligne).
### Critères d’acceptation
* **Consultation du statut** : Un utilisateur connecté qui consulte son profil d’appareil, voit le statut en temps réel.
* **Réinitialisation** : Un utilisateur rencontre un problème avec son émetteur quand il clique sur “Réinitialiser”, alors l’appareil est remis à zéro et prêt à être reconfiguré.
### Priorité : Moyenne

## US-113 – Réinitialisation de mot de passe
En tant qu’utilisateur, je veux réinitialiser mon mot de passe si je l’ai oublié afin de retrouver l’accès à mon compte.
### Description
Un utilisateur peut demander un email de réinitialisation et définir un nouveau mot de passe.
### Critères d’acceptation
* **Demande de réinitialisation** : Lorsqu’un utilisateur a oublié son mot de passe, il saisit son email sur l’écran “Mot de passe oublié”, alors un email de réinitialisation est envoyé.
* **Réinitialisation réussie** : L’utilisateur clique sur le lien reçu par mail et il saisit un nouveau mot de passe conforme, alors son mot de passe est mis à jour et il peut se reconnecter.
### Priorité : Moyenne

## US-114 – Multi appareils (applications)

En tant qu’utilisateur, je veux pouvoir être connecté sur plusieurs appareils afin de accéder à mon compte depuis différents supports (mobile, tablette, web).
### Description
Un même compte peut être utilisé en simultané sur plusieurs applications.
### Critères d’acceptation
* **Connexion simultanée** : Un utilisateur connecté sur un téléphone, peux aussi se connecte aussi sur une tablette et les deux sessions restent actives.
* **Synchronisation des données** : Un utilisateur est connecté sur plusieurs appareils et quand une donnée est modifiée (ex : profil, appareil), alors le changement est visible sur tous les appareils.
### Priorité : Faible

## US-115 – Révocation d’accès

En tant que tuteur, je veux pouvoir retirer un membre de la famille afin de désactiver son accès et son babyphone émetteur associé.
### Description
Le tuteur peut supprimer un membre, ce qui désactive immédiatement son compte dans la famille et son babyphone émetteur.
### Critères d’acceptation 
* **Révocation réussie** : Le tuteur peut choisir de retirer un membre et alors l’accès du membre est révoqué et son appareil déconnecté.
* **Confirmation requise** : Quand le tuteur veut supprimer un membre et qu’il clique sur “Retirer” alors une confirmation est demandée pour éviter les erreurs.
### Priorité : Moyenne


## US-116 - Profil Enfant 

### **Informations générales**
- **Code unique** : US-116
- **Titre** : Vue détaillée du profil enfant 
- **Epic associé** : Gestion du Compte et de la Famille
- **Valeur pour le client** :  Haute

## **Description**

**En tant que** parent utilisateur de l'application GentleBaby3000,**je souhaite** accéder à une vue détaillée du profil de chacun de mes enfants **afin de** visualiser leurs informations complètes, personnaliser leur profil avec une photo et leur associer un device babyphone pour le monitoring.

**Description complète :**  
Cette user story permet aux parents d'accéder à une interface dédiée pour chaque enfant, offrant une vision centralisée de toutes les informations importantes. La fonctionnalité inclut l'ajout/modification de la photo de profil pour une identification visuelle rapide et l'association d'un device babyphone récepteur qui permettra ultérieurement la réception des données audio en temps réel. L'interface doit être intuitive, avec des indicateurs clairs du statut de l'association device et des options simples pour gérer la photo de profil.

## **Critères d'acceptation**

### **Scénario 1 : Accès et affichage du profil enfant**
- **Étant donné que** je suis un parent authentifié sur l'application
- **Et que** j'ai au moins un enfant créé dans mon compte
- **Quand** je navigue depuis la liste des enfants vers un profil spécifique
- **Alors** je vois toutes les informations de l'enfant affichées clairement
- **Et** la photo de profil s'affiche (ou un avatar par défaut si aucune photo)
- **Et** le statut d'association du babyphone est visible

### **Scénario 2 : Gestion de la photo de profil**
- **Étant donné que** je visualise le profil d'un enfant
- **Quand** je clique sur la zone photo de profil
- **Alors** un menu contextuel s'ouvre avec les options :
  - "Prendre une photo" (ouvre l'appareil photo)
  - "Choisir depuis la galerie" (ouvre la sélection de fichiers)
  - "Supprimer la photo" (si une photo existe)
- **Quand** je sélectionne "Prendre une photo" et prends une photo
- **Alors** la photo s'affiche immédiatement dans le profil
- **Et** elle est sauvegardée automatiquement dans le cloud

### **Scénario 3 : Association d'un babyphone**
- **Étant donné que** je visualise le profil d'un enfant sans babyphone associé
- **Quand** je clique sur le bouton "Associer un babyphone"
- **Alors** une interface de scan des devices disponibles s'ouvre
- **Et** je vois la liste des devices babyphone à proximité
- **Quand** je sélectionne un device dans la liste
- **Alors** l'association est confirmée visuellement
- **Et** le statut du device s'affiche sur le profil (connecté/déconnecté)

### **Scénario 4 : Modification et dissociation du babyphone**
- **Étant donné que** un babyphone est associé à l'enfant
- **Quand** je clique sur le bouton "Gérer le babyphone"
- **Alors** je peux voir les informations du device associé
- **Et** j'ai la possibilité de dissocier le device actuel
- **Et** d'en associer un nouveau via le même processus de scan
         ce qui va automatiquement enlevé le précédent

### **Scénario 5 : Performance et expérience utilisateur**
- **Étant donné que** j'utilise l'application sur un réseau mobile
- **Quand** j'accède au profil d'un enfant
- **Alors** le chargement des informations se fait en moins de 2 secondes
- **Et** l'upload d'une photo montre une barre de progression
- **Et** les erreurs réseau sont gérées avec des messages clairs


### **Analyse technique**

#### **Permissions requises**
- `CAMERA` : Pour prise de photo
- `MEDIA_LIBRARY` : Accès galerie photos  
- `BLUETOOTH` : Scan devices
- `BLUETOOTH_ADMIN` : Association devices
- `ACCESS_FINE_LOCATION` : Nécessaire pour Bluetooth Android

## **Décomposition en sous-tâches**

### **Tâche 1 : Infrastructure données profil** 
- Étendre le modèle Child avec champs photo et babyphone
- Créer les services Firebase pour gestion profil étendu
- Implémenter les méthodes CRUD pour associations babyphone
- Créer le service de stockage photos (Firebase Storage)

### **Tâche 2 : Écran profil enfant** 
- Créer le composant `ChildProfileScreen`
- Implémenter le chargement des données enfant
- Créer la mise en page avec sections informations/babyphone/actions
- Ajouter les indicateurs de statut et loading states

### **Tâche 3 : Gestion photos de profil** 
- Intégrer `expo-image-picker` avec permissions
- Créer le composant `ProfilePictureEditor`
- Implémenter l'upload vers Firebase Storage
- Ajouter la gestion des erreurs et retry mechanism

### **Tâche 4 : Association babyphone Bluetooth** 
- Configurer `react-native-ble-plx` avec permissions
- Créer le service de scan devices Bluetooth
- Implémenter l'interface de sélection devices
- Créer le composant `BabyphoneAssociationWizard`
- Ajouter la gestion connexion/déconnexion devices

### **Tâche 5 : Tests et optimisation** 
- Tests manuels sur devices iOS et Android
- Optimisation performances chargement images
- Documentation composants et services
- Revue code et résolution bugs

### **Tâche 6 : Intégration et polish** 
- Intégration avec système de navigation existant
- Ajout animations et micro-interactions
- Validation critères d'acceptance
- Préparation démo finale

### **Estimation de complexité** 
- **Points Story** : **13 points** (équipe moyenne)
- **Risques identifiés** : 
  - Permissions Bluetooth cross-platform
  - Performance upload images grandes tailles
  - Compatibilité devices Bluetooth variés

### **Dépendances externes**
-  Modèle Child existant (US-102 création enfant)
-  Configuration Firebase existante
-  API devices babyphone (à définir avec hardware team)