
## **Objectif**
Garantir une organisation fluide et sans faille de la surveillance du bébé, en offrant deux modes de fonctionnement : un mode **planifié** pour une organisation anticipée, et un mode **relais** simple et automatique pour une utilisation sans configuration. Ce système vise à éliminer les confusions, les oublis et les doublons, pour que chacun sache précisément qui est en charge à tout moment.

## **Description**
Cette Epic couvre l'ensemble du processus de garde, de la planification à l'exécution en temps réel. Elle propose deux modes opératoires :
1.  **Mode Planifié :** Pour une organisation rigoureuse. Les parents définissent un planning des tours de garde (qui est responsable et à quel créneau).
2.  **Mode Relais (par défaut) :** Pour une simplicité immédiate. En l'absence de créneaux planifiés, l'appareil fonctionne sur un principe d'alternance simple à chaque alerte.

Un système intelligent de notifications, de confirmations et de relais automatiques assure le bon déroulement du mode actif.

### **Fonctionnalités principales**

#### 1. Modes de Fonctionnement
*   **Mode Relais (Défaut) :**
    *   **Activation :** Fonctionne automatiquement lorsqu'aucun créneau de garde n'est défini dans le planning.
    *   **Comportement :** À la première alerte significative (ex: pleurs du bébé), le système désigne un premier responsable. Une fois l'alerte traitée, le relais est automatiquement passé à la personne suivante dans la liste des responsables pour l'alerte suivante. C'est un mode de bascule simple et alterné, idéal pour une utilisation immédiate sans configuration.
*   **Mode Planifié :**
    *   **Activation :** Lorsque des créneaux de garde sont définis dans le planning interactif.
    *   **Comportement :** Le système suit scrupuleusement le planning. La personne désignée pour le créneau en cours est notifiée et est la seule à recevoir les alertes.

#### 2. Planification Interactive (Mode Planifié)
*   **Création et gestion du planning :** Les parents peuvent définir les créneaux de garde (ex: Lundi, de 20h à 00h : Parent A ; de 00h à 04h : Parent B) sur une vue calendaire ou horaire.
*   **Modification flexible :** Chaque utilisateur peut ajuster ses propres créneaux en fonction de ses disponibilités, sous réserve de validation pour éviter les conflits.
*   **Visualisation du statut actuel :** L'application affiche en permanence de manière très visible la personne actuellement responsable de la garde.

#### 3. Processus de Prise de Relais
*   **Notification :** La personne désignée (par le mode relais ou le mode planifié) reçoit une alerte sur son application et/ou son babyphone.
*   **Confirmation :** La prise de relais peut nécessiter une action positive de l'utilisateur (ex: appui sur "Je prends le relais") pour une gestion rigoureuse en mode planifié. Cette étape peut être simplifiée ou implicite en mode relais.
*   **Indicateur de statut :** Une fois le relais actif, un indicateur visuel (ex: LED verte sur le babyphone, bannière dans l’application) signale à tous que la personne est officiellement en charge. Les notifications audio (pleurs) du bébé sont alors routées exclusivement vers elle.

#### 4. Gestion des Exceptions et Sécurité
*   **Prise de relais volontaire :** À tout moment, un membre autorisé peut proposer de reprendre le relais (ex: en cas d'insomnie), déclenchant un transfert manuel sécurisé.
*   **Escalade automatique en cas de non-réponse :**
    *   Si la personne désignée ne répond pas à une alerte dans un délai configuré, le relais est automatiquement et immédiatement transféré à la personne suivante, qui est alertée. Cette règle s'applique dans les deux modes de fonctionnement.