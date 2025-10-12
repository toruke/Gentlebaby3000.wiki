# 4. Intégration
- Explication des aspects "intégration"
- Compétences de la formation impliquées

Notre projet de babyphone intelligent intègre de nombreuses compétences de nos différents cours. À première vue, il se compose principalement de la partie programmation et de la partie électronique mais il y a bien plus.

**1.	Programmation**

Cette partie nous permet de créer l’application qui interagit avec le babyphone, gère le tour de garde et les tâches entre plusieurs utilisateurs. On intégrera aussi la partie testing permettant de vérifier si l’application réagit comme attendu et selon les attendes du client.

**2.	L’électronique**

L'électronique permet de créer le babyphone utilisé pour la communication entre les parents et le bébé. Nous utilisons plusieurs composants électroniques afin de capter, traiter les sons du bébé avant de les transmettre vers le babyphone des parents.

**3.	Gestion de projet**

Grâce à ce cours, nous savons mieux organiser et planifier le travail appliquant des méthodes agiles comme Scrum. L’utilisation de Git nous permet de collaborer efficacement et de maintenir un code commun et cohérent.

**4.	Gestion de données**

Ce cours, nous permet de concevoir la base de données qui servira pour le stockage des données utilisateurs, l’historique des gardes et les tâches effectuées.

**5.	Administration et sécurisation réseau**

Cette partie nous aide à protéger les données des utilisateurs grâce à des mécanismes de chiffrement et de sécurisation des connexions. Elle nous permet aussi d’assurer le déploiement de l’application sur un serveur de manière fiable.

**6.	Traitement de signal**

Ce cours nous permet d’analyser les sons captés par le babyphone. Nous filtrons les fréquences caractéristiques des pleurs du bébé pour alerter au bon moment le parent. 

**7.	Droit et déontologie**

Ces cours garantissent que notre projet respecte les règles d’utilisation, la vie privée et le droit d’auteur. La déontologie nous aide à réfléchir à l’usage responsable et éthique de notre produit.

**8.	Communication**

Communication nous aide à échanger efficacement entre membres de l’équipe, à présenter notre travail lors des démonstrations et à rédiger une documentation claire et professionnelle.

## Explication des aspects "intégration" (IA)

Ton projet de babyphone intelligent implique l'intégration de plusieurs composantes distinctes :

**1. Intégration matériel-logiciel**

- Interface entre les composants électroniques (microphones) et l'application mobile
- Transmission des données audio du matériel vers le logiciel

**2. Intégration multi-plateforme**

- Application mobile (Android/iOS ?)
- Serveur backend pour gérer la communication
- Base de données (Firebase + possiblement PostgreSQL)

**3. Intégration de services**

- Traitement audio en temps réel (capture, compression, transmission)
- Système de notifications/alertes
- Authentification et gestion des utilisateurs (Firebase Auth)
- Stockage cloud pour les enregistrements

**4. Intégration de protocoles**

- Communication en temps réel (WebSockets, WebRTC ?)
- APIs REST pour la gestion des données
- Protocoles de communication entre l'électronique et le serveur

## Compétences de la formation impliquées

**Programmation**

- Développement mobile (React Native, Flutter, ou natif)
- Programmation backend (Node.js, Python, Java ?)
- Traitement du signal audio

**Bases de données**

- Conception et gestion de bases de données (Firebase Realtime/Firestore)
- Requêtes SQL (PostgreSQL si nécessaire)
- Optimisation des requêtes pour le temps réel

**Réseaux et communication**

- Protocoles de communication client-serveur
- Streaming audio en temps réel
- Sécurité des transmissions (chiffrement)

**Électronique et systèmes embarqués**

- Interface avec les capteurs (microphones)
- Conversion analogique-numérique
- Communication avec des microcontrôleurs

**Analyse et conception**

- Architecture système distribuée
- Modélisation des flux de données
- Diagrammes UML (cas d'utilisation, séquence, classes)

**Gestion de projet**

- Planification et organisation
- Documentation technique
- Tests et débogage multi-composants

**Sécurité**

- Protection des données sensibles (audio des enfants)
- Authentification sécurisée
- Respect de la vie privée