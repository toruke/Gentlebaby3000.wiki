# 7. Méthodologie
## A. Bonnes pratiques, outils de communication, sécurité
## B. Organisation du code et linter
# C. Utilisation de Git

## Explication

**Par rapport à cette ressource : https://www.cristal.univ-lille.fr/TPGIT/workflows/**

*Nous voyons différentes méthodes intéressantes pour notre projet. J'en retiens 2 pour le moment :*
***GitHub Flow & GitFlow***

---

## GitHub Flow

Permet une architecture simple : on a une branche main et les différents développeurs travaillent sur leurs features. Quand la feature est terminée, ils pushent sur le main qui est directement mis en déploiement et testé si on utilise un CI/CD. S'il y a des erreurs, cela pourrait être problématique.

### Avantages :
- Architecture simple 
- Facile pour un projet simple en groupe  

### Inconvénients :
- Logiciel potentiellement non fonctionnel 
- Plus dur à maintenir dans le temps 

---

## GitFlow

Une architecture plus complexe mais beaucoup plus structurée, presque impossible à casser. Mise à jour fonctionnelle sur le main. Les développeurs travaillent sur des features mais mergent leurs branches sur le dev où on teste la compatibilité des différentes features.

### Avantages :
- Architecture robuste
- Facile à maintenir dans le temps 
- Pour des projets qui ont besoin de structure

### Inconvénients :
- Architecture complexe 
- Structure importante nécessaire
## D. Organisation des échanges et rythme des réunions