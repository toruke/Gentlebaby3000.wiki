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