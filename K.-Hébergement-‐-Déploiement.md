# 11. Hébergement - Déploiement

Cette section détaille les environnements et les mécanismes utilisés pour héberger les services backend et mettre à disposition l'application mobile.

## 11.1 Hébergement

L'architecture d'hébergement du projet repose sur un modèle **Backend-as-a-Service (BaaS)**, déléguant l'intégralité de la gestion serveur à la plateforme **Google Firebase**.

Le choix de Firebase permet de s'affranchir de la gestion d'infrastructure pour les aspects suivants :

| Composant | Service Firebase | Rôle dans l'architecture | Modèle de données / Note |
|-----------|------------------|--------------------------|--------------------------|
| **Backend/Base de données** | **Cloud Firestore** | Héberge la source de vérité des données de l'application (utilisateurs, familles, tâches, sessions). | Base de données NoSQL distribuée. L'accès est contrôlé par des **règles de sécurité Firestore** gérées dans la console Firebase. |
| **Authentification** | **Firebase Auth** | Gère les identités des utilisateurs et le cycle de vie des sessions. | Utilise la persistance native de React Native (`AsyncStorage`) pour maintenir la connexion sur l'appareil. |
| **Fichiers / Assets** | **Cloud Storage** | Stocke les fichiers volumineux non transactionnels, tels que les photos de profil ou les images. | Basé sur des buckets Google Cloud. L'accès est géré par des **règles de sécurité Storage**. |
| **Logique Applicative** | **Client-Side** | Le code d'application (React Native) contient l'intégralité de la logique métier. | Cela signifie que l'application interagit directement avec Firestore/Auth ; il n'y a **pas** de serveur d'API intermédiaire (type Cloud Functions ou Node.js). |

---

## 11.2 Déploiement

Le processus de livraison de l'application mobile est géré par les **Expo Application Services (EAS)**, un système de CI/CD (Intégration et Livraison Continues) dans le cloud.

### A. Mécanisme de Build (Compilation du Code Source)

| Mécanisme | Rôle | Description |
|-----------|------|-------------|
| **EAS Build** | **Compilation et Transpilation** | Transforme le code source (JavaScript, TypeScript, natif) en fichiers binaires de distribution (APK/AAB pour Android, IPA pour iOS) dans un environnement cloud. |
| **Expo Router** | **Routage et Bundling** | Le routeur de l'application est compilé par le bundler Metro, qui inclut les configurations Babel (ex: NativeWind, Reanimated) définies dans `babel.config.js` et `metro.config.js`. |
| **EAS Secrets** | **Injection des Configurations** | Les clés sensibles de Firebase sont stockées de manière sécurisée sur le cloud Expo et sont injectées dans le bundle de l'application au moment de la compilation. |

### B. Distribution

| Profil de Distribution | Outil de Distribution | Cible | Objectif |
|------------------------|-----------------------|-------|----------|
| **Preview** | **Distribution Interne** | Testeurs internes ou utilisateurs via Expo Go. | Validation rapide des fonctionnalités avant une diffusion publique. |
| **Production** | **EAS Submit** | Google Play Store et Apple App Store. | Soumission des fichiers binaires (AAB/IPA) aux plateformes pour validation et publication publiques. |

---

## 11.3 Configurations

Les configurations critiques garantissant le succès du déploiement sont gérées en dehors du code source visible :

### 1. Gestion des Secrets (EAS Secrets)

* **Principe :** Toutes les variables de configuration Firebase (API Key, Project ID, etc.) sont stockées de manière sécurisée sur [Expo.dev](http://expo.dev) et non dans le dépôt Git.
* **Accès :** Le préfixe `EXPO_PUBLIC_` dans le code source permet au bundler d'Expo de remplacer ces références par les valeurs réelles au moment du build.

### 2. Alignement des Dépendances

* **Principe :** Le fichier `package-lock.json` est crucial pour le build EAS. Il doit être maintenu propre et ne pas contenir de conflits de versions non résolus (e.g., les incohérences entre les versions de React et `react-test-renderer` que nous avons identifiées).
* **Mécanisme :** Le fichier `.npmrc` avec l'option `legacy-peer-deps=true` est utilisé pour minimiser les blocages lors de l'installation des dépendances dans l'environnement EAS.

### 3. Identité d'Application (Firebase)

* **Principe :** Pour utiliser les services d'authentification sur Android, l'empreinte de signature de l'application (SHA-1) fournie par les EAS Credentials doit être enregistrée dans les paramètres du projet Firebase.
* **Conséquence :** Si l'empreinte est manquante ou incorrecte, les tentatives de connexion échoueront silencieusement sur les applications compilées (APK/AAB).


---
[source](https://docs.expo.dev/build/setup/)