# 10. Sécurité
- Analyse des risques
- Contre-mesures
- Éléments à sécuriser (code, serveur, DB…)
- Résultats des analyses
- Diagramme de flux de données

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
