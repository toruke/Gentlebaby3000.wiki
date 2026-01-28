#Je 6. Technologies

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

**Avantages :**
- Intégré nativement dans l’écosystème React Native  
- Support officiel d’Expo  
- Rapide et fiable  
- Fonctionne parfaitement pour tester des hooks, des fonctions pures et la logique Firebase  

**Alternatives étudiées**

| Outil | Avantages | Limites |
|-------|-----------|--------- |
| **Vitest** | Très rapide, syntaxe moderne | Pas encore complètement mature pour React Native |
| **Mocha + Chai** | Grande flexibilité | Intégration complexe et configuration lourde |

### 2. Tests d’intégration — Choix : React Native Testing Library

Pour les tests d’intégration, nous avons retenu React Native Testing Library (RNTL).

**Avantages:**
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

**Avantages :**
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

---
## Choix Électronique 

### Justification des Choix Technologiques pour le Babyphone

#### 1. Microcontrôleur et Connectivité : Raspberry Pi Pico W

| Technologie Utilisée | Intérêt/Rôle | Justification du Choix | Alternatives Envisageables |
|----------------------|--------------|------------------------|----------------------------|
| **3 x Raspberry Pi Pico W** | Cerveau du système (RP2040, Dual-Core) + Connectivité Wi-Fi (Puce CYW43439). | **Contrainte Budgétaire et Performance** : Offre un excellent rapport performance/prix. Le double cœur est avantageux pour notre application (un cœur pour le Wi-Fi, l'autre pour l'ADC/PWM). L'intégration Wi-Fi native répond au besoin de communication réseau sans fil. | **ESP32 DevKit** : Moins cher, souvent plus puissant pour le Wi-Fi et meilleure prise en charge native de l'I2S pour l'audio. **Critique** : Le support Arduino (libraries) peut être moins uniforme que le support RP2040. |
| **Bibliothèques WiFi/UDP** | Transport des données audio. | **Contrainte de Latence** : Le protocole UDP a été choisi pour sa faible latence, essentielle pour le streaming temps réel, au détriment de la fiabilité (paquets perdus). Le Tampon Circulaire (voir US-TT-404) a été implémenté pour gérer cette perte et stabiliser le flux. | **MQTT / TCP** : Trop lents (latence plus élevée) pour le streaming audio en temps réel, mais assureraient la livraison garantie des paquets. |

#### 2. Acquisition Audio : Microphone Grove Analogique

| Technologie Utilisée | Intérêt/Rôle | Justification du Choix | Alternatives Envisageables |
|----------------------|--------------|------------------------|----------------------------|
| **Grove Analog Microphone** | Capture la pression acoustique et la convertit en signal de tension variable (sortie analogique). | **Simplicité et Coût** : Solution "plug and play" nécessitant uniquement une connexion à une broche ADC (GP26). Évite la complexité de l'implémentation de bus numériques. | **Microphone I2S (Numérique)** : Offrirait une qualité audio supérieure (moins de bruit, résolution de 16/24 bits). **Critique** : Plus cher, nécessite plus de broches (I2S, BCLK, LRCLK) et un driver logiciel complexe (initialement prévu, mais abandonné pour simplifier le projet). |
| **Entrée GP26 (ADC 12 bits)** | Convertisseur Analogique-Numérique. | **Accessibilité** : Utilisation du hardware intégré au RP2040. | **Convertisseur Externe 16 bits** : Augmenterait la résolution du son capturé. **Critique** : Nécessiterait un composant supplémentaire et un bus de communication (SPI/I2C), augmentant le coût et la complexité du câblage. |

#### 3. Restitution Audio et Puissance : PAM8406 Amplificateur

| Technologie Utilisée | Intérêt/Rôle | Justification du Choix | Alternatives Envisageables |
|----------------------|--------------|------------------------|----------------------------|
| **PAM8406 Digital Amplifier** | Augmente la puissance du signal audio PWM (Sortie GP16) pour alimenter le haut-parleur. | **Performance / Compacité / Coût** : Petit module, très faible coût, et haute efficacité (Classe D). Il fournit la puissance nécessaire au haut-parleur 5W. | **Amplificateur LM386 (Analogique)** : Solution très bon marché. **Critique** : Offre une puissance de sortie et une qualité sonore bien inférieures (distorsion) pour un babyphone. |
| **Alimentation VBUS (5V)** | Source d'énergie pour l'amplificateur. | **CRITIQUE MAJEURE** : Le PAM8406 est inefficace à 3.3V. Le choix d'utiliser VBUS 5V (directement du port USB) est une solution d'ingénierie critique pour garantir un volume suffisant et éliminer les bruits de sous-alimentation/surcharge du régulateur 3.3V. | **Alimentation Externe 5V dédiée** : Offrirait une alimentation plus propre. **Critique** : Augmenterait le coût et le nombre de prises ou de batteries nécessaires. |
| **Sortie Audio PWM (GP16)** | Simulation d'un signal analogique continu à partir de données numériques. | **Simplicité du RP2040** : Utilisation des fonctions de génération PWM intégrées au microcontrôleur. | **DAC (Digital-to-Analog Converter) Externe** : Offrirait une meilleure qualité audio et un bruit de fond plus faible que le PWM. **Critique** : Coût et complexité de l'interface (I2C ou I2S). |

#### 4. Interface et Accessoires

| Technologie Utilisée | Intérêt/Rôle | Justification du Choix | Alternatives Envisageables |
|----------------------|--------------|------------------------|----------------------------|
| **Grove Shield & Câbles** | Interface physique pour les périphériques. | **Rapidité de Prototypage** : Le Grove Shield a été utilisé pour simplifier la connexion des périphériques, bien que les câbles jumper classiques aient dû être utilisés pour le Pico W de l'Émetteur pour des raisons budgétaires (un seul Shield). | **Jumper Wires Simples (Tout Jumper)** : Moins cher, mais augmente le risque d'erreurs de câblage, rendant la phase de débogage (identification du problème de 5V) plus difficile. |
| **Haut-Parleur 5W 8Ω** | Transducteur de sortie. | **Standard / Adéquation de Puissance** : Correspond à la puissance de sortie maximale du PAM8406. Le choix d'une impédance de 8Ω est standard et permet d'éviter la surcharge de l'amplificateur. | **Haut-Parleur de plus faible puissance** : Moins audible. |

### Schéma électronique : 
[Liens vers le schéma électronique et son câblage ](https://github.com/toruke/Gentlebaby3000/wiki/H.-Architecture---Sch%C3%A9mas#architecture-electronique)

--- 
[Ressource](https://reactnative.dev/docs/testing-overview)
