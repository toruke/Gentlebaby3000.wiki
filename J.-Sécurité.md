# 10. Sécurité

## Biens à protéger

### Le code de l'application
Le code de l'application fait partie des biens à protéger, car il garantit l'intégrité de l'application, permet de prévenir l'apparition de failles de sécurité et évite la copie ou la modification malveillante du fonctionnement de l'application.

### La base de données
La base de données contient l'ensemble des informations nécessaires au fonctionnement de l'application, ainsi que des données sensibles. Elle doit être protégée afin d'éviter tout accès non autorisé, toute altération ou toute perte de données.

### Les données utilisateurs
Les données utilisateurs regroupent les informations personnelles liées aux comptes. Leur protection est essentielle afin de garantir la confidentialité, le respect de la vie privée et la conformité légale.

### Les mécanismes d'authentification
Les mécanismes d'authentification permettent de contrôler l'accès à l'application et à ses fonctionnalités. Leur compromission pourrait entraîner une usurpation d'identité ou un accès à des privilèges élevés.

### Les secrets et configurations
Les secrets et configurations (variables d'environnement, clés de configuration) permettent l'accès aux services utilisés par l'application. Leur exposition pourrait faciliter des attaques ciblées ou un accès non autorisé aux ressources.

### L'infrastructure Firebase
L'infrastructure Firebase regroupe les services backend de l'application (authentification, base de données, règles de sécurité). Elle doit être protégée afin d'éviter toute compromission globale du système.

### Les journaux
Les journaux peuvent contenir des informations techniques sensibles. Ils doivent être protégés afin d'éviter toute fuite d'informations exploitables par un attaquant.

### Le babyphone

### Le flux audio (Temps réel)
Le flux audio capte l'environnement sonore de l'enfant. C'est une donnée extrêmement sensible (vie privée). Il transite actuellement via TCP (Emetteur -> Serveur) et UDP (Serveur -> Récepteur). Sa protection contre l'écoute clandestine (sniffing) est critique.

### Les identifiants Wi-Fi (Credentials)
Les SSID et mots de passe du réseau domestique sont stockés dans la mémoire **EEPROM** des boîtiers Pico W et transitent via **Bluetooth (BLE)** lors de la configuration. S'ils sont interceptés ou extraits physiquement, ils donnent accès au réseau local de l'utilisateur.

### Le Serveur de Relais (Python)
Ce serveur centralise les flux audio et gère les sessions. Il agit comme un routeur. S'il est compromis ou accessible publiquement sans protection, un attaquant pourrait détourner les flux audio ou injecter des sons vers le récepteur (enfant).

---

## Évaluer les risques

| Menace | Probabilité | Impact | Estimation du risque | Contre-mesures | Résultats des analyses |
|------|------------|--------|----------------------|---------------|-----------------------|
| Exposition des variables d'environnement et sensibles | Moyenne | Fort | Très élevé | Créer un fichier `.env` contenant les données sensibles et l'exclure du versionnement via `.gitignore`. | Implémenté |
| Mauvaise entrée utilisateur (Cross-Site Scripting) | Moyenne | Fort | Très élevé | Nettoyage et validation systématiques des entrées utilisateur. | À implémenter |
| Stockage de token avec AsyncStorage | Moyenne | Fort | Très élevé | Utiliser `SecureStore` afin de chiffrer les données sensibles. | À implémenter |
| Interception ou vol des données sensibles (identité, mot de passe) | Moyenne | Fort | Très élevé | Chiffrement TLS des communications. Suppression des données sensibles après usage. Expiration et renouvellement des tokens. | Partiellement implémenté |
| Accès à un compte avec des privilèges élevés | Moyenne | Fort | Très élevé | Gestion des rôles côté serveur. Règles d'accès strictes. Journalisation et surveillance des accès sensibles. | À implémenter |
| Fuite d'informations sensibles via les fichiers de log | Moyenne | Fort | Très élevé | Ne jamais logger les mots de passe, tokens, emails ou données personnelles. Nettoyage des `console.log` en production. | À implémenter |
| Accès non autorisé aux données Firestore (lecture/écriture publiques) | Élevée | Fort | Très élevé | Définir des règles de sécurité Firestore strictes. Restreindre l'accès aux utilisateurs authentifiés. Vérifier les rôles dans les règles Firebase. | À implémenter |
| Manipulation des requêtes côté client (modification de données non autorisée) | Moyenne | Fort | Élevé | Validation des données côté Firebase. Utilisation de Cloud Functions pour les opérations sensibles. | À implémenter |
| Récupération des clés Firebase depuis l'APK / IPA | Moyenne | Moyenne | Moyen | Restreindre les clés Firebase. Ne jamais stocker de secrets réels côté client. | Accepté (risque résiduel) |
| Tentatives répétées de connexion sur un compte utilisateur | Moyenne | Fort | Élevé | Protection Firebase Auth (rate limiting, blocage temporaire). | À implémenter |
| Extraction des données locales depuis un appareil compromis | Faible | Fort | Élevé | Stockage sécurisé (`SecureStore`). Ne jamais stocker de données sensibles en clair. Limiter la durée de vie des tokens. | Partiellement implémenté |
| Utilisation d'une version vulnérable de l'application | Moyenne | Moyen | Moyen | Forcer la mise à jour de l'application. | À implémenter |
| **Interception du flux audio (Sniffing réseau)** | Élevée | Fort | **Critique** | Le code actuel envoie l'audio en clair (PCM brut sur TCP/UDP). Il faut chiffrer les flux (ex: DTLS ou tunnel VPN) ou isoler le réseau. | **Critique (Non chiffré)** |
| **Injection de configuration Wi-Fi via BLE** | Moyenne | Fort | Élevé | La config BLE envoie le mot de passe en `Base64` (encodage simple, pas de chiffrement). N'importe qui à proximité peut le lire avec un scanner BLE. Il faut chiffrer la payload BLE ou utiliser un appairage sécurisé. | **À sécuriser** |
| **Extraction physique des credentials (Vol de boîtier)** | Faible | Fort | Élevé | Les identifiants Wi-Fi sont stockés en clair dans l'EEPROM (`EEPROM.put(0, creds)`). Utiliser le chiffrement de la flash si disponible ou ne pas stocker en clair. | **Risque accepté** |
| **Détournement de session (API HTTP non sécurisée)** | Moyenne | Moyen | Élevé | L'API Flask (`/create_session`) accepte n'importe quelle IP sans authentification. Un attaquant sur le réseau peut couper le son ou rediriger le flux. Ajouter un token d'authentification entre l'App et le serveur Python. | **À implémenter** |
| **Injection audio malveillante** | Faible | Critique | **Critique** | Le serveur Python accepte les connexions TCP de n'importe qui (`server_socket.accept()`). Un tiers pourrait se connecter et diffuser des sons effrayants vers le bébé. Restreindre les IP ou exiger un handshake/token. | **À sécuriser** |

---

## Diagramme de flux de données
Ce diagramme de flux de données représente l'ensemble des échanges entre l'application mobile, le backend Firebase, le serveur Python local et les appareils babyphone. Il met en évidence les flux sensibles, les points de stockage des données et les interactions nécessitant des mesures de sécurité spécifiques.

```mermaid
graph LR
    %% Application mobile
    subgraph Application_Mobile
        UI[Interface React Native]
        BLE_M[Module BLE Manager]
        HTTP_C[Client HTTP]
    end

    %% Backend Cloud (Gestion Données)
    subgraph Backend_Firebase
        FIRESTORE[(Firestore - Liens Appareils)]
        AUTH[Firebase Auth]
    end

    %% Réseau Local (Maison)
    subgraph Reseau_Local
        direction TB
        
        %% Le Cerveau Local
        subgraph Serveur_Python_PC
            API_PY[API Flask :8080]
            RELAY[Relais Audio TCP/UDP]
        end

        %% Babyphone Emetteur
        subgraph Emetteur_PicoW
            MIC[Microphone]
            WIFI_E[Client TCP]
            BLE_E[Serveur BLE]
            EEPROM_E[(EEPROM Creds)]
        end

        %% Babyphone Recepteur
        subgraph Recepteur_PicoW
            SPK[Haut-Parleur]
            WIFI_R[Serveur UDP]
            BLE_R[Serveur BLE]
            EEPROM_R[(EEPROM Creds)]
        end
    end

    %% --- FLUX DE CONFIGURATION (Sensible) ---
    BLE_M .-> |"1. Envoi SSID/Pwd en Base64"| BLE_E
    BLE_M .-> |"1. Envoi SSID/Pwd en Base64"| BLE_R
    BLE_E --> |"Stockage clair"| EEPROM_E
    BLE_R --> |"Stockage clair"| EEPROM_R

    %% --- FLUX DE SESSION (Contrôle) ---
    UI --> |"2. Association logique"| FIRESTORE
    UI --> |"3. Création Session POST /create_session"| API_PY
    API_PY -.-> |"Active le routage"| RELAY

    %% --- FLUX AUDIO (Streaming) ---
    MIC --> |"Capture ADC"| WIFI_E
    WIFI_E ==> |"Flux Audio TCP Brut (Non chiffré)"| RELAY
    RELAY ==> |"Flux Audio UDP Brut (Non chiffré)"| WIFI_R
    WIFI_R --> |"Playback PWM"| SPK

    %% --- FLUX DECOUVERTE ---
    WIFI_E -.-> |"UDP Broadcast Présence"| UI
    WIFI_R -.-> |"UDP Broadcast Présence"| UI

    style RELAY fill:#f9f,stroke:#333,stroke-width:2px,color:black
    style WIFI_E fill:#ff9999,stroke:#333,stroke-width:2px
    style RELAY fill:#ff9999,stroke:#333,stroke-width:2px
    style WIFI_R fill:#ff9999,stroke:#333,stroke-width:2px
```