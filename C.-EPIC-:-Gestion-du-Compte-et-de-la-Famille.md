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
## US-100 – Inscription 

### **Informations générales**

**Code unique** : US-100  
**Titre** : Inscription  
**Epic associé** : Gestion des Profils Enfants  
**Valeur pour le client** : Élevée  

En tant que nouvel utilisateur, je veux pouvoir créer un compte afin de accéder à l’application et créer ou rejoindre une famille.

### Description 

L’utilisateur doit pouvoir s’inscrire à l’application via un formulaire d’inscription. Il doit rentrer son prénom, son nom, adresse mail, un mot de passe et une confirmation de mot de passe. Tous les champs sont obligatoire. Lors de la validation, une entrée est créée dans la collection user (avec firstName, lastName, email et createdAt). Firebase Auth gère l’authentification et le stockage sécurisé du mot de passe associé à l’adresse e-mail.

### Critères d’acceptation

* Inscription réussie : Vu qu’aucun compte n’existe pour l’utilisateur, il saisit des informations valide. Alors le compte est créé et l’utilisateur est redirigé vers la page utilisateur.
* Email non conforme : L’utilisateur tente de s’inscrire mais l’adresse mail est soit déjà associée à un compte ou soit qu’elle n’est pas valide (pas @ ou pas de « . » après @) alors l’application affiche un message d’erreur. 
* Mot de passe non conforme :
* L’utilisateur saisit un mot de passe trop faible (moins de 8 caractères, pas de majuscule, pas de chiffre ou de caractère spécial), alors l’application affiche un message d’erreur. Si la confirmation du mot de passe ne correspond pas, un message d’erreur est affiché.

### Analyse technique
* Backend : API d'inscription avec génération de token JWT
* Base de données : schéma Utilisateur, Famille, ProfilEnfant
* Sécurité : hashage mot de passe (bcrypt)
* Validation email côté backend

### Décomposition en sous-tâches
1.	Interface formulaire d'inscription
2.	API POST /api/auth/register
3.	Service de création de famille

## US-101 – Création compte famille

### **Informations générales**

**Code unique** : US-101  
**Titre** : Création du compte de la famille  
**Epic associé** : Gestion des Profils Enfants  
**Valeur pour le client** : Élevée    

En tant que nouvel utilisateur connecté, je veux pouvoir créer une famille afin de pouvoir gérer ses membres et associer mes proches à mon compte.

### Description

L’utilisateur connecté doit pouvoir à partir d’un bouton créer sa famille. Dans le formulaire qui apparait, l’utilisateur rentre le nom de sa famille (obligatoire) et une photo de famille éventuel. Lors de la validation, une entrée est créée dans la collection family (avec name, createdBy, createdAt et un avatar) et une autre dans la collection memberShip (avec familyId, userId qui est l’id de l’authentification, rôle qui est tuteur, status qui active par défaut, createdAt).

### Critères d’acceptation 

* Création réussie : Lorsque l’utilisateur connecté rentre les informations sur sa famille dans le formulaire et les valide, celle-ci créée une nouvelle famille dans la base de données et l’utilisateur apparait dans la famille comme tuteur. Un message de succès s’affiche et renvoie vers la page de gestion de la famille.
* Création échouée : Lorsque l’utilisateur tente de créer sa famille, mais lors de l’envoi des données, il y a une erreur interne (problème réseau, Firebase), un message d’erreur est envoyé à l’utilisateur et il peut retenter la création de sa famille.
* Erreur de connexion : Si l’utilisateur tente de créer sa famille, mais qu’il n’est pas connecté, cela renvoie une erreur et le dirige vers la page de connexion. 


## US-102 – Création profil de l’enfant

### **Informations générales**

**Code unique** : US-102 <br>
**Titre** : Création du profil de l'enfant <br>
**Epic associé** : Gestion des Profils Enfants <br> 
**Valeur pour le client** : Élevée  

En tant que tuteur je peux créer un profil de mon enfant afin de le relier à mon compte.

### Description

L’utilisateur doit pouvoir renseigner les informations de son enfant (prénom, nom, date de naissance, genre (M-F-X))

### Critères d’acceptation

* **Création du profil réussie** : En tant que tuteur, je sais rentrer les données de mon enfant alors son profil apparait dans mon compte.
* **Date de naissance non conforme** : Lorsque je rentre la date de naissance, celle-ci n’est pas valide (jj/mm/yyyy).

## US-103 – Association du babyphone récepteur (Bébé)

### **Informations générales**

**Code unique** : US-103  <br>
**Titre** : Association du babyphone récepteur (Bébé) <br>
**Epic associé** : Gestion des Profils Enfants <br>
**Valeur pour le client** : Élevée  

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


## US-104 – Gestion multi-bébés
### **Informations générales**

**Code unique** : US-104 <br>
**Titre** : Gestion multi-bébé <br> 
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Faible
 
En tant que tuteur, je veux pouvoir créer plusieurs profils enfant, afin de gérer plusieurs babyphones récepteurs si ma famille a plusieurs enfants.

### Description

Le Tuteur peut gérer plusieurs profils d’enfants, chacun lié à un babyphone récepteur distinct.

### Critères d’acceptation

* **Ajout d’un nouvel enfant** : Le tuteur ayant déjà un enfant configuré, sait cliquer sur  “Ajouter un enfant” et rentrer ses informations, et le profil du nouvel enfant est créé et un babyphone récepteur peut lui être associé.

## US-105 – Connexion

### **Informations générales**

**Code unique** : US-105  <br>
**Titre** : Connexion <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Élevée  <br>

En tant qu’utilisateur inscrit, je veux pouvoir me connecter afin de sécuriser mon accès et de protéger mes données.
### Description 
Tout utilisateur inscrit peut se connecter de manière sécurisée.
### Critères d’acceptation
* **Connexion réussie** : Un utilisateur qui possède un compte valide, sait saisir ses identifiants, et se retrouve connecté à son espace personnel.
* **Identifiants incorrects** : Un utilisateur tente de se connecter, mais saisit un email ou mot de passe incorrect, alors un message d’erreur apparaît.
### Priorité : Elevée

## US-106 – Déconnexion

### **Informations générales**

**Code unique** : US-106  <br>
**Titre** : Déconnexion <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Élevée  

En tant qu’utilisateur inscrit, je veux pouvoir me déconnecter, afin de sécuriser mon accès et de protéger mes données.
### Description
Tout utilisateur inscrit peut se déconnecter de manière sécurisée.
### Critères d’acceptation 
* **Déconnexion réussie** : Un utilisateur qui est connecté, sait cliquer sur “Se déconnecter”, et il est déconnecté et redirigé vers l’écran de connexion.


## US-107 – Invitation de Membres

### **Informations générales**

**Code unique** : US-107  <br>
**Titre** : Invitation de membres <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Élevée  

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


## US-108 – Acceptation d’invitation et association d’un émetteur

### **Informations générales**

**Code unique** : US-108<br>
**Titre** : Acceptation d’invitation et association d’un émetteur<br>
**Epic associé** : Gestion des Profils Enfants<br>
**Valeur pour le client** : Élevée  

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


## US-109 – Gestion des rôles et des appareils

### **Informations générales**

**Code unique** : US-109 <br>
**Titre** : Gestion des rôles et des appareils <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Élevée  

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


## US-110 – Modification des rôles 
### **Informations générales**

**Code unique** : US-110  <br>
**Titre** : Modification des rôles <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Moyenne

En tant que tuteur, je veux pouvoir modifier les rôles des membres afin de garder le contrôle sur la famille.
### Description
Le tuteur peut changer les rôles (Tuteur/Membre). Mais un membre ne peut pas supprimer une famille ni un babyphone récepteur.
### Critères d’acceptation :
Modification de rôle par un tuteur : Un tuteur peux changer le rôle d’un membre  (ex. Tuteur secondaire), la modification sera alors enregistrée et appliquée.
Restriction pour un Membre : Quand un membre tente de modifier les rôles, l’application refuse et affiche une erreur.


## US-111 – Édition du profil utilisateur
### **Informations générales**

**Code unique** : US-111 <br>
**Titre** : Edition du profil enfant  <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Moyenne

En tant qu’utilisateur, je veux modifier mes informations personnelles afin de garder mon profil à jour.
### Description
Chaque utilisateur peut modifier son nom, son adresse mail et son mot de passe.
### Critères d’acceptation
* **Modification réussie** : Un utilisateur connecté peut mettre à jour son profil et le sauvegarder, et les modifications sont visibles immédiatement.
* **Erreur de saisie** : Un utilisateur saisit une donnée invalide (ex : email mal formaté, mot de passe invalide) quand il tente de sauvegarder, alors l’application affiche un message d’erreur.

## US-112 – Gestion de l’appareil émetteur

### **Informations générales**

**Code unique** : US-112  <br>
**Titre** : Gestion de l’appareil émetteur <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Moyenne

En tant qu’utilisateur, je veux voir le statut de mon babyphone émetteur et pouvoir le réinitialiser, afin de m’assurer qu’il fonctionne correctement.
### Description
Chaque utilisateur peut contrôler l’état de son babyphone émetteur (en ligne, hors ligne).
### Critères d’acceptation
* **Consultation du statut** : Un utilisateur connecté qui consulte son profil d’appareil, voit le statut en temps réel.
* **Réinitialisation** : Un utilisateur rencontre un problème avec son émetteur quand il clique sur “Réinitialiser”, alors l’appareil est remis à zéro et prêt à être reconfiguré.

## US-113 – Réinitialisation de mot de passe

### **Informations générales**

**Code unique** : US-113 <br>
**Titre** : Réinitialisation de mot de passe <br>
**Epic associé** : Gestion des Profils Enfants<br>
**Valeur pour le client** : Moyenne

En tant qu’utilisateur, je veux réinitialiser mon mot de passe si je l’ai oublié afin de retrouver l’accès à mon compte.
### Description
Un utilisateur peut demander un email de réinitialisation et définir un nouveau mot de passe.
### Critères d’acceptation
* **Demande de réinitialisation** : Lorsqu’un utilisateur a oublié son mot de passe, il saisit son email sur l’écran “Mot de passe oublié”, alors un email de réinitialisation est envoyé.
* **Réinitialisation réussie** : L’utilisateur clique sur le lien reçu par mail et il saisit un nouveau mot de passe conforme, alors son mot de passe est mis à jour et il peut se reconnecter.
### Priorité : Moyenne

## US-114 – Multi appareils (applications)

### **Informations générales**

**Code unique** : US-114 <br>
**Titre** : Multi appareils <br>
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Faible

En tant qu’utilisateur, je veux pouvoir être connecté sur plusieurs appareils afin de accéder à mon compte depuis différents supports (mobile, tablette, web).
### Description
Un même compte peut être utilisé en simultané sur plusieurs applications.
### Critères d’acceptation
* **Connexion simultanée** : Un utilisateur connecté sur un téléphone, peux aussi se connecte aussi sur une tablette et les deux sessions restent actives.
* **Synchronisation des données** : Un utilisateur est connecté sur plusieurs appareils et quand une donnée est modifiée (ex : profil, appareil), alors le changement est visible sur tous les appareils.

## US-115 – Révocation d’accès
### **Informations générales**

**Code unique** : US-115 <br>
**Titre** : Révocation d'accès <br> 
**Epic associé** : Gestion des Profils Enfants  <br>
**Valeur pour le client** : Moyenne

En tant que tuteur, je veux pouvoir retirer un membre de la famille afin de désactiver son accès et son babyphone émetteur associé.
### Description
Le tuteur peut supprimer un membre, ce qui désactive immédiatement son compte dans la famille et son babyphone émetteur.
### Critères d’acceptation 
* **Révocation réussie** : Le tuteur peut choisir de retirer un membre et alors l’accès du membre est révoqué et son appareil déconnecté.
* **Confirmation requise** : Quand le tuteur veut supprimer un membre et qu’il clique sur “Retirer” alors une confirmation est demandée pour éviter les erreurs.


## US-116 - Profil Enfant 

### **Informations générales**

**Code unique** : US-116  
**Titre** : Profil Enfant - Vue détaillée avec photo et association babyphone  
**Epic associé** : Gestion des Profils Enfants  
**Valeur pour le client** : Élevée  

### **Description**

**En tant que** Tuteur
**je souhaite** pouvoir accéder à une vue détaillée du profil de mon enfant avec photo et association d'un babyphone  
**afin de** visualiser toutes ses informations, personnaliser son profil et lui associer un device pour le monitoring.

L'écran de profil enfant doit afficher toutes les informations de l'enfant (prénom, nom, genre, date de naissance) avec une photo de profil personnalisable. Un système d'association de babyphone permet de lier un device récepteur à l'enfant pour le monitoring audio. La photo peut être ajoutée via appareil photo ou galerie, et le babyphone peut être associé via scan Bluetooth des devices disponibles.

### **Critères d'acceptation**

**Scénario photo profil** : Étant donné que je suis sur le profil de mon enfant, lorsque je clique sur la zone photo et sélectionne "Prendre une photo", alors l'appareil photo s'ouvre et après capture la photo s'affiche immédiatement dans le profil et est sauvegardée dans le cloud

**Scénario association babyphone** : Étant donné que mon enfant n'a pas de babyphone associé, lorsque je clique sur "Associer un babyphone" et sélectionne un device dans la liste des devices Bluetooth disponibles, alors l'association est confirmée et le statut "Connecté" s'affiche sur le profil

**Scénario gestion babyphone** : Étant donné qu'un babyphone est associé à l'enfant, lorsque je clique sur "Gérer le babyphone" puis "Dissocier", alors le device est retiré et le bouton "Associer un babyphone" réapparaît

### **Analyse technique**

- Modèle de données étendu avec champs : profile_picture_url, babyphone_device_id, device_status  
- Service Firebase Storage pour l'upload des photos de profil  
- Intégration Bluetooth (react-native-ble-plx) pour le scan des devices babyphone  
- Composant image picker avec options caméra/galerie  
- Gestion des permissions (CAMERA, BLUETOOTH, MEDIA_LIBRARY)

### **Décomposition en sous-tâches**

- Extension du modèle Child avec champs photo et babyphone  
- Création de l'écran ChildProfileScreen avec affichage des informations  
- Implémentation du composant ProfilePictureEditor avec prise de photo et sélection galerie  
- Développement du service Bluetooth pour scan et association des devices  
- Création du composant BabyphoneAssociation avec interface de gestion  
- Intégration Firebase Storage pour l'upload des photos  
- Gestion des états de connexion Bluetooth et indicateurs visuels

### **Estimation de la complexité** : 21 points


## US-117 - Interface du Compte Famille

### **Informations générales**
- **Code unique** : US-117
- **Titre** : Interface principale du compte famille après création
- **Epic associé** : Gestion du Compte et de la Famille
- **Valeur pour le client** : Élevée

### **Description**
En tant que Tuteur, je souhaite accéder à l'interface principale du compte famille après sa création, afin de gérer efficacement l'organisation des soins du bébé et la coordination entre les membres.

Cette interface sert de hub central pour coordonner tous les aspects des soins du bébé au sein de la famille. Elle permet une vision unifiée des activités, une répartition équitable des responsabilités entre les membres, et une gestion simplifiée du quotidien autour de l'enfant.

### **Contexte**
Cette US fait suite à la création du compte (réalisée par un autre développeur)



### **Critères d'acceptation**

#### **Scénario Accueil Dashboard :**
**Étant donné** que je suis Tuteur et que je viens de créer mon compte famille, **Lorsque** j'accède à l'interface principale, **Alors** je vois un message de bienvenue personnalisé "Bonjour [Prénom] dans la famille [NomFamille]", **je vois** la prochaine activité concernant mes enfants si elle existe **Et** j'ai accès à la navigation principale

#### **Scénario Navigation Principale :**
**Étant donné** que je suis sur l'interface du compte famille, **Lorsque** je regarde la barre de navigation, **Alors** je vois 4 onglets principaux :
  - Activités Santé Bébé
  - Gestionnaire de Tours de Garde
  - Planning Familial
  - Gestion des Utilisateurs & Appareils

#### **Scénario Paramètres Famille :**
**Étant donné** que je suis sur le dashboard famille, **Lorsque** je clique sur "Paramètres du compte", **Alors** j'accède aux configurations de la famille **Et** je peux modifier le nom de famille, les préférences de notifications, etc.

### Analyse technique 

**Modèles de données :**
```typescript
interface Family {
  id: string;
  familyName: string;
  members: FamilyMember[];
  children: ChildProfile[];
  settings: FamilySettings;
}

interface UpcomingActivity {
  childName: string;
  taskName: string;
  scheduledTime: Date;
  assignedTo: string;
}
```

**Structure fichiers :(pour le routing)**
```
app/
├── (family)/
│   ├── _layout.tsx          # Layout principal
│   ├── dashboard.tsx        # Page accueil
│   ├── settings.tsx         # Paramètres
│   └── (tabs)/
│       ├── _layout.tsx      # Navigation tabs
│       ├── health/index.tsx
│       ├── shifts/index.tsx
│       ├── planning/index.tsx
│       └── management/index.tsx
```

### Décomposition en sous-tache

- Créer `(family)/_layout.tsx` avec SafeAreaProvider
- Configurer le routing pour le groupe famille
- Implémenter la structure de base
- Développer `(tabs)/_layout.tsx` avec bottom tab bar
- Configurer les 4 onglets avec icônes et labels
- Gérer la navigation entre sections
- Implémenter `dashboard.tsx` avec message de bienvenue
- Afficher la prochaine activité (carte conditionnelle)
- Ajouter le paragraphe explicatif
- Intégrer les boutons d'action
- Développer `settings.tsx` avec formulaire
- Gérer la modification du nom de famille
- Configurer les préférences de notifications 
- Créer les 4 pages vides avec message "Bientôt disponible"


### **Estimation de la complexité** : 8 points


---


## **US-119 - Pages de Bienvenue et d'Accueil**

### **Informations générales**

- **Code unique** : US-119
- **Titre** : Création des pages de bienvenue et d'accueil principale
- **Epic associé** : EPIC-100 - Expérience Utilisateur Foundation  
- **Valeur pour le client** : Élevée (premier contact avec l'application)

### **Description**

**En tant qu'utilisateur**, je veux avoir une expérience immersive dès l'ouverture de l'application avec une page de bienvenue attractive, puis accéder à un espace d'accueil intuitif me permettant de visualiser et gérer mes familles, afin de naviguer facilement dans l'application et accéder rapidement à mes contenus.

Implémentation de l'interface d'entrée et de l'espace principal de l'application, comprenant une page de bienvenue animée pour les nouveaux utilisateurs et une page d'accueil complète avec navigation et gestion des familles pour les utilisateurs connectés.


### **Critères d'acceptation**

**Scénario 1 : Page de bienvenue animée**
- Étant donné que j'ouvre l'application pour la première fois
- Quand la page de bienvenue s'affiche
- Alors je vois des formes abstraites colorées animées en fond
- Et je vois le logo de l'application au centre
- Et je peux accéder à la connexion via un bouton visible
- Et je peux accéder à l'inscription via un lien clair

**Scénario 2 : Accès à l'authentification**
- Étant donné que je suis sur la page de bienvenue
- Quand je clique sur "Connexion"
- Alors j'accède à la page de connexion
- Et je peux retourner à la page de bienvenue

**Scénario 3 : Page d'accueil connectée**
- Étant donné que je suis authentifié
- Quand j'accède à la page d'accueil
- Alors je vois un header avec le logo compte, création famille et déconnexion
- Et je vois la liste de mes familles sous forme de carrousel horizontal
- Et chaque famille affiche son nom et son image
- Et je peux cliquer sur une famille pour accéder à son espace

**Scénario 4 : États vides et navigation**
- Étant donné que je n'ai pas de famille
- Quand j'accède à la page d'accueil
- Alors je vois un message m'incitant à créer ma première famille
- Et le bouton de création de famille est visible et fonctionnel

### **Analyse technique**

**Composants à développer :**
- `WelcomeScreen` : Page avec animations et design attractif
- `HomeScreen` : Interface principale avec header et carrousel
- Intégration avec le système d'authentification existant
- Navigation entre les pages via Expo Router

**Technologies requises :**
- `react-native-reanimated` pour les animations fluides
- `expo-router` pour la navigation
- `firebase/firestore` pour récupérer les données familles
- Composants React Native pour l'UI

**Données nécessaires :**
- Liste des familles de l'utilisateur depuis Firestore
- Informations utilisateur pour le header
- État d'authentification pour l'affichage conditionnel

### **Décomposition en sous-tâches**

#### **Tâche 1 : Page de Bienvenue Animée** (8 points)
- Création des formes abstraites animées avec couleurs pastels
- Intégration du logo/au milieu des animations
- Design des boutons de connexion et inscription
- Animations fluides et performantes

#### **Tâche 2 : Page d'Accueil Header** (5 points)
- Header avec logo compte (navigation vers profil)
- Bouton création de famille fonctionnel
- Bouton déconnexion avec confirmation
- Affichage conditionnel selon l'authentification

#### **Tâche 3 : Carrousel des Familles** (8 points)
- Composant carrousel horizontal scrollable
- Carte famille avec image et nom
- Gestion du clic vers l'espace famille
- État vide avec message incitatif

#### **Tâche 4 : Intégration et Données** (5 points)
- Connexion avec Firestore pour récupérer les familles
- Gestion des états de chargement
- Intégration avec le système d'authentification
- Tests de navigation et responsive design

#### **Tâche 5 : Optimisation et Polish** 
- Optimisation des performances des animations
- Corrections UI/UX finales
- Tests sur différents devices

**Estimation de la complexité** : 8 points
