# 7. Méthodologie
## A. Bonnes pratiques, outils de communication, sécurité
## B. Organisation du code et linter
# C. Utilisation de Git
# C. Utilisation de Git

## Explication

**Par rapport à cette ressource : https://www.cristal.univ-lille.fr/TPGIT/workflows/**

*Nous voyons différentes méthodes intéressantes pour notre projet. J'en retiens 2 pour le moment :*
***GitHub Flow & GitFlow***

---

## GitHub Flow

Permet une architecture simple : on a une branche main et les différents développeurs travaillent sur leurs features. Quand la feature est terminée, ils créent une **Pull Request** pour merger sur le main qui est directement mis en déploiement. Les tests automatisés (CI/CD) sont **essentiels** car sans eux, le risque de casser la production est élevé.

### Avantages :
- Architecture simple et rapide
- Facile pour un projet simple en groupe
- Déploiement continu et feedback rapide
- Adapté aux équipes agiles avec bonne couverture de tests

### Inconvénients :
- Logiciel potentiellement non fonctionnel si tests insuffisants
- Plus risqué sans CI/CD robuste
- Nécessite une équipe expérimentée

---

## GitFlow

Une architecture plus complexe mais beaucoup plus structurée. Les développeurs travaillent sur des features puis mergent leurs branches sur **develop** où on teste la compatibilité. La branche **main** reste toujours stable pour la production. Utilise également des branches **release** (pour préparer les versions) et **hotfix** (pour corriger rapidement la production).

### Avantages :
- Architecture robuste et très structurée
- Branche main toujours stable
- Excellent contrôle de la qualité
- Idéal pour des projets complexes nécessitant de la stabilité

### Inconvénients :
- Architecture complexe à mettre en place
- Peut ralentir le rythme de développement
- Plus lourd pour de petites équipes ou projets simples

---

## Recommandation

Le choix dépend du contexte :
- **GitHub Flow** : équipes agiles, projets simples, CI/CD robuste
- **GitFlow** : projets complexes, équipes importantes, stabilité prioritaire
## D. Organisation des échanges et rythme des réunions