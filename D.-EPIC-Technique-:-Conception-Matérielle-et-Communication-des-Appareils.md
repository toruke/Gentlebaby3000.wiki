
## **Objectif** 
Concevoir et développer le réseau de communication fiable et sécurisé entre les trois entités matérielles (Babyphone Émetteur, Babyphone Récepteur, Smartphones).

## Sous-Tâches Techniques 

### **1. Architecture Réseau et Protocoles**
- **Choix de la topologie** (star, mesh, etc.)
- **Sélection des protocoles** (Wi-Fi, Bluetooth, protocole maison)
- **Définition des formats de données** (JSON, Protobuf, etc.)
- **Plan d'adressage** des appareils

### **2. Conception du Babyphone Émetteur (Chambre bébé)**
- **Capteurs** : **Microphone Grove Analogique** (lecture sur GP26/ADC0).
- **Traitement audio** : Acquisition du signal ADC à **8 kHz**. (Le traitement avancé comme la détection de pleurs ou la réduction de bruit n'est pas implémenté).
- **Module de communication** : **Wi-Fi** (Pico W), utilisant le protocole **UDP** pour le streaming audio temps réel.
- **Alimentation** et autonomie : Alimentation standard 5V (USB). Optimisation par **désactivation du mode économie d'énergie Wi-Fi** (`WiFi.noLowPowerMode()`) pour garantir la stabilité et réduire les interférences.
- **Boîtier** et aspects physiques : Utilisation de câbles jumpers pour connecter le microphone au Pico W (hors Grove Shield).

### **3. Conception du Babyphone Récepteur (Parent)**
- **Module de communication** avec l'émetteur : **Wi-Fi** (Pico W), réception de flux **UDP** sur une adresse IP statique connue.
- **Interface utilisateur minimale** : **Haut-parleur 8Ω** alimenté par l'**Amplificateur PAM8406**. Sortie audio PWM sur GP16 (librairie PWMAudio).
- **Synchronisation** avec le flux : Mise en place d'une architecture de **Tampon Circulaire (Ring Buffer)** de 4096 échantillons pour fluidifier la lecture. Utilisation d'un **Callback** pour garantir la lecture audio ininterrompue.
- **Gestion de la connectivité** : 
    - L'amplificateur PAM8406 est alimenté par la broche **VBUS (5V)** du Pico W (connexion critique).
    - Traitement du signal : implémentation d'un filtre HPF et d'un **silence forcé (valeur 0)** en cas de manque de données dans le buffer pour éliminer le bruit de "clic" ou de "tic".

### **4. Communication Temps Réel**
- **Synchronisation état** (qui est en garde)
- **Streaming audio** sécurisé
- **Système de notifications** push
- **Gestion de la latence** (< 1-2 secondes)

### **5. Sécurité des Communications**
- **Chiffrement** bout-en-bout
- **Authentification** des appareils
- **Protection** contre les intrusions
- **Mise à jour** sécurisée du firmware


## Taches Techniques

### **TT-401 - Architecture réseau et protocoles de communication**
**Informations générales**
- **Code unique :** 401
- **Titre :** Définition de l'architecture réseau et des protocoles de communication
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée (Fondation technique)

**Description**
En tant qu'architecte technique, je veux définir l'architecture réseau et les protocoles de communication afin d'assurer une communication fiable et sécurisée entre tous les composants du système.

**Critères d'acceptation**
- **Scénario topologie** : Étant donné les 3 Raspberry Pico W, lorsque l'architecture est définie, alors elle suit une topologie en étoile avec le babyphone récepteur comme centre
- **Scénario protocoles** : Étant donné les besoins de communication, lorsque les protocoles sont sélectionnés, alors le Wi-Fi est utilisé pour la connectivité principale et un protocole maison en UDP pour la latence critique
- **Scénario formats données** : Étant donné les contraintes matérielles, lorsque les formats sont définis, alors JSON léger est utilisé pour les commandes et Protobuf pour le streaming audio

**Analyse technique**
- Analyse des débits nécessaires pour l'audio (8-16 kHz échantillonnage)
- Tests de portée Wi-Fi en environnement domestique
- Benchmark des protocoles sur Raspberry Pico W
- Plan d'adressage IP fixe ou DHCP avec réservation

**Décomposition en sous-tâches**
1. Documentation architecture réseau complète
2. Implémentation protocole maison sur UDP
3. Configuration réseau des Pico W (IP fixes)
4. Tests de communication inter-appareils
5. Validation des débits et latences

**Estimation de la complexité :** 13 points

---

### **US-TT-402 - Intégration Matérielle et Capture Audio (Émetteur)**
**Informations générales**
- **Code unique :** 402
- **Titre :** Intégration du Microphone Analogique et Driver ADC
- **Epic associé :** Acquisition des Données et Traitement I/O
- **Valeur pour le client :** Élevée (Fondation de la détection sonore)

**Description**
En tant qu'ingénieur matériel, je dois réaliser le montage physique du **Microphone Grove** sur le Pico W et développer le code de lecture analogique (ADC) pour transformer les ondes sonores physiques en données numériques exploitables, assurant une sensibilité suffisante pour capter les pleurs.

**Critères d'acceptation**
- **Scénario "Montage Physique"** : Le microphone est solidement connecté et reçoit une tension de 3.3V stable, sans court-circuit.
- **Scénario "Acquisition Signal"** : La broche GP26 lit des valeurs cohérentes (centrées autour de ~2048 au silence) et réagit aux variations de pression acoustique.
- **Scénario "Stabilité d'échantillonnage"** : Le code capture le signal strictement à 8 kHz pour éviter la déformation de la voix (effet robot/grave/aigu).

**Analyse technique & Câblage requis**
- **Schéma de câblage (Hardware) :**
  - **Signal Audio** : Connecter la sortie du Micro (Fil Jaune/Blanc) -> **Broche GP26 (ADC0)** du Pico W.
  - **Alimentation** : Connecter VCC Micro -> **3V3 OUT** (Broche 36) du Pico W.
  - **Masse** : Connecter GND Micro -> **GND** (Broche 38) du Pico W.
- **Logiciel :** Utilisation de `adc_gpio_init(26)` et `adc_select_input(0)`.
- **Traitement :** Lecture brute 12-bits (0-4095).

**Décomposition en sous-tâches**
1. Réalisation du câblage physique (jumper wires) selon le schéma GP26/3V3/GND.
2. Écriture du script d'initialisation ADC sur GP26.
3. Calibrage de la boucle de temps (`delayMicroseconds`) pour obtenir précisemment 125µs entre chaque lecture (8 kHz).
4. Validation visuelle des valeurs lues via le moniteur série (Plotter).

**Estimation de la complexité :** 5 points
---

### **US-TT-403 - Intégration Matérielle et Sortie Amplifiée (Récepteur)**
**Informations générales**
- **Code unique :** 403
- **Titre :** Intégration de l'Amplificateur PAM8406 et Driver Audio PWM
- **Epic associé :** Acquisition des Données et Traitement I/O
- **Valeur pour le client :** Critique (Qualité physique du son)

**Description**
En tant qu'ingénieur matériel, je dois câbler le circuit d'amplification de puissance (PAM8406) et le haut-parleur, en m'assurant que l'alimentation est suffisante (5V) pour éviter les grésillements, et implémenter le driver PWM avec gestion de tampon pour une sortie fluide.

**Critères d'acceptation**
- **Scénario "Puissance Électrique"** : L'amplificateur est alimenté en 5V via VBUS (et non 3.3V) pour garantir un volume sonore audible sans effondrement de tension.
- **Scénario "Sortie PWM"** : Le signal audio est généré proprement sur la broche GP16 sans interférence avec le Wi-Fi.
- **Scénario "Gestion du Silence"** : En l'absence de données dans le tampon, le système force la valeur PWM à 0 (silence) pour éviter le "TIC" électrique assourdissant.

**Analyse technique & Câblage requis**
- **Schéma de câblage critique (Hardware) :**
  - **Alimentation de Puissance** : Connecter **VBUS (Pin 40, 5V)** -> **VCC** de l'ampli PAM8406 (CRITIQUE pour le volume).
  - **Signal Audio** : Connecter **GP16 (via D16)** -> **L_IN** de l'ampli.
  - **Masses** : Relier les GND signal et alimentation.
  - **Sortie** : Connecter Haut-Parleur -> Bornes **LOUT+ / LOUT-**.
- **Logiciel :** Bibliothèque `PWMAudio.h`, fréquence 8 kHz.
- **Architecture :** Implémentation logicielle d'un **Ring Buffer** (Tampon Circulaire) pour découpler la réception réseau de la lecture physique.

**Décomposition en sous-tâches**
1. Soudure/Branchement de l'alimentation 5V (VBUS) vers l'amplificateur.
2. Connexion du signal PWM sur GP16 et du haut-parleur.
3. Développement de la fonction de rappel (Callback) audio pour alimenter le PWM.
4. Implémentation de la logique de "Silence Forcé" (écrire 0 quand buffer vide).

**Estimation de la complexité :** 8 points

---

### **US-TT-404 - Architecture de Communication Temps Réel (Wi-Fi/UDP)**
**Informations générales**
- **Code unique :** 404
- **Titre :** Implémentation du protocole de transport UDP basse latence
- **Epic associé :** Transport et Synchronisation de la Communication
- **Valeur pour le client :** Élevée (Instantanéité)

**Description**
En tant qu'ingénieur réseau, je dois établir le pont sans-fil entre les deux Pico W en utilisant le protocole UDP pour minimiser la latence, et configurer la gestion d'énergie du chipset Wi-Fi pour éviter les micro-coupures qui dégradent le son.

**Critères d'acceptation**
- **Scénario "Connexion Physique"** : Les modules Wi-Fi CYW43439 des Pico W s'initialisent correctement et maintiennent la liaison.
- **Scénario "Stabilité Électromagnétique"** : Le mode économie d'énergie est désactivé (`noLowPowerMode`) pour empêcher les pics de courant qui créent du bruit dans l'audio.
- **Scénario "Transport"** : Les paquets audio (chunks de 256 échantillons) transitent de l'émetteur au récepteur en moins de 200ms.

**Analyse technique & Configuration**
- **Matériel :** Puce Wi-Fi embarquée (Infineon CYW43439).
- **Configuration Réseau :**
  - Protocole : **UDP** (Pas de handshake TCP pour gagner du temps).
  - Adressage : IP Statique définie côté Émetteur pour viser le Récepteur.
- **Optimisation Matérielle :** Appel obligatoire à `WiFi.noLowPowerMode()` dans le `setup()` pour garder la radio active en permanence (évite le "hachage" du son).

**Décomposition en sous-tâches**
1. Configuration des identifiants SSID/Password et IP cible.
2. Implémentation de la désactivation du mode Low Power.
3. Développement de la segmentation des paquets (Sender) et recomposition (Receiver).
4. Tests de portée et de latence réseau.

**Estimation de la complexité :** 13 points

---

### **TT-405 - Sécurisation des communications**
**Informations générales**
- **Code unique :** 405
- **Titre :** Implémentation de la sécurité bout-à-bout
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée

**Description**
En tant qu'ingénieur sécurité, je veux sécuriser toutes les communications afin de protéger la vie privée et prévenir les intrusions.

**Critères d'acceptation**
- **Scénario chiffrement** : Étant donné un flux audio, lorsqu'il est transmis, alors il est chiffré avec AES-128
- **Scénario authentification** : Étant donné un nouvel appareil, lorsqu'il tente de se connecter, alors il doit fournir un certificat valide
- **Scénario protection** : Étant donné une tentative d'intrusion, lorsque détectée, alors l'appareil se déconnecte automatiquement

**Analyse technique**
- Implémentation chiffrement AES sur Pico W
- Gestion des certificats X.509
- Mécanisme de jumelage sécurisé
- Détection d'anomalies réseau

**Décomposition en sous-tâches**
1. Implémentation chiffrement AES pour audio
2. Système d'authentification par certificats
3. Protocole de jumelage sécurisé
4. Détection et prévention d'intrusions
5. Tests de pénétration et audit sécurité

**Estimation de la complexité :** 13 points

---

### **TT-406 - Synchronisation avec application smartphone**
**Informations générales**
- **Code unique :** 406
- **Titre :** Intégration de la communication avec l'application mobile
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Moyenne

**Description**
En tant qu'ingénieur integration, je veux connecter les babyphones à l'application smartphone afin d'étendre les fonctionnalités vers les devices mobiles.

**Critères d'acceptation**
- **Scénario statut synchronisé** : Étant donné un changement sur le babyphone, lorsque l'application est ouverte, alors le statut est synchronisé en temps réel
- **Scénario notifications push** : Étant donné une alerte sur le babyphone, lorsque l'application est fermée, alors une notification push est envoyée
- **Scénario contrôle distant** : Étant donné l'application mobile, lorsque j'actionne un contrôle, alors le babyphone exécute la commande en < 2 secondes

**Analyse technique**
- API REST entre Pico W et backend
- WebSockets pour communication temps réel
- Intégration services push (Firebase/APNS)
- Sérialisation données binaire/efficace

**Décomposition en sous-tâches**
1. Développement API REST sur Pico W
2. Implémentation WebSockets pour temps réel
3. Intégration services notifications push
4. Sérialisation efficace des données
5. Tests d'intégration complets

**Estimation de la complexité :** 8 points

---

### **TT-407 - Gestion de l'alimentation et autonomie**
**Informations générales**
- **Code unique :** US-407
- **Titre :** Optimisation de la consommation électrique
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Moyenne

**Description**
En tant qu'ingénieur puissance, je veux optimiser la gestion de l'alimentation afin de maximiser l'autonomie des appareils mobiles.

**Critères d'acceptation**
- **Scénario veille** : Étant donné aucune activité, lorsque le mode veille est activé, alors la consommation descend en dessous de 50mA
- **Scénario autonomie** : Étant donné une batterie 2000mAh, lorsque utilisée normalement, alors l'autonomie est d'au moins 8 heures
- **Scénario recharge** : Étant donné l'appareil branché, lorsque la batterie est faible, alors le système passe en mode charge rapide

**Analyse technique**
- Mesures de consommation par composant
- Algorithmes de sleep mode profond
- Gestion intelligente batterie LiPo
- Circuit chargeur intégré

**Décomposition en sous-tâches**
1. Analyse consommation détaillée
2. Implémentation modes veille optimisés
3. Circuit gestion batterie et charge
4. Monitoring état de charge
5. Tests d'autonomie en conditions réelles

**Estimation de la complexité :** 5 points

---

### **TT-408 - Conception des boîtiers et assemblage**
**Informations générales**
- **Code unique :** 408
- **Titre :** Réalisation des enceintes physiques et assemblage final
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Moyenne

**Description**
En tant que designer industriel, je veux concevoir et réaliser les boîtiers physiques afin de protéger l'électronique et offrir une expérience utilisateur optimale.

**Critères d'acceptation**
- **Scénario robustesse** : Étant donné le boîtier fermé, lorsqu'il tombe de 1m, alors les composants internes restent intacts
- **Scénario ergonomie** : Étant donné l'utilisateur, lorsque il manipule l'appareil, alors tous les contrôles sont accessibles intuitivement
- **Scénario dissipation** : Étant donné le système en fonctionnement, lorsqu'il chauffe, alors la température reste en dessous de 45°C

**Analyse technique**
- Modélisation 3D avec contraintes mécaniques
- Sélection matériaux (ABS, PLA)
- Optimisation dissipation thermique
- Tests de résistance et durabilité

**Décomposition en sous-tâches**
1. Conception 3D des boîtiers
2. Impression/prototypage physique
3. Intégration composants électroniques
4. Tests de résistance et thermiques
5. Validation ergonomie utilisateur

**Estimation de la complexité :** 5 points

---

### US-TT-409 - Enregistrement Automatique et Sécurisé (VAD/TCP)

#### Informations générales**

| Champ | Valeur |
|-------|--------|
| **Code unique** | US-TT-409 |
| **Titre** | Implémentation de la Détection d'Activité Vocale (VAD) et Enregistrement WAV via TCP |
| **Epic associé** | Acquisition des Données et Traitement I/O / Communication |
| **Valeur pour le client** | Critique (Preuve audio des événements) |

#### Description

En tant que parent, je souhaite que le babyphone **Émetteur** commence automatiquement à enregistrer l'audio dans un fichier WAV sur mon PC (via TCP) dès qu'il détecte un bruit fort et qu'il arrête l'enregistrement lorsque le silence est revenu, afin d'avoir une preuve des événements importants sans devoir surveiller en permanence.

#### Critères d'acceptation (Définition of Done)

Idéalement sous forme de scénarios :

**Scénario "Démarrage Automatique (VAD)" :** Quand le niveau sonore (RMS) dépasse le `NOISE_THRESHOLD_RMS`, l'Émetteur établit une connexion TCP vers le PC cible (`fileReceiverIp:5000`) et commence à envoyer le flux audio.

**Scénario "Format Fichier" :** Le PC reçoit un flux de données qui, une fois la connexion terminée, peut être sauvegardé sous la forme d'un fichier `.wav` standard et lisible.

**Scénario "Arrêt Sécurisé (Minuteur/Seuil Bas)" :** Après avoir enregistré pendant au moins `MIN_RECORDING_DURATION_MS`, l'enregistrement s'arrête si le niveau sonore descend en dessous du `QUIET_THRESHOLD_RMS`. La connexion TCP est fermée après l'envoi de l'en-tête WAV final.

**Scénario "Protection Anti-Pic (Seuil Haut)" :** Si le niveau sonore dépasse le `MAX_NOISE_THRESHOLD` (indiquant un artefact ou une saturation), l'enregistrement en cours est immédiatement coupé, la connexion TCP est fermée, et aucun en-tête de fin corrompu n'est envoyé.

#### Analyse technique

**Algorithmique :** Implémentation du calcul Root Mean Square (RMS) sur le tampon `audioBuffer` pour quantifier le volume.

**Réalisation :** Utilisation de `WiFiClient` pour la connexion TCP. La connexion doit être gérée de manière non bloquante, parallèle à la diffusion UDP.

**Format de fichier :** Implémentation de la structure `WavHeader` pour créer l'en-tête de 44 octets. Nécessité d'envoyer l'en-tête initial, puis le corps des données, et enfin le remplacement de l'en-tête initial par l'en-tête final (taille corrigée) par le PC hôte.

**Dépendance PC :** Le bon fonctionnement dépend de l'exécution d'un script serveur Python sur l'ordinateur cible pour écouter le port 5000 et reconstruire le fichier.

#### Décomposition en sous-tâches

1. Intégration des librairies `WiFiClient` et des constantes réseau TCP (`fileReceiverIp`, `fileReceiverPort`).
2. Développement de la fonction `calculateRMS` et définition initiale des trois seuils (Quiet, Noise, Max).
3. Implémentation des fonctions de gestion de l'en-tête WAV (`WavHeader`, `writeWavHeader`, `createFinalWavHeader`).
4. Modification de la `loop()` pour gérer l'état `isRecording`, y compris la tentative de `tcpClient.connect()`.
5. Implémentation de la logique de clôture : envoi de l'en-tête final, `tcpClient.stop()`, et gestion de la condition d'arrêt par `MAX_NOISE_THRESHOLD`.
6. Ajout de la sortie série formatée (`Serial.print(rms, QUIET_THRESHOLD, ...)`) pour la calibration via le Traceur Série.
7. Rédaction et test du script serveur Python pour le PC hôte.

#### Pendant Sprint Planning

#### Estimation de la complexité : 8 points 