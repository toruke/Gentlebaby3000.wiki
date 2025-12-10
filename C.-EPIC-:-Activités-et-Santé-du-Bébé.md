## Description
Le gestionnaire de tâches permet aux **Tuteurs et Membres** de suivre en temps réel les actions effectuées pour le **bébé** (biberon, change, sieste, etc.) et d’être alertés si une tâche importante est en retard ou oubliée. Chaque tâche récurrente (ex. : biberon toutes les 3 heures) est automatiquement reprogrammée après validation, en fonction des intervalles configurés. Ce système garantit une continuité des soins et une communication transparente entre les **Membres**, surtout lors des relais de garde.

### **Fonctionnalités principales :**

- **Liste des tâches par tour de garde** : Chaque **Membres** dispose d’une liste des tâches à accomplir, avec la possibilité de cocher celles réalisées. L’heure de la prochaine occurrence est calculée automatiquement (ex. : si un biberon est donné à 18h avec un intervalle de 3h, le prochain est planifié à 21h).
- **Alertes intelligentes** : Si une tâche n’est pas validée dans un délai défini (configurable), une alerte est envoyée au parent de garde, puis relayée à l’autre parent en cas d’absence de réponse.

## Application
L’application centralise la gestion des tâches et leur suivi.

#### **Tableau des tâches**
- Affichage en temps réel des tâches à réaliser, avec indication de la prochaine occurrence, classées par heure (les tâches les plus urgentes en premier).
- Historique des tâches accomplies, avec filtres éventuels par date, type (biberon, change, etc.) ou parent responsable. Possibilité de consulter les intervalles de temps.
- Configuration des intervalles : Les parents définissent la fréquence des tâches récurrentes (exemple: biberon toutes les 3h).

#### **Notifications et alertes :**
- Alertes visuelles (!Gros caractères) et sonores pour les tâches urgentes, avec option éventuelle de rappel.
- Transmission automatique des alertes non traitées au second parent après un délai configurable.
- Recalcul automatique : lorsqu'une tâche est validée, le système ajuste la planification suivante.
- Synchronisation chez toutes les nounous: la validation d’une tâche via met à jour sur tous les appareils.

## Objectifs

Centraliser et suivre les tâches liées aux soins du bébé, en permettant aux parents de noter, consulter et gérer les actions réalisées pendant chaque tour de garde. Le système propose une planification automatique des tâches récurrentes (ex. : biberons, changes) en fonction d’intervalles prédéfinis, pour éviter les oublis et optimiser l’organisation.


- **Génération automatique des tâches** basée sur la configuration de la gestion du compte et le tour de garde en cours.
- **Interface de suivi ("checklist")** pour valider les activités (biberon, change, sieste, médicament...).
- **Recalcul automatique** des prochaines occurrences après validation.
- **Alertes pour les tâches critiques** non validées (ex: biberon en retard).
- **Historique et visualisation des données** (heures de repas, durée de sommeil, etc.) avec filtres par date et type d'activité.

---

## Liste des US 

### **US-301 - Créer une tâche**
**Informations générales**
- **Code unique :** US-301
- **Titre :** Créer des tâches de soins pour le bébé
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Élevée

**Description**
En tant que Tuteur je souhaite pouvoir Créer des taches lié au bébé afin de me rappeler quand elles doivent être réalisés.

En cliquant sur le bouton "Créer tache" (un gros bouton vert avec un logo "+"), une interface apparait avec un formulaire où on pourra créer des taches avec les paramètre nom, logo, membres associé et types de taches. Les type de tâches sont définies selon trois types :
- **Occurrente de temps** : Toutes les X heures ou minutes, avec heure d'occurrence et date heure d'initialisation (temps actuel par défaut)
- **Temporel** : À des heures fixes (ex: à 17h peut importe le jour) avec heure d'activation et date d'initialisation
- **Évènementiel** : Actions ponctuelles à noter (ex: bébé à fait caca)

**Critères d'acceptation**
- **Scénario tâche récurrente** : Étant donné que je suis Tuteur, lorsque je crée une tâche "biberon" récurrente toutes les 6 heures avec moi-même comme responsable, alors le système programme des alertes toutes les 6 heures et des rappels toutes les 5 minutes tant que non validée
- **Scénario tâche temporelle** : Étant donné que je suis Tuteur, lorsque je crée une tâche "coucher le bébé" avec rappels à 13h et 19h, alors le système génère des notifications quotidiennes à ces heures
- **Scénario tâche événementielle** : Étant donné que je suis Tuteur, lorsque je crée une tâche "selles" événementielle, alors je peux noter des commentaires et une évaluation de 0 (aucun problème) à 5 (grave) à chaque occurrence

**Analyse technique**
- Modèle de données avec champs : type_tache, intervalle, heures_fixes, membres_responsables
- Service de calcul des occurrences pour les tâches récurrentes
- Système de gestion des timezones
- Interface avec sélection par type de tâche

**Décomposition en sous-tâches**
1. Formulaire de création de tâche avec onglets par type
2. Composant sélection d'intervalle pour tâches récurrentes
3. Composant sélection d'heures multiples pour tâches temporelles
4. Service de sauvegarde et calcul des occurrences
5. Validation des paramètres temporels

**Estimation de la complexité :** 13 points

---

### **US-302 - Modifier une tâche**
**Informations générales**
- **Code unique :** US-302
- **Titre :** Modifier les paramètres d'une tâche existante
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Élevée

**Description**
En tant que Tuteur, je veux pouvoir modifier une tache du gestionnaire des taches afin de l'adapter au changement d'état du bébé ou des membres de la Famille.

On veut pouvoir modifier les taches du gestionnaire de taches pour l'adapter aux changement du bébé. Les modifications possibles incluent le logo associé, le nom, l'occurrence, le type d'alerte et le type de tache (évènementiels/occurrente/temporel). Un bouton de gros crayon orange permet d'accéder à une interface de modification des champs de la tache avec options de confirmation ou annulation des changements.

**Critères d'acceptation**
- **Scénario adaptation surveillance** : Étant donné que l'enfant n'est plus malade, lorsque je modifie l'occurrence de la tâche "température" de 1h à 3h, alors le système ajuste les notifications selon le nouvel intervalle
- **Scénario correction erreur** : Étant donné que j'ai fait une erreur lors de la création, lorsque je modifie les paramètres incorrects, alors la tâche est mise à jour avec la configuration corrigée
- **Scénario changement type** : Étant donné que mes besoins évoluent, lorsque je change le type d'une tâche (ex: de temporel à récurrent), alors l'interface s'adapte avec les champs appropriés

**Analyse technique**
- API PATCH pour mise à jour partielle des tâches
- Recalcul des occurrences futures après modification
- Gestion des modifications en conflit
- Interface pré-remplie avec données existantes

**Décomposition en sous-tâches**
1. Page d'édition de tâche avec formulaire pré-rempli
2. API de modification PATCH /api/tasks/{id}
3. Service de recalcul des occurrences
4. Modal de confirmation des modifications
5. Gestion des erreurs de validation

**Estimation de la complexité :** 5 points

---

### **US-303 - Activer/désactiver une tâche**
**Informations générales**
- **Code unique :** US-303
- **Titre :** Gérer l'état actif/inactif des tâches
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Moyenne

**Description**
En tant que Tuteur je souhaite désactiver une tache du gestionnaire de tache afin d'adapter les changement liés au bébé.

Il faut pouvoir désactiver une tache du gestionnaire de tache pour permettre aux Tuteurs d'adapter leur organisation. Dans le gestionnaire, certaines taches sont actives et d'autres non - leur configuration est conservée mais n'opère pas dans le système. Cela permet de réactiver rapidement des configurations existantes sans avoir à les recréer.

**Critères d'acceptation**
- **Scénario désactivation préventive** : Étant donné que le bébé n'est plus malade, lorsque je désactive la tâche "surveillance maladie", alors elle conserve sa configuration mais ne génère plus de notifications
- **Scénario réactivation rapide** : Étant donné que le bébé est retombé malade, lorsque je réactive la tâche "surveillance maladie", alors elle fonctionne immédiatement avec sa configuration d'origine
- **Scénario visibilité statut** : Étant donné que je consulte la liste des tâches, lorsque certaines sont désactivées, alors leur apparence visuelle indique clairement leur statut inactif

**Analyse technique**
- Champ "actif" booléen dans le modèle Task
- Filtrage des tâches inactives dans les requêtes
- Mise à jour en temps réel du statut
- Indicateurs visuels différenciés (couleur, opacité)

**Décomposition en sous-tâches**
1. Toggle actif/inactif dans la liste des tâches
2. API de changement de statut PUT /api/tasks/{id}/status
3. Filtrage automatique des tâches inactives
4. Indicateurs visuels de statut inactif
5. Notification de changement de statut

**Estimation de la complexité :** 3 points

---

### **US-304 - Supprimer une tâche**
**Informations générales**
- **Code unique :** US-304
- **Titre :** Supprimer définitivement une tâche
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Moyenne

**Description**
En tant que Tuteur je souhaite retirer une tache du gestionnaire de tache afin d'adapter les changement lié aux bébé.

Pouvoir supprimer une tache permet d'organiser son gestionnaire et d'adapter les changements plus radicalement. On peut supprimer les erreurs de configuration ou les tâches devenues définitivement obsolètes. La suppression consiste à accéder aux détails de la tâche, cliquer sur l'option de suppression et confirmer l'opération via un pop-up. Après confirmation, la tâche disparaît définitivement du système.

**Critères d'acceptation**
- **Scénario suppression obsolescence** : Étant donné que j'ai une tâche "crème irritation" devenue inutile, lorsque je la supprime avec confirmation, alors elle est retirée définitivement du gestionnaire
- **Scénario suppression erreur** : Étant donné qu'une tâche "hbnd,kjnh" a été créée par erreur, lorsque je la supprime, alors elle disparaît immédiatement du système
- **Scénario confirmation sécurisée** : Étant donné que j'initie une suppression, lorsque le système affiche un pop-up de confirmation avec le nom de la tâche, alors je dois explicitement confirmer pour procéder

**Analyse technique**
- Stratégie de soft delete avec champ "deleted_at"
- Nettoyage en cascade des occurrences futures
- Conservation de l'historique des validations passées
- API DELETE avec vérifications de sécurité

**Décomposition en sous-tâches**
1. Bouton suppression dans l'interface de détail
2. Modal de confirmation avec affichage du nom
3. API DELETE /api/tasks/{id}
4. Nettoyage des occurrences futures associées
5. Feedback de suppression réussie

**Estimation de la complexité :** 3 points

---

### **US-305 - Notifier et confirmer une tâche**
**Informations générales**
- **Code unique :** US-305
- **Titre :** Système de notifications et validation des tâches
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Élevée

**Description**
En tant que Membre/Tuteur, je souhaite voir et confirmer une tache quand l'occasion s'y prête afin de compléter mon planning.

Pour les taches temporelles ou récurrentes, il faut pouvoir confirmer leur réalisation au moment où l'alerte survient. Après une alerte, un pop-up apparaît dans l'application avec le nom et le logo de la tâche, et un bouton mène vers les détails de son déroulement. Tant que la tâche n'est pas confirmée, un rappel (configurable) apparaît périodiquement jusqu'à validation complète.

**Critères d'acceptation**
- **Scénario notification initiale** : Étant donné qu'une tâche arrive à échéance, lorsque le système détecte l'échéance, alors une notification push avec nom et logo est envoyée
- **Scénario validation détaillée** : Étant donné que je reçois une notification, lorsque je clique pour valider, alors j'accède à un formulaire de saisie des détails (heure réelle, commentaires)
- **Scénario rappel automatique** : Étant donné qu'une tâche n'est pas validée, lorsque le délai de rappel est atteint, alors une nouvelle notification est générée avec affiché l'heure actuel et le temps de retard par rapport à l'heure initial de la tache

**Analyse technique**
- Service de notifications push (Firebase/APNS)
- Système de rappels progressifs avec intervalles configurables
- Stockage des métadonnées de validation (heure réelle, notes)
- Synchronisation temps réel du statut de validation

**Décomposition en sous-tâches**
1. Service d'envoi de notifications push
2. Pop-up de notification avec actions rapides
3. Interface de validation avec formulaire détaillé
4. Système de rappels automatiques configurables
5. API de validation avec mise à jour en temps réel

**Estimation de la complexité :** 8 points

---

### **US-306 - Gestionnaire des tâches** 
**Informations générales**
- **Code unique :** US-306
- **Titre :** Interface de gestion complète des tâches
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Élevée

**Description**
En tant que Tuteur/Membre je souhaite avoir une vue sur la liste des taches configurées dans une interface et des differentes options qui sont disponibles depuis cette interfaces à savoir créer/désactiver/supprimer une tache.

Le gestionnaire des tâches doit offrir une vision complète de toutes les tâches configurées, permettant de voir rapidement l'ensemble des soins programmés pour le bébé. L'interface doit être claire et permettre un accès rapide aux fonctionnalités principales (création, modification, validation, suppression et désactivation ).

**Critères d'acceptation**
- **Scénario vue liste complète** : Étant donné que j'accède au gestionnaire, lorsque la page charge, alors je vois toutes mes tâches avec leurs prochaines occurrences et leurs statuts:
  - terminé: vert
  - en cours: orange
  - en retard: rouge 
- **Scénario tri et filtrage** : Étant donné que j'ai beaucoup de tâches, lorsque j'utilise les filtres par type ou statut, alors la liste s'actualise instantanément
- **Scénario accès rapide** : Étant donné que je suis dans le gestionnaire, lorsque je vois une tâche, alors je peux accéder rapidement à ses actions (modifier, désactiver, valider)

**Analyse technique**
- Composant de liste avec pagination ou scroll infini
- Système de filtrage côté client pour réactivité
- Indicateurs visuels pour statuts et types
- Layout responsive pour mobile/desktop

**Décomposition en sous-tâches**
1. Page principale du gestionnaire de tâches
2. Composant de liste avec cartes de tâches
3. Système de filtrage et tri
4. Indicateurs visuels (statut, type, urgence)
5. Actions contextuelles rapides

**Estimation de la complexité :** 8 points

---

### **US-307 - Vue temporelle des événements** 
**Informations générales**
- **Code unique :** US-307
- **Titre :** Vue chronologique des événements à venir
- **Epic associé :** Activités et Santé du Bébé
- **Valeur pour le client :** Moyenne

**Description**
En tant que Membre/Tuteur je souhaite avoir une vue temporelle sur les évènements à venir triés par ordre dans le temps dans une interface.

Cette vue doit présenter les tâches et événements dans l'ordre chronologique de leur occurrence, offrant une vision claire du déroulement de la journée ou de la semaine. Les tâches sont triées par heure et regroupées par période (matin, après-midi, soir) pour une lecture facile.

**Critères d'acceptation**
- **Scénario tri chronologique** : Étant donné que j'accède à la vue temporelle, lorsque les tâches s'affichent, alors elles sont triées par heure croissante
- **Scénario regroupement périodique** : Étant donné que je consulte la vue, lorsque les tâches sont affichées, alors elles sont groupées par créneaux horaires (matin, après-midi, soir)
- **Scénario indication visuelle** : Étant donné qu'une tâche est en retard, lorsque la vue s'affiche, 
  - les tâches en retard ont un indicateur visuel rouge et seront toujours affiché devant dans la chronologie. 
  - la tache à venir garde la couleur de base (au-delà des 15min par défaut, qui est configurable)
  - la tache à venir qui est dans son créneau d'exécution (15min par défaut et est configurable) sera en orange
  - les taches après la tache à venir, elles, seront grisés

**Analyse technique**
- Algorithme de tri chronologique des occurrences
- Regroupement intelligent par périodes de journée
- Calcul des retards en temps réel
- Composant de timeline ou agenda

**Décomposition en sous-tâches**
1. Composant de vue temporelle/agenda
2. Service de tri chronologique des tâches
3. Algorithme de regroupement par périodes
4. Indicateurs visuels d'état et de retard
5. Navigation entre jours/semaines

```mermaid
graph TD
    %% Styles - Couleurs de fond plus foncées et texte blanc (color:#fff)
    classDef db fill:#8E24AA,stroke:#fff,stroke-width:2px,color:#fff;
    classDef service fill:#F57F17,stroke:#fff,stroke-width:2px,color:#fff;
    classDef logic fill:#005662,stroke:#fff,stroke-width:4px,color:#fff;
    classDef ui fill:#1B5E20,stroke:#fff,stroke-width:2px,color:#fff;

    subgraph Backend
        FB[("Firebase Firestore\n(Collection: family/{id}/tasks)")]:::db
    end

    subgraph "Data Layer"
        TS[("TaskService\n(Récupération brute)")]:::service
    end

    subgraph "Business Logic (Le Cerveau)"
        H[("Hook: useFamilyTimeline\n(Gestion d'état & Refresh)")]:::service
        TLS[("TimelineService\n(Algorithmes de calcul)")]:::logic
    end

    subgraph "UI Layer (Vue)"
        Screen[("PlanningScreen\n(Vue Principale)")]:::ui
        Weather[("WeatherTimelineBar\n(Barre Météo)")]:::ui
        List[("TimelineItemCard\n(Liste Verticale)")]:::ui
    end

    %% Flux - J'ai aussi épaissi les traits pour le contraste
    FB ===>|1. Raw JSON Data| TS
    TS ===>|"2. Liste de Tâches (Array)"| H
    
    H == "3. Envoi Raw Tasks + CurrentTime" ==> TLS
    
    TLS -- "4. Calcul: getNextOccurrence" --> TLS
    TLS -- "5. Calcul: Status (Overdue/Current)" --> TLS
    TLS -- "6. Tri Chronologique" --> TLS
    
    TLS ===>|"7. Liste TimelineItems (Enrichie)"| H
    
    H ===>|8. Provide Data| Screen
    Screen ===>|9. Filter Next 24h| Weather
    Screen ===>|10. Group by Period| List
```

**Estimation de la complexité :** 8 points
