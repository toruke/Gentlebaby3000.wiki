
## **Objectif** 
Concevoir et développer le réseau de communication fiable et sécurisé entre les trois entités matérielles (Babyphone Émetteur, Babyphone Récepteur, Smartphones).

## Sous-Tâches Techniques 

### **1. Architecture Réseau et Protocoles**
- **Choix de la topologie** (star, mesh, etc.)
- **Sélection des protocoles** (Wi-Fi, Bluetooth, protocole maison)
- **Définition des formats de données** (JSON, Protobuf, etc.)
- **Plan d'adressage** des appareils

### **2. Conception du Babyphone Émetteur (Chambre bébé)**
- **Capteurs** : microphone, thermomètre, humidimètre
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

