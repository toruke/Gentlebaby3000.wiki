# 12. DevOps - CI/CD - Outils

## Automatisations (tests, déploiement…)
Dans le cadre de notre projet, nous utilisons des outils d’automatisation pour :
- **Exécuter des tests** automatiquement.
- **Scanner les vulnérabilités** de sécurité.
- **Déployer** le code de manière fiable et répétable.

---

## Outils utilisés

### GitHub Actions
Nous utilisons **GitHub Actions** comme principal outil de **CI/CD** (Intégration Continue / Déploiement Continu) pour notre projet. GitHub Actions permet d’automatiser des tâches comme les tests, les scans de sécurité, et les déploiements, directement depuis notre dépôt GitHub.

#### **Pourquoi GitHub Actions ?**
- **Intégration native** avec GitHub.
- **Gratuit** pour les dépôts publics et privés (avec un quota généreux).
- **Flexible** : Permet de créer des workflows personnalisés pour répondre à nos besoins spécifiques.

---

### Trivy : Scanner de vulnérabilités
**Trivy** est un outil de **scan de vulnérabilités** que nous avons intégré à notre pipeline CI/CD. Il permet de détecter les **dépendances vulnérables** dans notre projet (comme les packages npm vulnérables aux attaques), ainsi que les **fichiers de configuration** (comme les règles Firestore ou Firebase).

#### **Pourquoi Trivy ?**
- **Simple à utiliser** : Intégration facile avec GitHub Actions.
- **Complet** : Scanne les dépendances, les images Docker, et les fichiers de configuration.
- **Rapide** : Fournit des résultats clairs et exploitables.

---

## **Intégration de Trivy avec GitHub Actions**

### **Fichier de workflow**
Pour automatiser les scans de vulnérabilités, nous avons créé un fichier YAML situé dans :
`.github/workflows/trivy-scan.yml`

Voici son contenu et ses explications :

````yaml
name: Trivy Security Scan
on: [push, pull_request]  

jobs:
  security-scan:  
    runs-on: ubuntu-latest  

    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm install

      - name: Run Trivy for dependencies
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'          
          scan-ref: '.'            
          format: 'table'          
          exit-code: '1'           
          severity: 'CRITICAL,HIGH' 
          ignore-unfixed: true    

      - name: Check if firestore.rules exists
        id: check_firestore_rules
        run: |
          if [ -f "firestore.rules" ]; then
            echo "exists=true" >> \$GITHUB_OUTPUT
          else
            echo "exists=false" >> \$GITHUB_OUTPUT
          fi

      - name: Run Trivy for Firestore rules
        if: steps.check_firestore_rules.outputs.exists == 'true'
        run: trivy config firestore.rules

      - name: Check if firebase.json exists
        id: check_firebase_json
        run: |
          if [ -f "firebase.json" ]; then
            echo "exists=true" >> \$GITHUB_OUTPUT
          else
            echo "exists=false" >> \$GITHUB_OUTPUT
          fi

      
      - name: Run Trivy for Firebase config
        if: steps.check_firebase_json.outputs.exists == 'true'
        run: trivy config firebase.json
````

### **Explications détaillées**

#### **1. Déclenchement du workflow**

- **`on: [push, pull_request]`** : Le workflow s’exécute automatiquement à chaque **push** ou ouverture de **pull request**.

---

#### **2. Job `security-scan`**

- **`runs-on: ubuntu-latest`** : Le job s’exécute sur une machine virtuelle **Ubuntu** (fournie par GitHub).

---

#### **3. Étapes du workflow**

|Étape|Description|
|---|---|
|**`actions/checkout@v4`**|Récupère le code du dépôt GitHub.|
|**`npm install`**|Installe les dépendances npm du projet.|
|**`aquasecurity/trivy-action@master`**|Scanne les vulnérabilités avec Trivy.|
|**Vérification des fichiers**|Vérifie si `firestore.rules` et `firebase.json` existent.|
|**Scan des fichiers de configuration**|Scanne les fichiers de configuration Firebase avec Trivy.|

---

#### **4. Paramètres de Trivy**

Voici les paramètres utilisés pour le scan des dépendances :

|Paramètre|Description|
|---|---|
|**`scan-type: 'fs'`**|Scanne le système de fichiers (dossiers et fichiers du projet).|
|**`scan-ref: '.'`**|Scanne le répertoire courant.|
|**`format: 'table'`**|Affiche les résultats sous forme de tableau.|
|**`exit-code: '1'`**|Échoue si des vulnérabilités critiques sont trouvées.|
|**`severity: 'CRITICAL,HIGH'`**|Ne rapporte que les vulnérabilités critiques ou élevées.|
|**`ignore-unfixed: true`**|Ignore les vulnérabilités sans correctif disponible.|

**Équivalent en ligne de commande :**

`trivy fs --format table --exit-code 1 --severity CRITICAL,HIGH --ignore-unfixed .`

---

#### **5. Vérification des fichiers de configuration**

- **Pourquoi ?** Nous vérifions d’abord si les fichiers `firestore.rules` et `firebase.json` existent avant de les scanner. Cela évite les erreurs si ces fichiers ne sont pas présents dans le projet.
    
- **Comment ?**
    
    - Une étape vérifie l’existence du fichier avec une commande shell (`if [ -f "fichier" ]`).
    - Si le fichier existe, une étape suivante scanne le fichier avec Trivy.

---

## **Qu’est-ce qu’un workflow GitHub Actions ?**

Un **workflow** est un script automatisé qui s’exécute à des moments précis, par exemple :

- Quand on fait un `git push`.
- Quand on ouvre une `pull request`.

**Processus :**

1. GitHub détecte l’événement (ex: `push`).
2. GitHub lance une **machine virtuelle** (_runner_).
3. Le workflow est exécuté sur cette machine.
4. Les résultats sont affichés dans l’onglet **Actions** du dépôt.

---

## **Résumé des avantages**

- **Automatisation** : Les scans de sécurité sont exécutés automatiquement.
- **Sécurité** : Détection précoce des vulnérabilités.
- **Intégration** : Tout est visible directement dans GitHub.


---
## Ressources utiles

### GitHub Actions

| Ressource | Description |
|-----------|-------------|
| **[GitHub Actions Quickstart](https://docs.github.com/en/actions/get-started/quickstart)** | Guide de démarrage rapide pour créer ton premier workflow. |
| **[Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)** | Documentation complète sur la syntaxe des fichiers YAML. |
| **[Contexts and expressions](https://docs.github.com/en/actions/learn-github-actions/contexts)** | Explications sur les conditions (`if`), variables et contextes. |
| **[Secrets in GitHub Actions](https://docs.github.com/en/actions/security-guides/encrypted-secrets)** | Comment gérer les informations sensibles (clés API, tokens). |

---

### Trivy

| Ressource | Description |
|-----------|-------------|
| **[Trivy Documentation](https://aquasecurity.github.io/trivy/)** | Guide officiel pour installer et utiliser Trivy. |
| **[Vulnerability Scanning](https://aquasecurity.github.io/trivy/latest/docs/scanner/vulnerability/)** | Détails sur les scans de vulnérabilités (FS, Docker, IaC). |
| **[Trivy GitHub Action](https://github.com/aquasecurity/trivy-action)** | Documentation de l'action GitHub pour Trivy. |
| **[Trivy CLI Examples](https://aquasecurity.github.io/trivy/latest/docs/usage/scanning/)** | Exemples de commandes pour scanner des projets ou images Docker. |

---

### Sécurité et DevOps

| Ressource | Description |
|-----------|-------------|
| **[OWASP CI/CD Security](https://owasp.org/www-project-proactive-controls/v3/en/c8-security-misconfiguration)** | Bonnes pratiques pour sécuriser les pipelines CI/CD. |
| **[npm Security](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities)** | Auditer et corriger les vulnérabilités dans les dépendances npm. |
| **[Firebase Security Rules](https://firebase.google.com/docs/rules/basics)** | Guide pour écrire des règles de sécurité Firestore sécurisées. |

---

### Automatisation et Tests

| Ressource | Description |
|-----------|-------------|
| **[Testing with GitHub Actions](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs)** | Automatiser les tests dans un projet Node.js. |
| **[Snyk GitHub Action](https://github.com/snyk/actions)** | Intégrer Snyk pour scanner les vulnérabilités (alternative à Trivy). |

---

### Outils complémentaires

| Ressource | Description |
|-----------|-------------|
| **[Dependabot](https://docs.github.com/en/code-security/dependabot)** | Mises à jour automatiques des dépendances vulnérables. |
| **[SonarQube with GitHub Actions](https://docs.sonarqube.org/latest/analysis/github-integration/)** | Analyse statique du code pour détecter bugs et vulnérabilités. |


