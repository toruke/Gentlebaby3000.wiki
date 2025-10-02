
## **Objectif** 
Concevoir et développer le réseau de communication fiable et sécurisé entre les trois entités matérielles (Babyphone Émetteur, Babyphone Récepteur, Smartphones).

## Sous-Tâches Techniques 

### **1. Architecture Réseau et Protocoles**
- **Choix de la topologie** (star, mesh, etc.)
- **Sélection des protocoles** (Wi-Fi, Bluetooth, protocole maison)
- **Définition des formats de données** (JSON, Protobuf, etc.)
- **Plan d'adressage** des appareils

### **2. Conception du Babyphone Émetteur (Chambre bébé)**
- **Capteurs** : microphone, 
- **Traitement audio** : détection de pleurs, réduction de bruit
- **Module de communication** : Wi-Fi/Bluetooth
- **Alimentation** et autonomie
- **Boîtier** et aspects physiques

### **3. Conception du Babyphone Récepteur (Parent)**
- **Module de communication** avec l'émetteur
- **Interface utilisateur minimale** : LED, bouton, haut-parleur
- **Synchronisation** avec l'application smartphone
- **Gestion de la connectivité**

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

### **TT-402 - Conception du babyphone émetteur (chambre bébé)**
**Informations générales**
- **Code unique :** 402
- **Titre :** Développement du module émetteur avec capture audio
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée

**Description**
En tant qu'ingénieur matériel, je veux concevoir le babyphone émetteur avec le Pmod MIC2 afin de capturer et traiter l'audio de la chambre du bébé de manière fiable.

**Critères d'acceptation**
- **Scénario capture audio** : Étant donné le Pmod MIC2 connecté au Pico W, lorsque le bébé émet un son, alors l'audio est capturé avec un échantillonnage de 16 kHz
- **Scénario détection pleurs** : Étant donné le flux audio capturé, lorsque des pleurs sont détectés, alors le système envoie une alerte immédiate
- **Scénario réduction bruit** : Étant donné l'environnement bruyant, lorsque l'audio est traité, alors le bruit de fond est réduit de 70%

**Analyse technique**
- Intégration Pmod MIC2 avec Raspberry Pico W (SPI/I2S)
- Algorithme de détection de pleurs basé sur fréquence et amplitude
- Filtrage numérique pour réduction de bruit
- Gestion de l'alimentation pour autonomie prolongée

**Décomposition en sous-tâches**
1. Câblage et interface Pmod MIC2 avec Pico W
2. Développement driver capture audio
3. Implémentation algorithme détection pleurs
4. Intégration réduction de bruit
5. Tests de performance et calibration

**Estimation de la complexité :** 13 points

---

### **TT-403 - Conception du babyphone récepteur (parent)**
**Informations générales**
- **Code unique :** 403
- **Titre :** Développement du module récepteur avec restitution audio
- **Epic associé :** Conception Matérielle et Synchronisation des Appareils
- **Valeur pour le client :** Élevée

**Description**
En tant qu'ingénieur matériel, je veux concevoir le babyphone récepteur avec le Pmod I2S2 afin de restituer l'audio capturé et fournir une interface utilisateur minimale.

**Critères d'acceptation**
- **Scénario restitution audio** : Étant donné le Pmod I2S2 connecté, lorsque l'audio est reçu, alors il est restitué avec une latence < 1 seconde
- **Scénario LED statut** : Étant donné la LED RGB, lorsque le statut change, alors la couleur s'adapte (vert=actif, rouge=alerte, bleu=veille)
- **Scénario bouton contrôle** : Étant donné le bouton physique, lorsque pressé, alors le mode veille est activé/désactivé

**Analyse technique**
- Intégration Pmod I2S2 avec haut-parleur
- Contrôle LED RGB avec PWM
- Gestion des interruptions bouton
- Synchronisation audio temps réel

**Décomposition en sous-tâches**
1. Câblage Pmod I2S2 et haut-parleur avec Pico W
2. Développement driver sortie audio
3. Implémentation contrôle LED RGB
4. Gestion des entrées bouton
5. Tests qualité audio et latence

**Estimation de la complexité :** 8 points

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