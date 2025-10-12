# 7. Méthodologie

## A. Bonnes pratiques, outils de communication, sécurité

**Bonnes pratiques de développement :**
- Revue de code systématique avant merge
- Tests unitaires pour les services et hooks
- Documentation des composants complexes
- Validation des données côté client et serveur
- Gestion centralisée des erreurs

**Outils de communication :**
- Discord pour la communication quotidienne
- GitHub Projects pour le suivi des tâches
- Réunions de synchronisation hebdomadaires
- Documentation technique sur le wiki GitHub

**Sécurité :**
- Variables d'environnement pour les clés API
- Validation des inputs utilisateur
- Permissions d'accès aux fonctionnalités
- Stockage sécurisé des données sensibles

## B. Organisation du code et linter

### **Architecture du projet :**

```
GentleBaby3000/
├── app/                    # Routing Expo (file-based routing)
│   ├── (tabs)/            # Navigation par onglets
│   ├── *Route/            # Routes sur un thème 
│   ├── _layout.tsx        # Layout racine
│   └── index.tsx          # Page d'accueil
├── src/                   # Code métier
│   ├── components/        # Composants réutilisables
│   ├── screens/           # Composants d'écran
│   ├── hooks/             # Custom React hooks
│   ├── models/            # Types TypeScript
│   ├── services/          # API, Firebase, logique métier
│   └── utils/             # Helpers, validators
└── config/                # Configuration (Firebase, etc.)
```

**Rôles des dossiers :**
- `app/` : Routing uniquement, suivant la convention Expo Router
- `src/` : Toute la logique métier et les composants
- `src/components/` : Composants UI réutilisables
- `src/screens/` : Écrans complets liés aux routes
- `src/hooks/` : Logique réutilisable avec état
- `src/models/` : Définitions TypeScript et interfaces
- `src/services/` : Communication API, Firebase, logique métier
- `src/utils/` : Fonctions utilitaires et helpers
- `config/` : Configuration externe (Firebase, etc.)


### Linter

Le linting est un processus essentiel qui analyse statiquement notre code pour détecter les erreurs potentielles, assurer la cohérence du style et appliquer les bonnes pratiques. Dans un projet d'équipe comme GentleBaby3000, il garantit que :

- Tous les développeurs écrivent du code cohérent
- Les erreurs courantes sont détectées avant l'exécution
- La base de code reste maintenable et professionnelle
- Les revues de code sont plus efficaces

#### Configuration ESLint

**Architecture de la Configuration**

Notre configuration ESLint est structurée en plusieurs couches :

1. Règles JavaScript de base
2. Configuration React/JSX
3. Règles React Hooks
4. Support TypeScript (si utilisé)
5. Règles de style de code
6. Fichiers ignorés (build, node_modules, etc.)

Cette configuration s'adapte automatiquement à notre version de React, évitant les warnings inutiles.

**Support Multi-langage :**
- JavaScript standard (.js, .jsx)
- TypeScript (.ts, .tsx) avec fallback
- JSX pour tous les composants React Native

#### Bonnes Pratiques Générales

| Règle | Niveau | Impact |
|-------|--------|---------|
| `no-console` | Warning | Évite les logs accidentels en production |
| `no-unused-vars` | Warning | Élimine le code mort |
| `prefer-const` | Error | Code plus prévisible |
| `no-var` | Error | Utilisation moderne de let/const |

**Exemple concret :**
```javascript
// AVANT - Problèmes potentiels
var name = "John";
console.log("Debug message");
let unusedVariable = 42;

// APRÈS - Code propre
const name = 'John';
// Les logs de debug sont éliminés
```

#### Règles de Style Cohérent

| Règle | Configuration | Avantage Équipe |
|-------|---------------|-----------------|
| `quotes` | Guillemets simples | Uniformité visuelle |
| `semi` | Points-virgules obligatoires | Évite les bugs ASI |
| `indent` | 2 espaces | Indentation cohérente |
| `comma-dangle` | Virgules finales | Meilleures diffs Git |

**Impact sur les merges :**
```javascript
// Les virgules finales réduisent les conflits
const user = {
  name: 'John',
  age: 30, // Virgule finale
};
// Ajout facile sans modifier la ligne précédente
```

#### Règles React/React Native Spécifiques

**Sécurité et Stabilité :**
- `react/jsx-key` : Évite les bugs de rendu de listes
- `react/no-direct-mutation-state` : Garantit le bon fonctionnement de React
- `react/no-deprecated` : Bloque l'utilisation d'APIs obsolètes

**Qualité des Composants :**
- `react/display-name` : Meilleur debugging des erreurs
- `react/require-render-return` : Détecte les composants cassés

**Validation JSX :**
- `react/jsx-no-undef` : Détecte les composants mal importés
- `react/no-unknown-property` : Prévient les erreurs de props

**Exemple de protection :**
```javascript
// ESLint détecte ces problèmes AVANT l'exécution :
<View>
  {items.map(item => <Text>{item.name}</Text>)} // Missing key
  <MyUndeclaredComponent /> // Composant non importé
  <Text class="title">Hello</Text> // Prop inconnue (devrait être style)
</View>
```

### Intégration Husky

**Automatisation des Vérifications**

**Pre-commit Hooks :**
```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix"]
  }
}
```

**Workflow Automatisé :**
```
Développeur commit → Husky déclenche → ESLint vérifie → Correction auto → Commit validé
```

**Avantages pour l'Équipe :**
1. Qualité garantie : Impossible de committer du code non linté
2. Corrections automatiques : ESLint fixe automatiquement certains problèmes
3. Feedback immédiat : Les erreurs sont montrées avant le commit
4. Économie de temps : Moins de bugs à debugger plus tard

## Impact sur l'Équipe

**Pour les Développeurs :**
- Standardisation : Toute l'équipe suit les mêmes conventions
- Focus sur la logique : Moins de temps passé sur les discussions de style
- Détection précoce : Les erreurs sont catchées immédiatement
- Guide intégré : ESLint sert de mentor automatique
- Apprentissage accéléré : Bonnes pratiques appliquées naturellement
- Intégration rapide : Code conforme dès le premier jour

**Pour le Lead Technique :**
- Maintenabilité : Codebase cohérente et professionnelle
- Réduction de la dette technique : Problèmes détectés tôt
- Revues de code efficaces : Focus sur l'architecture, pas le style

**Pour le Workflow :**
1. Développement : ESLint en temps réel dans VS Code
2. Pre-commit : Vérification automatique via Husky
3. CI/CD : Vérification finale dans la pipeline

#### Métriques de Qualité

**Ce Que Nous Tentons de Mesurer :**
- Erreurs de linting : Problèmes bloquants
- Warnings : Améliorations possibles
- Couverture : Pourcentage de fichiers lintés
- Performance : Temps d'exécution du linting

**Objectifs à 3 Mois :**
- 0 erreur de linting en master
- < 10 warnings sur l'ensemble du projet
- Temps moyen < 10s pour le linting complet

## C. Utilisation de Git

**GitFlow**

Une architecture plus complexe mais beaucoup plus structurée. Les développeurs travaillent sur des features puis mergent leurs branches sur **develop** où on teste la compatibilité. La branche **main** reste toujours stable pour la production. Utilise également des branches **release** (pour préparer les versions) et **hotfix** (pour corriger rapidement la production).

**Avantages :**
- Architecture robuste et très structurée
- Branche main toujours stable
- Excellent contrôle de la qualité
- Idéal pour des projets complexes nécessitant de la stabilité

**Inconvénients :**
- Architecture complexe à mettre en place
- Peut ralentir le rythme de développement
- Plus lourd pour de petites équipes ou projets simples

Source : https://www.cristal.univ-lille.fr/TPGIT/workflows/

## D. Organisation des échanges et rythme des réunions

**Réunions de synchronisation :**
- Réunion hebdomadaire d'équipe : Point sur l'avancement et blocages
- Revue de code : Au fur et à mesure des pull requests
- Rétrospective sprint : Amélioration continue des processus

**Communication asynchrone :**
- Discord pour les questions rapides
- GitHub Issues pour le suivi des bugs et features
- Documentation partagée sur le wiki

**Rythme de développement :**
- Sprints de 2 semaines
- Revue en fin de sprint
- Planification du sprint suivant
- Déploiements en fonction des milestones