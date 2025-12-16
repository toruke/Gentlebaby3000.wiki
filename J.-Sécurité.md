# 10. Sécurité
- Analyse des risques
- Contre-mesures
- Éléments à sécuriser (code, serveur, DB…)
- Résultats des analyses
- Diagramme de flux de données

## Biens à protéger

### Le code de l’application
Le code de l’application fait partie des biens à protéger, car il garantit l’intégrité de l’application, permet de prévenir l’apparition de failles de sécurité et évite la copie ou la modification malveillante du fonctionnement de l’application.

### La base de données
La base de données contient l’ensemble des informations nécessaires au fonctionnement de l’application, ainsi que des données sensibles. Elle doit être protégée afin d’éviter tout accès non autorisé, toute altération ou toute perte de données.

### Les données utilisateurs
Les données utilisateurs regroupent les informations personnelles liées aux comptes. Leur protection est essentielle afin de garantir la confidentialité, le respect de la vie privée et la conformité légale.

### Les mécanismes d’authentification
Les mécanismes d’authentification permettent de contrôler l’accès à l’application et à ses fonctionnalités. Leur compromission pourrait entraîner une usurpation d’identité ou un accès à des privilèges élevés.

### Les secrets et configurations
Les secrets et configurations (variables d’environnement, clés de configuration) permettent l’accès aux services utilisés par l’application. Leur exposition pourrait faciliter des attaques ciblées ou un accès non autorisé aux ressources.

### L’infrastructure Firebase
L’infrastructure Firebase regroupe les services backend de l’application (authentification, base de données, règles de sécurité). Elle doit être protégée afin d’éviter toute compromission globale du système.

### Les journaux
Les journaux peuvent contenir des informations techniques sensibles. Ils doivent être protégés afin d’éviter toute fuite d’informations exploitables par un attaquant.
### Le babyphone


## Évaluer les risques

| Menace | Probabilité | Impact | Estimation du risque | Contre-mesures | Résultats des analyses |
|------|------------|--------|----------------------|---------------|-----------------------|
| Exposition des variables d’environnement et sensibles | Moyenne | Fort | Très élevé | Créer un fichier `.env` contenant les données sensibles et l’exclure du versionnement via `.gitignore`. | Implémenté |
| Mauvaise entrée utilisateur (Cross-Site Scripting) | Moyenne | Fort | Très élevé | Nettoyage et validation systématiques des entrées utilisateur. | À implémenter |
| Stockage de token avec AsyncStorage | Moyenne | Fort | Très élevé | Utiliser `SecureStore` afin de chiffrer les données sensibles. | À implémenter |
| Interception ou vol des données sensibles (identité, mot de passe) | Moyenne | Fort | Très élevé | Chiffrement TLS des communications. Suppression des données sensibles après usage. Expiration et renouvellement des tokens. | Partiellement implémenté |
| Accès à un compte avec des privilèges élevés | Moyenne | Fort | Très élevé | Gestion des rôles côté serveur. Règles d’accès strictes. Journalisation et surveillance des accès sensibles. | À implémenter |
| Fuite d’informations sensibles via les fichiers de log | Moyenne | Fort | Très élevé | Ne jamais logger les mots de passe, tokens, emails ou données personnelles. Nettoyage des `console.log` en production. | À implémenter |
| Accès non autorisé aux données Firestore (lecture/écriture publiques) | Élevée | Fort | Très élevé | Définir des règles de sécurité Firestore strictes. Restreindre l’accès aux utilisateurs authentifiés. Vérifier les rôles dans les règles Firebase. | À implémenter |
| Manipulation des requêtes côté client (modification de données non autorisée) | Moyenne | Fort | Élevé | Validation des données côté Firebase. Utilisation de Cloud Functions pour les opérations sensibles. | À implémenter |
| Récupération des clés Firebase depuis l’APK / IPA | Moyenne | Moyenne | Moyen | Restreindre les clés Firebase. Ne jamais stocker de secrets réels côté client. | Accepté (risque résiduel) |
| Tentatives répétées de connexion sur un compte utilisateur | Moyenne | Fort | Élevé | Protection Firebase Auth (rate limiting, blocage temporaire). | À implémenter |
| Extraction des données locales depuis un appareil compromis | Faible | Fort | Élevé | Stockage sécurisé (`SecureStore`). Ne jamais stocker de données sensibles en clair. Limiter la durée de vie des tokens. | Partiellement implémenté |
| Utilisation d’une version vulnérable de l’application | Moyenne | Moyen | Moyen | Forcer la mise à jour de l’application. | À implémenter |

---
## Diagramme de flux de données
Ce diagramme de flux de données représente l’ensemble des échanges entre l’application mobile, le backend Firebase et le système babyphone.
Il met en évidence les flux sensibles, les points de stockage des données et les interactions nécessitant des mesures de sécurité spécifiques.


```mermaid
graph LR
    %% Application mobile
    subgraph Application_React_Native
        UI[Composants UI Ecrans]
        HOOKS[Hooks Personnalises]
        UI -->|Interaction utilisateur| HOOKS
    end

    %% Couche services
    subgraph Couche_Services_API
        TS_AUTH[auth.ts Identite]
        TS_PLAN[planning.ts Agenda]
        TS_FAMILY[familyService.ts Famille Fichiers]
        TS_USER[user.ts Donnees Profil]
    end

    %% Backend Firebase
    subgraph Backend_Firebase
        AUTH[Firebase Authentication]
        FIRESTORE[(Cloud Firestore DB NoSQL)]
    end

    %% Babyphone
    subgraph Babyphone
        MICRO[Microphone Grove]
        RPI_E((Pico W Emetteur))
        RPI_R((Pico W Recepteur))
        AMP[Amplificateur]
        HP[Haut Parleur]

        MICRO -->|Capture audio| RPI_E
        RPI_E -->|Transmission audio WiFi| RPI_R
        RPI_R -->|Signal audio| AMP
        AMP -->|Sortie audio| HP
    end

    %% Flux Application -> Services
    HOOKS -->|Auth et Logout| TS_AUTH
    HOOKS -->|Lecture planning| TS_PLAN
    HOOKS -->|Creation gestion famille| TS_FAMILY
    HOOKS -->|Lecture ecriture profil| TS_USER

    %% Services -> Firebase
    TS_AUTH -->|Verification identite| AUTH
    TS_PLAN -->|Lecture ecriture donnees| FIRESTORE
    TS_FAMILY -->|Gestion familles fichiers| FIRESTORE
    TS_USER -->|Donnees utilisateur| FIRESTORE

    %% Appels a eviter
    HOOKS -.->|Appels Firebase directs a eviter| AUTH

    %% Firebase <-> Babyphone
    FIRESTORE <--> |Configuration emetteur| RPI_E
    FIRESTORE <--> |Configuration recepteur| RPI_R

```
