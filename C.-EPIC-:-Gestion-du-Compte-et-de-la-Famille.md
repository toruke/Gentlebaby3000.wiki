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
* Connexion réussie : Un utilisateur qui possède un compte valide, sait saisir ses identifiants, et se retrouve connecté à son espace personnel.
* Identifiants incorrects : Un utilisateur tente de se connecter, mais saisit un email ou mot de passe incorrect, alors un message d’erreur apparaît.
### Priorité : Elevée

## US-106 – Déconnexion

En tant qu’utilisateur inscrit, je veux pouvoir me déconnecter, afin de sécuriser mon accès et de protéger mes données.
### Description
Tout utilisateur inscrit peut se déconnecter de manière sécurisée.
### Critères d’acceptation 
* Déconnexion réussie : Un utilisateur qui est connecté, sait cliquer sur “Se déconnecter”, et il est déconnecté et redirigé vers l’écran de connexion.

### Priorité : Elevée

