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

> à faire.. 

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


## **G. Documents utiles**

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