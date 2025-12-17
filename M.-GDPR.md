## 3. RGPD – Protection des données personnelles  
Projet GentleBaby3000

### Réflexions autour du RGPD

Le RGPD (Règlement Général sur la Protection des Données) est une loi européenne visant à protéger les données personnelles des utilisateurs. Une donnée personnelle correspond à toute information permettant d’identifier une personne, comme un nom, une adresse email, une date de naissance ou des données de santé.

GentleBaby3000 est particulièrement concerné car l’application traite à la fois des données personnelles d’adultes et des données sensibles concernant un enfant, y compris des informations sur la santé et l’environnement sonore de l’enfant. Ces données nécessitent un niveau de protection renforcé.

### Données collectées et finalité

Les données collectées sont limitées au strict nécessaire au fonctionnement de l’application :  
- **Comptes et familles** : identité, email, rôle, appareils associés.  
- **Babyphone et surveillance** : flux audio, identifiants des appareils, responsable actif.  
- **Planning et tours de garde** : créneaux horaires, responsables désignés, historique des relais.  
- **Activités et santé du bébé** : tâches (biberon, sommeil, change, médicaments), horaires, commentaires, évaluations.  

Ces données permettent d’assurer la sécurité de l’enfant, une bonne organisation familiale et d’éviter les oublis de soins.

### Base légale des traitements

Chaque traitement repose sur une base légale :  
- Création de compte : exécution du contrat  
- Gestion famille / babyphone : intérêt légitime  
- Planning de garde : intérêt légitime  
- Données de santé bébé : consentement explicite  
- Notifications et alertes : sécurité de l’enfant  

L’utilisateur est informé et accepte ces traitements lors de l’inscription.

## Mesures de sécurité mises en place :



### Protection des données sensibles (audio du bébé)
- **Risque** : interception du flux audio via réseau  
- **RGPD** : la voix et les bruits de la chambre sont strictement privés  
- **Solution** : chiffrement du flux audio avec tunnel sécurisé (DTLS) pour respecter la confidentialité  

### Principe de minimisation (logs)
- **Risque** : fuite d’informations sensibles via fichiers de log  
- **RGPD** : ne stocker que ce qui est nécessaire  
- **Solution** : nettoyage des logs en production pour éviter qu’un mot de passe ou une donnée de santé soit sauvegardé par erreur  

### Gestion des accès et intégrité (Firestore & Auth)
- **Risque** : accès non autorisé ou modification des données  
- **RGPD** : garantir l’intégrité et l’accès limité  
- **Solution** : règles strictes Firestore, rôles clairs (Tuteur/Membre), seules les personnes autorisées peuvent accéder aux données  

### Sécurité technique et applicative
- Authentification sécurisée (Firebase Auth), mots de passe hachés (bcrypt), tokens JWT  
- Permissions strictes, accès limité aux données de l’enfant  
- Confirmation avant actions sensibles, historique et traçabilité des relais, révocation des accès  
- Données stockées dans le cloud sécurisé, pas de partage avec des tiers  

**Mesures générales** :  
- Authentification sécurisée via Firebase Auth, mots de passe hachés, tokens JWT.  
- Accès restreint aux données sensibles.    
- Historique et traçabilité des relais.    
- Données stockées dans le cloud sécurisé et non partagées avec des tiers non autorisés.

### Droits des utilisateurs

Les utilisateurs disposent des droits prévus par le RGPD :  
- accès et modification des données personnelles,  
- suppression du compte et des données associées,  
- désactivation ou suppression de certaines fonctionnalités,  
- conservation limitée des historiques à des fins de suivi parental.  

### Minimisation et conservation des données

- Seules les données nécessaires sont collectées.  
- Données utilisateur supprimées lors de la suppression du compte.  
- Données bébé supprimées avec la famille.    

## Conclusion

Le projet **GentleBaby3000** n’a pas pu intégrer toutes les dispositions RGPD et mesures de sécurité envisagées dès le départ (privacy by design), mais les éléments essentiels ont été mis en place pour protéger les données personnelles et sensibles des enfants et des parents.  

Nous avons veillé à ce que :  

- les données collectées soient limitées au strict nécessaire  
- les informations sensibles, comme le flux audio du bébé, soient **chiffrées**  
- les accès soient **strictement contrôlés** selon les rôles (Tuteur/Membre)  
- les logs soient nettoyés en production pour éviter toute fuite d’information  
- la **sécurité physique** des boîtiers et équipements soit prise en compte  

Ces mesures permettent aux parents et tuteurs de suivre la garde et la santé du bébé de manière **fiable et sécurisée**, tout en respectant leurs droits sur les données (accès, modification, suppression).  

En résumé, même si toutes les optimisations prévues n’ont pas été mises en œuvre, **GentleBaby3000 offre un environnement sûr, conforme aux principes clés du RGPD et adapté aux besoins des familles**.

