# ET01 - Infrastructure - 

## **TT-501 : Base de donnée**

---

## **TT-502 : Configuration du Linter ESLint**

### **Description**
Configuration et mise en place d'ESLint avec les règles de bonnes pratiques pour le projet React Native/Expo, incluant l'intégration avec Husky pour les pre-commit hooks.

### **Sous-tâches**

#### **1. Installation des dépendances ESLint** 
- Installer les packages ESLint de base
- Installer les plugins React et React Native
- Installer la configuration Expo
- Installer le support TypeScript

#### **2. Configuration ESLint** 
- Créer le fichier `eslint.config.js` à la racine
- Configurer les règles JavaScript de base
- Configurer les règles React/JSX spécifiques
- Configurer les règles React Hooks
- Ajouter le support TypeScript conditionnel
- Définir les règles de style de code (indentation, guillemets, etc.)
- Configurer l'ignorance des fichiers build/node_modules

#### **3. Règles personnalisées** 
- Définir les règles de bonnes pratiques générales
  - éviter les console.log dans le code
  - éviter les variables non utilisés
  - privilégié les constantes
- Configurer les règles React spécifiques
  - `react/jsx-key: error`
  - `react/prop-types: off`
  - `react/react-in-jsx-scope: off`
- Ajouter les règles de style
  - utilise les simple quotes 
  - l'indentation est a 2
  - ne pas oublié les virgule a la fin 

#### **4. Intégration Husky** 
- Installer Husky et lint-staged
- Initialiser Husky


**Estimation de la complexité : 5 points**

---

## **TT-503 : Implémentation de la structure du projet**

### **Description**
Mise en place de l'architecture du projet avec séparation claire entre routing (app/), logique métier (src/), et configuration.

### **Sous-tâches**

#### **1. Création de la structure de dossiers** 
- Créer l'arborescence de base
  ```
  app/
  src/
    components/
    screens/ 
    hooks/
    models/
    services/
    utils/
  config/
  ```
- Vérifier les permissions et accès
- S'assurer que la structure est compatible avec Git

#### **2. Configuration du routing (app/)** 
- Créer le layout racine `app/_layout.tsx`
- Créer la page d'accueil `app/index.tsx`
- Configurer la navigation entre les routes
- Tester le routing avec Expo Router

#### **3. Organisation des composants (src/components/)** 
- Créer la structure des composants communs
  ```
  src/components/common/
    Button.tsx
    Input.tsx  
    LoadingSpinner.tsx
  ```
- Implémenter les composants de base avec TypeScript
- Configurer les exports dans `src/components/index.ts`
- Tester l'import des composants

#### **4. Structure des écrans (src/screens/)**
- Créer les dossiers par fonctionnalité
  ```
  src/screens/child/
    ChildProfileScreen.tsx
  src/screens/auth/
    LoginScreen.tsx
  ```
- Implémenter la structure de base des écrans
- Configurer les liens entre routes et écrans
- Tester l'affichage des écrans

#### **5. Modèles TypeScript (src/models/)**
- Créer les types de base
  ```typescript
  // src/models/child.ts
  export type Child = {
    childId: string;
    firstName: string;
    // ...
  };
  ```
- Configurer l'export centralisé dans `src/models/index.ts`
- Vérifier l'import des types dans les composants

#### **6. Services et logique métier (src/services/)**
- Créer la structure des services
  ```
  src/services/firebase/
    authService.ts
    childService.ts
  ```
- Implémenter les fonctions de base des services
- Configurer l'initialisation Firebase dans `config/firebaseConfig.ts`
- Tester les appels aux services

#### **7. Hooks personnalisés (src/hooks/)** 
- Créer les hooks de base
  ```typescript
  // src/hooks/useChild.ts
  export const useChild = () => {
    // logique hook
  };
  ```
-  Implémenter la gestion d'état dans les hooks
-  Tester l'utilisation des hooks dans les écrans

#### **8. Utilitaires (src/utils/)**
-  Créer les fonctions utilitaires
  ```
  src/utils/
    validators.ts
    formatters.ts
    constants.ts
  ```
- Implémenter les helpers réutilisables
- Tester les fonctions utilitaires

#### **9. Configuration (config/)**
-  Déplacer la configuration Firebase existante
-  Configurer les variables d'environnement
-  Vérifier le chargement de la configuration

**Estimation de la compléxité : 3 points**

