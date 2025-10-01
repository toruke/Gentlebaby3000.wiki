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

## US-201 – Activation du mode relais par défaut

**Code unique :** US-201  
**Titre :** Activation automatique du mode relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

### Description  
En tant que parent utilisateur, je veux que le système active automatiquement le mode relais si aucun planning n’est défini, afin d’avoir une surveillance sans configuration.  
Si aucun créneau n’est défini dans le planning, le système doit automatiquement basculer en mode relais et gérer l’alternance des gardes entre les différents surveillants.  

### Critères d’acceptation  
- Si le planning est vide ou qu’aucun créneau n’est configuré, le système passe automatiquement en mode relais.  
- À chaque alerte, le premier membre reçoit la notification. À l’alerte suivante, le système envoie la notification au membre suivant dans la liste (rotation automatique).  
- L’alternance entre les responsables se fait sans action manuelle.  

**Priorité :** Élevée  

---

## US-202 – Ajout d’un créneau planifié

**Code unique :** US-202  
**Titre :** Ajouter un créneau horaire au planning  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

### Description  
En tant que Tuteur, je veux pouvoir ajouter un créneau de garde (jour, heure début, heure fin, responsable) afin d’organiser la surveillance de manière planifiée.  

### Critères d’acceptation  
- Le tuteur peut ajouter un créneau en sélectionnant date/heure de début, heure de fin et membre responsable.  
- Dès qu’au moins un créneau est enregistré, le système bascule automatiquement en mode planifié.  

**Priorité :** Élevée  

---

## US-203 – Modification d’un créneau planifié

**Code unique :** US-203  
**Titre :** Modifier un créneau existant  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

### Description  
En tant que Tuteur, je veux pouvoir modifier un créneau existant (horaires, responsable) afin d’adapter le planning aux imprévus.  

### Critères d’acceptation  
- Le tuteur peut modifier un créneau enregistré.  
- Les nouvelles informations remplacent les anciennes et sont appliquées immédiatement.  
- Les notifications sont adaptées au nouveau responsable.  

**Priorité :** Moyenne  

---

## US-204 – Suppression d’un créneau planifié

**Code unique :** US-204  
**Titre :** Supprimer un créneau existant  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

### Description  
En tant que Tuteur, je veux pouvoir supprimer un créneau planifié devenu inutile afin de simplifier l’organisation.  

### Critères d’acceptation  
- Le tuteur peut supprimer un créneau depuis l’interface de planning.  
- Après confirmation, le créneau disparaît et ne génère plus de notifications.  

**Priorité :** Moyenne  

---

## US-205 – Notification et confirmation de relais

**Code unique :** US-205  
**Titre :** Notifications et confirmation de prise de relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

### Description  
En tant que membre désigné, je veux recevoir une notification et pouvoir confirmer ma prise de relais afin d’assurer la traçabilité.  

### Critères d’acceptation  
- Le membre désigné reçoit une notification sur son appareil.  
- Il peut appuyer sur “Je prends le relais” pour confirmer.  
- Les autres membres voient immédiatement qui est responsable en cours de garde.  

**Priorité :** Élevée  

---

## US-206 – Indicateur de statut en temps réel

**Code unique :** US-206  
**Titre :** Voir le responsable actif en temps réel  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

### Description  
En tant que membre de la famille, je veux voir à tout moment qui est le responsable actuel de la garde, afin d’avoir une visibilité claire.  

### Critères d’acceptation  
- Un indicateur visible (par exemple une bannière ou un encadré dans l’app) affiche le nom du responsable actif.  
- L’information se met à jour en temps réel dès qu’un relais est confirmé.  
- L’indicateur est visible par tous les membres autorisés.  

**Priorité :** Moyenne  

---

## US-207 – Transfert volontaire du relais

**Code unique :** US-207  
**Titre :** Transférer volontairement un relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Moyenne  

### Description  
En tant que membre responsable, je veux pouvoir transférer volontairement mon relais à un autre membre disponible, afin de gérer un imprévu.  

### Critères d’acceptation  
- Le membre peut cliquer sur “Transférer le relais”.  
- Il choisit un autre membre disponible dans la liste.  
- Le nouveau membre reçoit une notification et confirme sa prise.  
- L’indicateur de statut bascule immédiatement.  

**Priorité :** Moyenne  

---

## US-208 – Relais automatique en cas de non-réponse

**Code unique :** US-208  
**Titre :** Alternance automatique en cas de non-réponse  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Élevée  

### Description  
En tant qu'utilisateur, je souhaite transférer automatiquement la responsabilité à un autre membre si le responsable désigné ne répond pas dans un délai donné, afin de garantir une continuité de surveillance.  

### Critères d’acceptation  
- Si pas de réponse sous X secondes, le relais est transféré au membre suivant.  
- Ce nouveau membre reçoit immédiatement une notification.  
- L’historique conserve la trace de l’escalade.  

**Priorité :** Élevée  

---

## US-209 – Suivi Historique des Tours de Garde

**Code unique :** US-209  
**Titre :** Historique des gardes et relais  
**Epic associé :** Planification et Suivi des Tours de Garde  
**Valeur pour le client :** Faible  

### Description  
En tant qu’utilisateur, je veux consulter l’historique des gardes afin d’analyser la répartition et suivre les prises de relais, escalades ou transferts.  

### Critères d’acceptation  
- Le tuteur peut voir l’historique avec date, membre, type de relais (planifié, relais automatique, transfert volontaire).  
- L’historique peut être filtré par période et par membre.  
- Les escalades et transferts sont visibles.  

**Priorité :** Faible  
