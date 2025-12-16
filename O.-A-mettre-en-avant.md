# 15. A mettre en avant
- Aspects à valoriser (complexes, originaux, réussis)

### Conception et évolution de la base de données Firebase
La conception de la base de données a représenté un défi majeur tout au long du projet. Dans un premier temps, définir un schéma cohérent et évolutif a été complexe, notamment en raison du fonctionnement spécifique de Firebase (NoSQL, collections et sous-collections).

En cours de projet, nous avons dû repenser l’architecture de la base de données, en transformant certaines collections en sous-collections afin de mieux refléter les relations entre les données. Ce changement a impliqué une adaptation importante du code existant ce qui nous a permis de mieux comprendre les impacts structurels d’un changement de schéma en production.

### Gestion des branches et des merges Git
La gestion des merges était l’un des principaux obstacles dans le projet. Plusieurs US dépendaient d’autres fonctionnalités non encore implémentées, ou reposaient sur des parties de l’application dont la structure n’était pas encore définie.
Cela a entraîné des blocages, avec des US qui restaient partiellement terminées et difficiles à intégrer.

Lors de l’avant dernier sprint, nous avons su mettre en place la fusion des branches et ainsi pour le dernier sprint pouvoir directement merge nos US dès la fin de l’implémentation.

### Déploiement et gestion de l’environnement
Le déploiement de l’application s’est révélé complexe en raison de plusieurs facteurs:
* problèmes liés aux dépendances,
* gestion des variables d’environnement,
* configuration spécifique requise par Firebase.

La résolution de ces problèmes nous a permis de mieux comprendre les enjeux liés à la configuration d’un environnement de production, ainsi que l’importance de séparer correctement les paramètres sensibles du code source.

### Gestion de la modification d’email avec Firebase
La fonctionnalité de modification de l’adresse email a constitué un défi technique important. Firebase n’autorise pas directement la modification d’un email sans validation préalable.

Nous avons donc dû mettre en place un mécanisme spécifique :
* activation de la règle d’envoi d’un email de validation lors de la création du compte,
* autorisation de la modification de l’email uniquement après validation,
* synchronisation manuelle de l’email entre Firebase Authentication et la base de données, car la mise à jour n’est effective qu’après validation et action explicite de l’utilisateur.
