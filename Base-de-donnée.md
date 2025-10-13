# TACHE TECHNIQUE 501 - BASE DE DONNÉE - 

## Firebase

Firebase s'inscrit parfaitement dans notre projet d'application mobile de babyphone connecté grâce à son approche temps réel et sans serveur. Sa capacité à synchroniser instantanément les données entre tous les appareils est cruciale pour les fonctionnalités de monitoring en direct et les notifications push. L'architecture serverless de Firebase nous permet de nous concentrer sur le développement frontend sans gérer l'infrastructure backend, tandis que Firestore offre la flexibilité nécessaire pour gérer les relations complexes entre familles, membres, enfants et appareils, le tout avec une excellente scalabilité pour accompagner la croissance de l'utilisateur base.

## Shéma Entité-Association


![GentleBaby-EA drawio](https://github.com/user-attachments/assets/50dc1545-1cb9-488a-bccd-60eaba5c6b0f)



Nous schématisons la base de données avec un modèle entité-association pour clarifier les relations métier fondamentales entre les différentes entités, indépendamment de l'implémentation technique. Cette approche  permet de définir clairement qui est lié à qui et selon quelles règles, avant d'adapter cette structure conceptuelle aux spécificités de Firebase. Ainsi, on conserve une vision d'ensemble cohérente des interactions tout en optimisant ensuite le stockage et les requêtes pour le NoSQL.

##  RÔLE DES ENTITÉS

#### CŒUR MÉTIER
**Family** : Structure centrale regroupant tous les membres et enfants  
**User** : Utilisateurs (parents, tuteurs) avec compte personnel  
**Child** : Enfant surveillé, au centre des tâches et du babyphone

#### **FONCTIONNALITÉS BABYPHONE**
**Device** : Appareils physiques (émetteurs/récepteurs) appairés aux comptes  
**Babyphone_Session** : Session active de surveillance entre un émetteur et un récepteur  
**PLANNING** : Créneaux horaires définissant les tours de garde

#### **GESTION DES TÂCHES**
**Task** : Tâches assignées (changes, repas, sommeil...)  
**Recurrent_Task** : Tâches répétitives programmées  
**Ponctual_Task** : Tâches uniques à date spécifique

#### **COMMUNICATION**
**Notification** : Alertes et messages pour tous les événements importants  
**Invitation** : Système d'invitation pour rejoindre une famille

#### **LIENS FONCTIONNELS**
**Membership** : Appartenance d'un user à une famille avec un rôle  
**Child_In_Family** : Lien enfant ↔ famille (un enfant, une famille)  
**Device_Assignment** : Appairage appareils → users ou enfants

## RÈGLES DE GESTION PRINCIPALES
 - Un utilisateur peut appartenir à plusieurs familles avec des rôles différents
 - Un enfant appartient à une seule famille
 - Un appareil émetteur est assigné à un utilisateur
 - Un appareil récepteur est assigné à un enfant
 - Un créneau planning concerne un enfant + un utilisateur
 - Une session babyphone connecte un émetteur + un récepteur
 - Une tâche est assignée à un enfant avec optionnellement un responsable
 - Une invitation est liée à une famille + un expéditeur

## CONTRAINTES D'INTÉGRITÉ
 - L'utilisateur assigné à un planning doit être membre de la famille de l'enfant
 - Les devices émetteur et récepteur d'une session doivent être de types correspondants
 - Un device ne peut être assigné qu'à un seul user OU un seul enfant à la fois
 - Les invitations expirent après une durée définie
