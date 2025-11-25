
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

### **US-402 - Conception et implémentation du module Émetteur**
**Informations générales**
- **Code unique :** US-402
- **Titre :** Conception et implémentation du module Émetteur (Capture & Stream)
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée

**Description**
En tant qu'ingénieur système, je souhaite concevoir et coder le babyphone émetteur avec le Raspberry Pi Pico W et le Microphone Grove Analogique pour capter l'audio de la chambre de bébé et le diffuser en temps réel sur le réseau Wi-Fi via UDP.

**Critères d'acceptation**
- **Scénario Connexion Réseau** : Étant donné le Pico W alimenté, lorsque la séquence de démarrage est lancée, alors l'appareil se connecte au réseau Wi-Fi, avec **désactivation explicite du mode économie d'énergie** (`WiFi.noLowPowerMode()`) pour minimiser le bruit électrique.
- **Scénario Capture Audio** : Étant donné le microphone connecté à la broche **GP26 (ADC0)**, lorsque du son est émis, alors l'audio est numérisé à un taux d'échantillonnage de **8 kHz** (`sampleRate`).
- **Scénario Streaming UDP** : Étant donné que le flux audio est capturé, alors les données sont segmentées en **paquets de 256 échantillons** et envoyées en continu à l'adresse IP statique du Récepteur.
- **Scénario Stabilité** : Étant donné la fréquence élevée de l'envoi de paquets, le dispositif doit maintenir une connexion stable sans plantage ni désynchronisation sur une période de 8 heures.

**Analyse technique**
- **Matériel :** Raspberry Pi Pico W, Microphone Grove Analogique.
- **Câblage :** Microphone Grove directement sur les broches **GP26 (ADC0)**, **3V3 OUT** et **GND** du Pico W.
- **Capture Audio :** Utilisation de l'ADC natif sur GP26 (ADC0).
- **Optimisation Wi-Fi :** Implémentation de `WiFi.noLowPowerMode()` pour réduire les interférences.
- **Protocole :** Utilisation du protocole **UDP** pour le streaming à faible latence.

**Décomposition en sous-tâches**
1. Câblage physique du microphone sur GP26 (ADC0).
2. Initialisation du Wi-Fi et désactivation du mode éco.
3. Implémentation de la boucle de capture audio synchrone à 8 kHz.
4. Implémentation de la segmentation et de l'envoi de paquets UDP (256 échantillons) vers l'IP cible.

**Estimation de la complexité :** 13 points

---

### **US-403 - Conception et implémentation du module Récepteur**
**Informations générales**
- **Code unique :** US-403
- **Titre :** Conception et implémentation du module Récepteur (Réception & Restitution Audio)
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Critique

**Description**
En tant qu'ingénieur système, je souhaite concevoir et coder le babyphone récepteur avec le Raspberry Pi Pico W, l'amplificateur PAM8406 et le haut-parleur 8Ω pour recevoir le flux audio UDP, le lisser via un tampon circulaire, et le restituer sans artefacts sonores.

**Critères d'acceptation**
- **Scénario Câblage et Alimentation** : Le signal audio est restitué via la broche **GP16 (PWMAudio)**. L'amplificateur **PAM8406 est alimenté de manière stable par la broche VBUS (5V)** du Pico W.
- **Scénario Élimination des Artefacts Sonores** : Lorsque le Récepteur manque temporairement de paquets UDP, le système doit basculer sur un **silence absolu (valeur 0)** dans la sortie PWM, éliminant ainsi le "tic" assourdissant.
- **Scénario Fluidité Audio** : Étant donné le flux UDP irrégulier, la lecture audio est gérée par une **architecture à Tampon Circulaire (Ring Buffer)** de 4096 échantillons, ce qui garantit une lecture fluide.
- **Scénario Contrôle de Gain** : Le signal reçu est traité par un filtre passe-haut et une limitation de gain (`clamping`) avant d'être envoyé au PWM pour garantir l'absence de saturation numérique.

**Analyse technique**
- **Matériel :** Raspberry Pi Pico W, Grove Shield, Amplificateur PAM8406, Haut-parleur 8Ω.
- **Câblage :** Signal PWM sur **GP16** ; Alimentation de l'amplificateur PAM8406 directement sur la broche **VBUS (5V)**.
- **Restitution Audio :** Utilisation de la bibliothèque `PWMAudio.h` sur GP16.
- **Architecture Critique :** Mise en œuvre du **Tampon Circulaire (Ring Buffer)** pour la gestion du jitter réseau.
- **Synchronisation :** Utilisation de la méthode de rappel (`pwm.onTransmit(audioCallback)`) pour la lecture audio ininterrompue.
- **Traitement du Signal :** Intégration du filtre Passe-Haut logiciel et de la fonction de `clamping`.
- **Optimisation Wi-Fi :** `WiFi.noLowPowerMode()` est utilisé pour réduire les interférences électriques.

**Décomposition en sous-tâches**
1. Câblage physique de l'amplificateur (signal GP16, alimentation VBUS 5V).
2. Développement de l'architecture du Tampon Circulaire.
3. Implémentation du `audioCallback` pour lire le tampon et gérer le silence (0) si le buffer est vide.
4. Développement du code de réception UDP (`loop()`) pour alimenter le Tampon Circulaire.
5. Implémentation du traitement du signal (HPF et limitation).

**Estimation de la complexité :** 13 points

---

### **TT-404 - Système de communication temps réel**
**Informations générales**
- **Code unique :** 404
- **Titre :** Mise en place de la communication temps réel entre appareils
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée

**Description**
En tant qu'ingénieur réseau, je veux développer le système de communication temps réel afin d'assurer la synchronisation et le streaming audio avec une latence minimale.

**Critères d'acceptation**
- **Scénario synchronisation** : Étant donné un changement de statut, lorsque le récepteur est notifié, alors la mise à jour est propagée en < 500ms
- **Scénario streaming audio** : Étant donné une détection de pleurs, lorsque l'audio est streamé, alors la latence bout-à-bout est < 1.5 secondes
- **Scénario notifications** : Étant donné une alerte, lorsque la notification est générée, alors elle est reçue sur le récepteur en < 1 seconde

**Analyse technique**
- Implémentation protocole temps réel sur UDP
- Buffering audio adaptatif
- Mécanisme de qualité de service (QoS)
- Gestion des paquets perdus

**Décomposition en sous-tâches**
1. Développement protocole de synchronisation
2. Implémentation streaming audio compressé
3. Système de notifications prioritaires
4. Optimisation latence réseau
5. Tests de charge et robustesse

**Estimation de la complexité :** 8 points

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

### **TT-07 - Gestion de l'alimentation et autonomie**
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