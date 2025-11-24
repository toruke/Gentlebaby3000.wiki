# 6. Technologies

- Liste des technologies utilisées
- Intérêt, justification du choix
- Comparaison avec alternatives (tableaux possibles)


## 📱 Frontend

### Framework Principal : React Native

#### 🎯 Justification du choix

React Native a été sélectionné pour ses avantages décisifs dans le contexte d'une application de babyphone :

- ✅ **Performance** : Suffisante pour streaming audio/vidéo en temps réel
- ✅ **Accès natif** : Intégration complète avec caméra, micro, notifications push et background tasks
- ✅ **Rapidité** : Time-to-market important pour un MVP
- ✅ **Écosystème** : Nombreuses librairies spécialisées (WebRTC, audio processing)
- ✅ **Coût** : Une seule codebase pour iOS et Android

#### 📊 Comparaison appliquée au Babyphone

|Besoin|React Native|Natif|Flutter|
|---|---|---|---|
|**Streaming vidéo**|⭐⭐⭐⭐|⭐⭐⭐⭐⭐|⭐⭐⭐⭐|
|**Background audio**|⭐⭐⭐⭐|⭐⭐⭐⭐⭐|⭐⭐⭐⭐|
|**Notifications**|⭐⭐⭐⭐⭐|⭐⭐⭐⭐⭐|⭐⭐⭐⭐|
|**Temps de dev**|⭐⭐⭐⭐|⭐⭐|⭐⭐⭐⭐|
|**Expertise team**|⭐⭐⭐⭐⭐|⭐⭐⭐|⭐⭐⭐|

**Verdict : React Native + NativeWind = Solution optimale** 🚀

### Styling : Tailwind CSS avec NativeWind

#### 🎨 Framework CSS

- **Tailwind CSS** : Framework CSS utility-first
- **NativeWind** : Adaptation de Tailwind pour React Native

#### 📊 Comparaison des solutions de styling

|Critère|NativeWind|Styled Components|StyleSheet natif|
|---|---|---|---|
|**Vitesse dev**|⭐⭐⭐⭐⭐|⭐⭐⭐|⭐⭐|
|**Mode sombre**|⭐⭐⭐⭐⭐ (natif)|⭐⭐⭐ (manuel)|⭐⭐ (complexe)|
|**Responsive**|⭐⭐⭐⭐⭐|⭐⭐⭐|⭐⭐|
|**Performance**|⭐⭐⭐⭐⭐|⭐⭐⭐⭐|⭐⭐⭐⭐⭐|
|**Maintenance**|⭐⭐⭐⭐⭐|⭐⭐⭐|⭐⭐|

#### ✨ Avantages de NativeWind pour le projet

- **Mode sombre natif** : Essentiel pour consultation nocturne
- **Développement rapide** : Prototypage et itérations accélérés
- **Responsive design** : Adaptation tablette/smartphone automatique
- **États conditionnels** : Gestion visuelle des alertes (vert/orange/rouge)
- **Performance optimale** : Compilation en styles natifs React Native

### Backend :

Pour l'API, plusieurs choix se présentent devant nous. Vu notre expérience en JavaScript, nous allons nous tourner vers 💥 **Express.js** 💥 qui sera une bonne solution pour atteindre la base de données de manière relativement rapide.

### Base de donnée : 

Pour la base de données, on a choisi 💥 **Firebase** 💥 qui est une très bonne solution pour développer rapidement une application avec les données en temps réel.  Cela permet également de gérer facilement l'inscription et la connexion des différents utilisateurs.
Comme c'est une base de donnée NoSQL, si les requêtes sont complexes, on pourrait utiliser PostgreSQL, qui nous permettrait de combler les éventuels lacunes de Firebase. Express.js servirait alors de pont entre les 2.

:construction:TODO:construction: : revérifier les technologies choisi

[ressource](https://archive.ph/rRy6y)

---

## Choix des technologies de Test

Dans notre projet React Native avec Expo et Firebase, on doit mettre en place des tests unitaires, d’intégration et end-to-end. Pour chacun, nous avons sélectionné les outils les plus adaptés.

### 1. Tests unitaires — : Jest

Nous avons choisi Jest pour les tests unitaires. C’est la solution la plus adaptée pour un projet React Native, spécialement lorsqu’il utilise Expo et TypeScript.

**Avantages : **
- Intégré nativement dans l’écosystème React Native  
- Support officiel d’Expo  
- Rapide et fiable  
- Fonctionne parfaitement pour tester des hooks, des fonctions pures et la logique Firebase  

**Alternatives étudiées**

| Outil | Avantages | Limites |
|-------|-----------|---------|
| **Vitest** | Très rapide, syntaxe moderne | Pas encore complètement mature pour React Native |
| **Mocha + Chai** | Grande flexibilité | Intégration complexe et configuration lourde |

### 2. Tests d’intégration — Choix : React Native Testing Library

Pour les tests d’intégration, nous avons retenu React Native Testing Library (RNTL).

**Avantages: **
- Permet de tester l’interface comme un véritable utilisateur  
- Compatible 100 % avec React Native  
- S’intègre parfaitement avec Jest  
- Permet de mocker Firebase (Auth, Firestore) facilement  

**Limites**
- Ne s’exécute pas sur un appareil réel  
- Ne couvre pas les comportements natifs avancés

**Alternatives étudiées**

| Outil | Avantages | Limites |
|-------|-----------|---------|
| **Enzyme** | Ancien standard React | Plus maintenu et incompatible avec React Native moderne |

### 3. Tests End-to-End — Choix : Maestro

Pour les tests end-to-end, nous avons choisi Maestro.

**Avantages : **
- Compatible avec Expo Go (pas besoin de build natif)  
- Installation simple, particulièrement sous Windows  
- Scénarios en YAML, faciles à lire et maintenir  
- Idéal pour tester des parcours utilisateurs complets sur un émulateur Android ou iOS

**Limites**
- Moins précis que Detox pour les interactions complexes  
- Ne synchronise pas automatiquement les actions avec le thread UI  
- Peut nécessiter des attentes explicites dans certains cas

**Alternatives étudiées**

| Outil | Avantages | Limites |
|-------|-----------|---------|
| **Detox** | Très puissant et synchronisé avec le thread UI ; idéal pour les apps natives | Ne fonctionne pas avec Expo Go ; nécessite un Dev Build ou Bare Workflow ; configuration complexe |

[ressource](https://reactnative.dev/docs/testing-overview)
