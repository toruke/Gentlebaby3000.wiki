## **Description**
Cette Epic couvre l'ensemble du processus de garde. Le système fonctionne par défaut en **mode relais** dès l'activation, assurant une prise en charge basique sans configuration. Les parents peuvent ensuite configurer un emploi du temps précis pour basculer en **mode planifié**. Les deux modes s'appuient sur un système intelligent de notifications et de relais automatiques pour garantir une passation de responsabilités fiable.

### **Fonctionnalités principales**

#### 1. Mode Relais (Fonctionnement par défaut)
Ce mode offre une gestion minimaliste et automatique, idéale pour une mise en service immédiate ou pour les familles préférant une simplicité d'usage.
*   **Activation Automatique :** Le système bascule automatiquement en mode relais si aucun créneau de garde n'est défini dans le planning.
*   **Alternance Automatique :** À chaque alerte significative (ex: pleurs du bébé), le système désigne un premier responsable. Une fois l'alerte traitée et closes, le relais est automatiquement et immédiatement passé à la personne suivante dans la liste des responsables familiaux pour l'alerte suivante.
*   **Simplicité d'Usage :** Aucune configuration complexe n'est nécessaire. Le système gère seul l'alternance des responsables sur un principe de tournante.

#### 2. Mode Planifié (Fonctionnement avancé)
Ce mode permet une organisation précise et anticipée des tours de garde pour une gestion rigoureuse.
*   **Activation sur Configuration :** Le mode planifié est activé dès qu'au moins un créneau de garde est défini dans le planning interactif.
*   **Planning Interactif :** Interface centrale permettant de définir précisément les créneaux de garde (ex: "Lundi, de 20h à 00h : Parent A ; de 00h à 04h : Parent B").
*   **Suivi Scrupuleux du Planning :** Le système notifie et désigne comme responsable uniquement la personne assignée au créneau horaire en cours. Les alertes sont routées exclusivement vers elle.

#### 3. Processus de Prise de Relais et Synchronisation
Cette fonctionnalité est commune aux deux modes et assure la coordination en temps réel.
*   **Notification et Confirmation :** La personne désignée (par alternance en mode relais ou par le planning en mode planifié) reçoit une alerte. La prise de relais peut nécessiter une confirmation active (ex: bouton "Je prends le relais") pour une traçabilité renforcée, notamment en mode planifié.
*   **Indicateur de Statut en Temps Réel :** Une fois le relais actif, un indicateur visuel (ex: LED sur le babyphone, bannière dans l'application) signale à tous les membres qui est le responsable actuel.
*   **Prise de Relais Volontaire :** À tout moment, un membre autorisé peut initier un transfert manuel du relais (ex: pour reprendre la garde).

#### 4. Gestion des Exceptions et Sécurité
Système de secours critique pour garantir une réponse toujours apportée au bébé.
*   **Escalade Automatique :** Si la personne responsable (quel que soit le mode) ne répond pas à une alerte dans un délai configuré, le relais est automatiquement transféré à la personne suivante, qui est immédiatement alertée.

## **Objectif**
Garantir une organisation fluide et sans faille de la surveillance du bébé, en offrant deux modes de fonctionnement distincts : un **mode relais** simple et automatique pour une utilisation immédiate, et un **mode planifié** pour une organisation anticipée et rigoureuse. Ce système vise à éliminer les confusions et les oublis, en s'assurant qu'une personne est toujours clairement désignée comme responsable.


---
## US-200  - Création du planning de tour de garde

**Code unique :** US-202  
**Titre :** Ajouter un créneau horaire au planning  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

En tant qu’utilisateur de l’application, je veux pouvoir consulter le planning des gardes afin de savoir quand c’est mon tour de garde et organiser mes disponibilités.

### Description 

L’utilisateur connecté peut visualiser le planning des tours de gardes. Le planning affiche les créneaux de garde des 24 prochaines heures (à partir de l’heure actuelle). L’utilisateur peut choisir une date précise ou la semaine entière (jour actuel + 6 jours suivants). Il pourra filtrer pour n’afficher que les créneaux d’un membre de la famille. Un bouton « Ajouter créneau » est disponible pour pouvoir ajouter un nouveau créneau.

### Critères d’acceptation  

* L’utilisateur connecté peut accéder à l’écran du Planning du tour de garde.
* Le planning affiche les créneaux des 24 prochaines heure avec le nom du membre, l’heure de début et de fin de la garde.
* L’utilisateur peut sélectionner une date spécifique ou la semaine entière.
* L’utilisateur peut filtrer sur un membre de la famille et n’affiche que ses créneaux
* Si aucun créneau n’est disponible, un message "Aucun créneau disponible" s’affiche.
* Les boutons « Ajouter créneau » et « Passer en mode relais » sont visibles pour chaque membre.

### Priorité : Elevée


## US-201 – Activation du mode relais par défaut

**Code unique :** US-201  
**Titre :** Activation automatique du mode relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

En tant qu'utilisateur, je veux que le système active automatiquement le mode relais si aucun planning n’est défini, afin d’avoir une surveillance sans configuration.  

### Description  

Si aucun créneau n’est défini dans le planning, le système doit automatiquement basculer en mode relais et gérer l’alternance des gardes entre les différents surveillants.  

### Critères d’acceptation  
- Si le planning est vide ou qu’aucun créneau n’est configuré, le système passe automatiquement en mode relais.  
- À chaque alerte, le premier membre reçoit la notification. À l’alerte suivante, le système envoie la notification au membre suivant dans la liste (rotation automatique).  
- L’alternance entre les responsables se fait sans action manuelle.  

### Analyse technique
- Détecter si le planning est vide.  
- Basculer automatiquement le système en mode relais.  
- Gérer la rotation cyclique des membres pour les alertes.  
- Synchroniser l’état du relais sur tous les appareils des membres.  

### Décomposition en tâches techniques
- Service de vérification du planning vide (`PlanningService.isEmpty()`)  
- Implémentation de la logique de passage automatique en mode relais  
- Algorithme de rotation cyclique des membres responsables  
- API pour notifier le membre actuel  
- Synchronisation temps réel sur tous les appareils 

**Priorité :** Élevée  

## US-202 – Ajout d’un créneau planifié

**Code unique :** US-202  
**Titre :** Ajouter un créneau horaire au planning  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

En tant que Tuteur, je veux pouvoir ajouter un créneau de garde (jour, heure début, heure fin, responsable) afin d’organiser la surveillance de manière planifiée.  

### Description  

Le système doit permettre au Tuteur de créer des créneaux horaires de garde et de les associer à des membres spécifiques.  
Chaque créneau peut contenir :  
- une date,  
- une heure de début,  
- une heure de fin,  
- un membre responsable de la garde  

### Critères d’acceptation  
- Le tuteur peut ajouter un créneau en sélectionnant date/heure de début, heure de fin et membre responsable.  
- Dès qu’au moins un créneau est enregistré, le système bascule automatiquement en mode planifié.  

### Analyse technique
- Formulaire d’ajout de créneau avec validation.  
- Vérification des conflits et chevauchements d’horaires.  
- Basculer automatiquement le mode en “planifié”.  

### Décomposition en tâches techniques
- Développement du formulaire d’ajout de créneau  
- API `POST /planning` pour sauvegarder le créneau  
- Validation côté serveur et client des horaires et disponibilités  
- Mise à jour automatique du mode planifié  
- Notification initiale au membre responsable  

**Priorité :** Élevée  

## US-203 – Modification d’un créneau planifié

**Code unique :** US-203  
**Titre :** Modifier un créneau existant  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

En tant que Tuteur, je veux pouvoir modifier un créneau existant (horaires, responsable) afin d’adapter le planning aux imprévus. 

### Description  

Le tuteur doit pouvoir faire la  modification des créneaux planifiés afin de s’adapter aux changements de situation.  
Les champs modifiables comprennent la date, l’heure de début et de fin, le membre responsable de la garde.  
Lorsqu’un créneau est modifié les nouvelles données remplacent les anciennes immédiatement ce qui permet au système de mettre automatiquement à jour les notifications et le planning s’ajuste en temps réel pour tous les membres.  

### Critères d’acceptation  
- Le tuteur peut modifier un créneau enregistré.  
- Les nouvelles informations remplacent les anciennes et sont appliquées immédiatement.  
- Les notifications sont adaptées au nouveau responsable.  

### Analyse technique
- Modification des champs du créneau existant.  
- Mise à jour immédiate du planning et des notifications.  
- Gestion des conflits d’horaires.  

### Décomposition en tâches techniques
- Interface d’édition pré-remplie  
- API `PATCH /planning/{id}` pour modifier le créneau  
- Recalcul des notifications et synchronisation temps réel  
- Validation des horaires et disponibilité des membres  

**Priorité :** Moyenne  


## US-204 – Suppression d’un créneau planifié

**Code unique :** US-204  
**Titre :** Supprimer un créneau existant  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

En tant que Tuteur, je veux pouvoir supprimer un créneau planifié devenu inutile afin de simplifier l’organisation. 

### Description  

Le tuteur doit pouvoir supprimer définitivement un créneau de garde enregistré dans le planning, par exemple, en cas d’erreur de configuration ou de changement d’organisation. 
Le processus de suppression comprend l’accès à l’option depuis l’interface de gestion du planning, une demande de confirmation pour éviter les suppressions accidentelles, la disparition immédiate du créneau une fois validé et la désactivation automatique des notifications associées au créneau supprimé. 

### Critères d’acceptation  
- Le tuteur peut supprimer un créneau depuis l’interface de planning.  
- Après confirmation, le créneau disparaît et ne génère plus de notifications.  

### Analyse technique
- Suppression sécurisée avec confirmation.  
- Mise à jour immédiate du planning visible.  
- Désactivation des notifications liées au créneau supprimé.  

### Décomposition en tâches techniques
- Développement du bouton de suppression dans l’interface  
- Modal de confirmation avant suppression  
- API `DELETE /planning/{id}`  
- Désactivation des notifications associées  
- Synchronisation temps réel  


**Priorité :** Moyenne  


## US-205 – Notification et confirmation de relais

**Code unique :** US-205  
**Titre :** Notifications et confirmation de prise de relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

En tant que membre désigné, je veux recevoir une notification et pouvoir confirmer ma prise de relais afin d’assurer la traçabilité. 

### Description  

Le système doit notifier automatiquement le membre désigné lorsqu’il devient responsable de la garde, que ce soit par alternance automatique ou via le planning.  
La notification doit contenir les informations essentielles (nom de la tâche ou du relais, identité du membre attendu).  

### Critères d’acceptation  
- Le membre désigné reçoit une notification sur son appareil.  
- Il peut appuyer sur “Je prends le relais” pour confirmer.  
- Les autres membres voient immédiatement qui est responsable en cours de garde.  

### Analyse technique
- Notifications push pour les membres désignés.  
- Bouton ou pop-up de confirmation de relais.  
- Mise à jour instantanée de l’état du responsable.  

### Décomposition en tâches techniques
- Intégration notifications push (Firebase / APNS)  
- Développement du pop-up avec action rapide  
- API `POST /relais/confirmation`  
- Synchronisation temps réel sur tous les appareils  
- Journalisation des confirmations  

**Priorité :** Élevée  


## US-206 – Indicateur de statut en temps réel

**Code unique :** US-206  
**Titre :** Voir le responsable actif en temps réel  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

En tant qu'utilisateur, je veux voir à tout moment qui est le responsable actuel de la garde, afin d’avoir une visibilité claire.  

### Description  

Le système doit afficher en continu l’identité du membre actuellement en charge de la garde.  
Cet indicateur doit être facilement visible depuis l’application, par exemple sous forme de bannière, d’encadré ou d’icône spécifique.  
Dès qu’un relais est confirmé (automatique, planifié ou volontaire), l’information doit être mise à jour instantanément et synchronisée sur tous les appareils.  
L’objectif est de permettre à chaque membre autorisé d’avoir une visibilité immédiate sur l’état de la garde et de savoir qui est responsable actif. 

### Critères d’acceptation  
- Un indicateur visible (par exemple une bannière ou un encadré dans l’app) affiche le nom du responsable.  
- L’information se met à jour en temps réel dès qu’un relais est confirmé.  
- L’indicateur est visible par tous les membres autorisés.  

### Analyse technique
- Composant UI pour l’indicateur de statut.  
- API temps réel pour récupération de l’état du relais.  
- Synchronisation via WebSocket ou polling.  

### Décomposition en tâches techniques
- Développement du composant UI (bannière / encadré / icône)  
- API pour récupérer état du relais  
- WebSocket ou polling pour synchronisation  
- Gestion des permissions pour l’affichage  

**Priorité :** Moyenne  


## US-207 – Transfert volontaire du relais

**Code unique :** US-207  
**Titre :** Transférer volontairement un relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Faible

En tant qu'utilisateur, je veux pouvoir transférer volontairement mon relais à un autre membre disponible, afin de gérer un imprévu.

### Description  
  
Le membre actuellement responsable doit pouvoir céder son relais à un autre membre autorisé, de manière volontaire et immédiate.  
Depuis l’interface, le membre actif peut initier un transfert via une commande ou un bouton “Transférer le relais”.  
Il sélectionne dans la liste un autre membre disponible, qui reçoit alors une notification l’invitant à accepter la prise de relais.  
Une fois confirmé, l’indicateur de statut bascule automatiquement vers le nouveau responsable, et tous les membres de la famille voient la mise à jour en temps réel.  

### Critères d’acceptation  
- Le membre peut cliquer sur “Transférer le relais”.  
- Il choisit un autre membre disponible dans la liste.  
- Le nouveau membre reçoit une notification et confirme sa prise.  
- L’indicateur de statut bascule immédiatement.  

### Analyse technique
- Fonction de transfert manuel du relais.  
- Notification et confirmation du nouveau membre.  
- Mise à jour immédiate de l’indicateur de statut.  

### Décomposition en tâches techniques
- Développement bouton “Transférer le relais”  
- Sélection d’un membre disponible  
- API `POST /relais/transfert`  
- Notification push et mise à jour de l’état  
- Synchronisation temps réel

**Priorité :** Faible



## US-208 – Relais automatique en cas de non-réponse

**Code unique :** US-208  
**Titre :** Transfert automatique en cas de non-réponse  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

En tant qu'utilisateur, je souhaite transférer automatiquement la responsabilité à un autre membre si le responsable désigné ne répond pas dans un délai donné, afin de garantir une continuité de surveillance.  

### Description  
  
Lorsqu'une alerte est envoyée et que le responsable désigné ne confirme pas sa prise de relais dans le délai configuré (par exemple 1 minute), le système déclenche automatiquement un transfert vers le membre suivant de la liste des responsables.  
Le nouveau membre reçoit immédiatement une notification pour prendre le relais, et l’indicateur de statut se met à jour en temps réel pour tous les membres. Tous les transferts automatiques sont enregistrés dans l’historique des tours de garde pour assurer traçabilité des changements.  

### Critères d’acceptation  
- Si pas de réponse sous X secondes, le relais est transféré au membre suivant.  
- Ce nouveau membre reçoit immédiatement une notification.  
- L’historique conserve la trace des transferts.

### Analyse technique
- Timer pour la non-réponse.  
- Transfert automatique vers le membre suivant.  
- Notification et mise à jour de l’indicateur.  
- Journalisation des transferts.  

### Décomposition en tâches techniques
- Développement du timer de non-réponse  
- API interne pour déclencher relais automatique  
- Notifications push au membre suivant  
- Synchronisation temps réel de l’indicateur  
- Enregistrement dans l’historique  

**Priorité :** Élevée  



## US-209 – Suivi Historique des Tours de Garde

**Code unique :** US-209  
**Titre :** Historique des gardes et relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Faible  

En tant qu’utilisateur, je veux consulter l’historique des gardes afin d’analyser la répartition et suivre les prises de relais, ou transferts. 

### Description  

Le système doit conserver un historique complet de toutes les gardes et relais effectués, qu’ils soient planifiés, pris par alternance automatique ou transférés volontairement.  
L’historique doit être consultable via l’interface, avec la possibilité de filtrer par période (jour, semaine, mois) et par membre, afin d’analyser la répartition des responsabilités.  

### Critères d’acceptation  
- Le tuteur peut voir l’historique avec date, membre, type de relais (planifié, relais automatique, transfert volontaire).  
- L’historique peut être filtré par période et par membre.  
- Les transferts sont visibles.  

### Analyse technique
- Stockage complet des gardes et relais.  
- Interface consultable et filtrable.  
- Affichage clair des transferts et escalades.  

### Décomposition en tâches techniques
- Base de données pour l’historique des relais  
- API `GET /historique` avec filtres  
- Interface de consultation et filtrage  
- Synchronisation temps réel des nouvelles prises et transferts  
- Visualisation des escalades et transferts  

**Priorité :** Faible  
