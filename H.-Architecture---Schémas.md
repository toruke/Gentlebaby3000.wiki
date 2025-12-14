# 8. Architecture / Schémas

> #### A. Schémas (réseau, électronique, DB, UML, …)
> #### B. Structure de l’application
> #### C. Conception de la DB
> #### D. Présentation de l’API (+ lien documentation)
> #### E. Fonctionnements intéressants
> #### F. Configurations
> #### G. Documents utiles

## A. Schémas techniques

### Schéma Entité-Association (Base de Données)

![GentleBaby-EA drawio](https://github.com/user-attachments/assets/9d11fdec-2665-4ce5-844f-33e0200c6a14)

#### Description : 

Nous schématisons la base de données avec un modèle entité-association pour clarifier les relations métier fondamentales entre les différentes entités, indépendamment de l'implémentation technique. Cette approche permet de définir clairement qui est lié à qui et selon quelles règles, avant d'adapter cette structure conceptuelle aux spécificités de Firebase. Ainsi, on conserve une vision d'ensemble cohérente des interactions tout en optimisant ensuite le stockage et les requêtes pour le NoSQL.

#### Entités :

- Family : Structure centrale regroupant tous les membres et enfants
- User : Utilisateurs (parents, tuteurs) avec compte personnel
- Child : Enfant surveillé, au centre des tâches et du babyphone
- Device : Appareils physiques (émetteurs/récepteurs) appairés aux comptes
- Babyphone_Session : Session active de surveillance entre un émetteur et un récepteur
- PLANNING : Créneaux horaires définissant les tours de garde
- Task : Tâches assignées (changes, repas, sommeil...)
- Recurrent_Task : Tâches répétitives programmées
- Ponctual_Task : Tâches uniques à date spécifique
- Notification : Alertes et messages pour tous les événements importants
- Invitation : Système d'invitation pour rejoindre une famille
- Membership : Appartenance d'un user à une famille avec un rôle
- Child_In_Family : Lien enfant ↔ famille (un enfant, une famille)
- Device_Assignment : Appairage appareils → users ou enfants

## B. Structure de l'application

### Architecture Mobile 
```
GentleBaby3000/
├── app/                    # Routing Expo (file-based routing)
│   ├── (tabs)/            # Navigation par onglets
│   ├── *Route/            # Routes sur un thème 
│   ├── _layout.tsx        # Layout racine
│   └── index.tsx          # Page d'accueil
├── src/                   # Code métier
│   ├── components/        # Composants réutilisables
│   ├── screens/           # Composants d'écran
│   ├── hooks/             # Custom React hooks
│   ├── models/            # Types TypeScript
│   ├── services/          # API, Firebase, logique métier
│   └── utils/             # Helpers, validators
└── config/                # Configuration (Firebase, etc.)
```

#### Pattern utilisé : Feature-Based Routing + Layered Architecture

| Couche | Technologie | Rôle |
|--------|-------------|------|
| **Routing** | Expo Router | Navigation file-based |
| **UI** | React Native + Tailwind | Interface mobile |
| **State** | React Hooks + Context | Gestion état local |
| **Data** | Firebase Firestore | Base de données temps réel |
| **Auth** | Firebase Auth | Authentification |
| **Types** | TypeScript | Sécurité typage |
| **Config** | Environment-based | Configuration |

## **C. Conception de la DB**

### **Structure Firebase Firestore**
```javascript
// Collection principale : families
families/{familyId}
├── name: "Famille Dupont"
├── members: [
│     {userId: "123", role: "parent", status: "active"}
│   ]
├── children: [
│     {childId: "abc", name: "Lucas", birthday: "2022-01-01"}
│   ]
├── devices: [
│     {deviceId: "d1", type: "recepteur", assignedTo: "abc"}
│   ]
└── createdAt: timestamp
```

### **Collections séparées pour performances** :
- `users/{userId}` - Profils utilisateurs
- `tasks/{taskId}` - Tâches avec `familyId` pour requêtes
- `notifications/{notificationId}` - Système de notifications

### **Règles de sécurité** :
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Un user ne peut accéder qu'à ses familles
    match /families/{familyId} {
      allow read, write: if request.auth != null 
        && resource.data.members.hasAny(request.auth.uid);
    }
  }
}
```


## **D. Présentation de l'API**

```mermaid
graph LR
    %% Styles généraux et couleurs des fonds de subgraph
    classDef app fill:#007BFF,stroke:#0056B3,stroke-width:3px;
    classDef services fill:#FF8C00,stroke:#CC7000,stroke-width:3px;
    classDef firebase fill:#DC3545,stroke:#B02A36,stroke-width:3px;
    
    %% Styles pour les éléments internes
    classDef app_elem fill:#66B3FF,stroke:#0056B3,stroke-width:2px;
    classDef services_elem fill:#FFB86E,stroke:#CC7000,stroke-width:2px;
    classDef firebase_elem fill:#FF6B77,stroke:#B02A36,stroke-width:2px;
    
    %% Styles pour les flèches (Épaisseur seule, la couleur du texte est laissée par défaut)
    linkStyle default stroke-width:2.5px, font-size:14px;
    
    subgraph Client ["📱 APPLICATION REACT NATIVE"]
        direction TB
        style Client fill:#007BFF,stroke:#0056B3
        UI["Composants UI / Écrans"]:::app_elem
        Hooks["Hooks Personnalisés<br/>(useSignUp, useChild, etc.)"]:::app_elem
    end

    subgraph API_Layer ["⚙️ COUCHE SERVICES (API INTERNE)"]
        direction TB
        style API_Layer fill:#FF8C00,stroke:#CC7000
        
        %% Le nœud transparent force le titre à s'afficher correctement.
        A( )
        style A fill:#FF8C00,stroke:#FF8C00
        
        AuthService["🔒 auth.ts<br/>(Gestion Identité)"]:::services_elem
        UserService["👤 user.ts<br/>(Données Profil)"]:::services_elem
        FamilyService["👨‍👩‍👧 familyService.ts<br/>(Famille & Fichiers)"]:::services_elem
        PlanningService["📅 planning.ts<br/>(Agenda)"]:::services_elem
    end

    subgraph Backend ["🔥 BACKEND (API FIREBASE)"]
        direction TB
        style Backend fill:#DC3545,stroke:#B02A36
        FirebaseAuth[("Authentication<br/>(Email/Mdp, Tokens)")]:::firebase_elem
        Firestore[("Cloud Firestore<br/>(DB NoSQL)")]:::firebase_elem
        Storage[("Cloud Storage<br/>(Fichiers)")]:::firebase_elem
    end

    %% Flux généraux
    UI --> Hooks
    Hooks -- "Auth & Logout" --> AuthService
    Hooks -- "Lecture/Écriture Profil" --> UserService
    Hooks -- "Création/Gestion Famille" --> FamilyService
    Hooks -- "Lecture Planning" --> PlanningService
    
    %% Liaison Services <-> Backend
    AuthService --> FirebaseAuth
    UserService --> Firestore
    FamilyService --> Firestore
    FamilyService --> Storage
    PlanningService --> Firestore
    
    %% Interactions directes (À optimiser)
    Hooks -. "Appels Firebase directs<br/>(à éviter: ex. useSignup)" .-> FirebaseAuth
```

### I. Le Client (Bleu)

Cette couche représente l'application front-end visible par l'utilisateur.

| Élément | Description | Rôle |
|---------|-------------|------|
| **Composants UI / Écrans** | La vue pure de l'application (formulaires, boutons, affichage des données). | Déclenche les actions et affiche les résultats. |
| **Hooks Personnalisés** | (ex: `useSignup`, `useCreateChild`, `useCurrentUserProfile`). | Gèrent la logique d'état (chargement, erreurs, validation) et orchestrent les appels à la couche Services. |

**Principe clé :** Le Client ne doit jamais communiquer directement avec la base de données brute (Firestore, Storage).

### II. La Couche Services (API Interne - Orange)

C'est la couche d'abstraction et de logique métier de votre projet. C'est elle qui centralise tous les appels externes, agissant comme votre propre API.

| Fichier Service | Domaine Fonctionnel | Exemples de Fonctionnalités |
|-----------------|---------------------|-----------------------------|
| **auth.ts** | Authentification | `signUp`, `logout`, vérification des tokens. |
| **user.ts** | Profil Utilisateur | `upsertUser` (création/mise à jour du document utilisateur dans Firestore). |
| **familyService.ts** | Famille et Stockage | `createFamily` (incluant la logique de transaction atomique `writeBatch`) et gestion des photos (`deleteFamilyPhoto`). |
| **planning.ts** | Agenda | `getPlanningSlots` (requêtes complexes pour récupérer les événements par date et famille). |

**Avantage :** Si vous deviez changer la technologie de base de données, seules les fonctions dans ce dossier seraient à modifier.

### III. Le Backend (API Firebase - Rouge)

Ce sont les services cloud fournis par Google, qui représentent l'API externe que vous consommez.

| Service Firebase | Rôle | Type de Données Gérées |
|------------------|------|-------------------------|
| **Authentication** | Gestion de l'identité et de la sécurité des utilisateurs. | Emails, mots de passe, tokens de session, statut de vérification. |
| **Cloud Firestore** | Base de données NoSQL flexible et évolutive. | Documents utilisateur (`user`), documents de familles (`family`), événements de planning (`plannings`). |
| **Cloud Storage** | Stockage de fichiers binaires. | Images de profil de famille ou d'enfant. |

### IV. Le Flux à Optimiser (Flèche en pointillé)

La flèche en pointillé représente les appels de la librairie Firebase (ex: `updateProfile` ou `fetchSignInMethodsForEmail`) qui sont effectués directement depuis un Hook (`useSignup.ts`).

## **E. Fonctionnements intéressants**

### **Sessions Babyphone Temps Réel**
```dart
// Workflow d'une session
1. USER démarre BABYPHONE_SESSION
2. Connexion entre DEVICE émetteur (parent) et récepteur (enfant)
3. Stream audio établi via WebRTC/Firebase
4. NOTIFICATION envoyée aux autres membres
5. Session enregistrée avec métriques qualité
```

### **Système de Tours de Garde**
```dart
// Algorithme d'assignation automatique
1. Récupération PLANNING des créneaux
2. Vérification disponibilité MEMBERS  
3. Assignation équitable basée sur historique
4. Notification des tours assignés
```

### **Synchronisation Multi-devices**
- Données synchronisées en temps réel via Firestore
- Conflits résolus via timestamp serveur
- États optimistes pour UX fluide

## **F. Configurations**

### **Variables d'environnement** :
```dart
// firebase_config.dart
const firebaseConfig = FirebaseOptions(
  apiKey: "xxx",
  authDomain: "gentlebaby-xxx.firebaseapp.com",
  projectId: "gentlebaby-xxx",
  storageBucket: "gentlebaby-xxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:xxx"
);
```


## Architecture Electronique


### **Babyphone Emmeteur**
```mermaid
graph TD
    subgraph PICO_W_EMETTR ["Raspberry Pi Pico W (Émetteur)"]
        A["GP26 / ADC0"]
        B["3V3 OUT"]
        C["GND"]
    end
    
    subgraph MICRO_GROVE ["Microphone Grove Analogique"]
        D["Signal OUT (Fil Jaune/Blanc)"]
        E["VCC"]
        F["GND"]
    end

    D --> A
    E --> B
    F --> C
```
#### 1. Justification Électronique : Babyphone Émetteur (Microphone)

Architecture : Le rôle de l'Émetteur est de transformer une variation de pression acoustique en une valeur numérique (conversion Analogique-Numérique, ADC) en vue d'une transmission série (Wi-Fi).

| Broche Pico W | Broche Microphone | Fonction | Justification Électronique |
|---------------|-------------------|----------|---------------------------|
| 3V3 OUT | VCC | Alimentation du Module (VDD) | Le microphone Grove contient un préamplificateur qui nécessite une alimentation stable. Le Pico W fournit un signal 3.3V régulé. |
| GND | GND | Masse (VSS) | Établit le potentiel de référence (0V) commun au Pico W et au microphone. |
| GP26 | Signal OUT | Entrée ADC (ADC0) | GP26 est la première entrée ADC du RP2040. Elle numérise le signal analogique du microphone sur 12 bits (valeurs 0 à 4095) à un taux de 8 kHz. |

Babyphone recepteur

```mermaid
graph TD
    subgraph PICO_W_RECEPTR ["Raspberry Pi Pico W (Récepteur)"]
        G["GP16 / PWM (Port D16)"]
        H["VBUS (5V CRITIQUE)"]
        I["GND"]
    end
    
    subgraph AMPLI_PAM8406 ["Amplificateur PAM8406"]
        J["L IN (Signal)"]
        K["VCC (Alimentation 5V)"]
        L["GND (Alimentation)"]
        M["LOUT +"]
        N["LOUT -"]
        O["GND (Signal)"]
    end
    
    P["Haut-Parleur 8 Ohm"]

    G -- "Signal D16" --> J
    I -- "Masse Signal D16" --> O
    H -- "Alimentation 5V VBUS" --> K
    I -- "Masse Alimentation" --> L
    M --> P
    N --> P

```
#### 2. Justification Électronique : Babyphone Récepteur (Haut-Parleur)

Architecture : Le Récepteur convertit les données numériques reçues par Wi-Fi en un signal audio analogique (PWM), puis amplifie ce signal pour le haut-parleur.

| Broche Pico W | Broche Amplificateur (PAM8406) | Fonction | Justification Électronique et Critique |
|---------------|--------------------------------|----------|--------------------------------------|
| VBUS (5V) | VCC (Alimentation) | Alimentation de Puissance (VCC) | **CRITIQUE**. Le PAM8406 requiert 5V pour délivrer la puissance nécessaire au haut-parleur 8Ω. La broche VBUS (5V direct de l'USB) est utilisée car le 3.3V est insuffisant. |
| GND (Alimentation) | GND (Alimentation) | Masse de Puissance | Complète la boucle d'alimentation 5V de l'amplificateur. |
| GP16 | L IN (Signal) | Sortie PWM | GP16 génère le signal audio PWM. Le PAM8406 amplifie ce signal à très faible puissance. |
| GND (Signal) | GND (Entrée Signal) | Masse du Signal | Fournit le potentiel de référence pour le signal audio entrant. |
| LOUT + & LOUT - | Haut-Parleur 8Ω | Sortie Amplifiée | Ces bornes BTL (Bridge-Tied Load) fournissent le courant et la tension accrus pour piloter le haut-parleur. |

## **H. Documents utiles**

### **Liens vers documentation** :
- [Documentation de la DB](https://github.com/toruke/Gentlebaby3000/wiki/Base-de-donn%C3%A9e)
- [Structure du projet complet](https://github.com/toruke/Gentlebaby3000/wiki/G.-M%C3%A9thodologie#architecture-du-projet-)
- [Maquettes UI -à venir-]()

### **Outils de développement** :
- **Diagrammes** : Draw.io
- **API Testing** : Postman
- **DB Management** : Firebase Console

### **Références** :
- [Documentation Firebase](https://firebase.google.com/docs)
- [Guide expo](https://expo.dev/)
- [Guide React-native](https://reactnative.dev/)
- [Vidéo Guide d'utilisation Firebase, sécurisation des données](https://www.youtube.com/watch?v=s9W_LdINhmA)
- Conseils IA (chatGPT)