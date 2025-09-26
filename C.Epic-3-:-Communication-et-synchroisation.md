## Objectif

Assurer une coordination claire et immédiate entre responsables : savoir qui a le relais, échanger rapidement pendant le tour, confirmer la prise de poste, et éviter les trous de garde.

## Description
La fonctionnalité met à disposition un espace de coordination entre responsables : le statut de relais est visible en temps réel dans l’application (peut-être directement sur le babyphone via une LED verte)
La prise de relais suit une double confirmation (“Je prends” puis “Je suis en poste”), avec synchronisation immédiate chez les deux responsables. À tout moment, l’autre parent peut reprendre volontairement le relais (ex. insomnie, indisponibilité).
En l’absence de réaction lors d’un pleur,si aucune prise en charge n’a lieu à l’issue du délai paramétré (ex. ~5 minutes),le relais est transféré automatiquement à l’autre parent, qui reçoit immédiatement l’alerte.Tout accusé de réception (ACK) coupe simultanément toutes les alertes et met à jour l’état sur tous les appareils.

## Fonctionnement

* Confirmation de relais : le parent qui prend la garde appuie sur « Je prends », puis confirme « Je suis en poste ». Une fois confirmé, la bannière et la LED verte s’activent pour ce parent.

* Prise volontaire : à tout moment, l’autre responsable peut demander à « reprendre le relais » (ex. insomnie, maladie du parent en poste). Après validation, le relais se transfère immédiatement et l’indicateur passe à son nom.

* Escalade automatique : si le bébé pleure et qu’aucun accusé/prise en charge n’est reçu du responsable en poste dans un délai configurable (ex. ±5 minutes), le relais est transféré automatiquement à l’autre responsable, qui est alerté pour intervenir.