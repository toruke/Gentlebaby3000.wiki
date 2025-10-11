# 6. Technologies

- Liste des technologies utilisées
- Intérêt, justification du choix
- Comparaison avec alternatives (tableaux possibles)

<html><body>
<!--StartFragment--><h2>📱 Frontend</h2>
<h3>Framework Principal : React Native</h3>
<h4>🎯 Justification du choix</h4>
<p>React Native a été sélectionné pour ses avantages décisifs dans le contexte d'une application de babyphone :</p>
<ul>
<li>✅ <strong>Performance</strong> : Suffisante pour streaming audio/vidéo en temps réel</li>
<li>✅ <strong>Accès natif</strong> : Intégration complète avec caméra, micro, notifications push et background tasks</li>
<li>✅ <strong>Rapidité</strong> : Time-to-market important pour un MVP</li>
<li>✅ <strong>Écosystème</strong> : Nombreuses librairies spécialisées (WebRTC, audio processing)</li>
<li>✅ <strong>Coût</strong> : Une seule codebase pour iOS et Android</li>
</ul>
<h4>📊 Comparaison appliquée au Babyphone</h4>

Besoin | React Native | Natif | Flutter
-- | -- | -- | --
Streaming vidéo | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐
Background audio | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐
Notifications | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐
Temps de dev | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐
Expertise team | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐


<h4>✨ Avantages de NativeWind pour le projet</h4>
<ul>
<li><strong>Mode sombre natif</strong> : Essentiel pour consultation nocturne</li>
<li><strong>Développement rapide</strong> : Prototypage et itérations accélérés</li>
<li><strong>Responsive design</strong> : Adaptation tablette/smartphone automatique</li>
<li><strong>États conditionnels</strong> : Gestion visuelle des alertes (vert/orange/rouge)</li>
<li><strong>Performance optimale</strong> : Compilation en styles natifs React Native</li>
</ul><!--EndFragment-->
</body>
</html>

### Backend :

Pour l'API, plusieurs choix se présentent devant nous. Vu notre expérience en JavaScript, nous allons nous tourner vers 💥 **Express.js** 💥 qui sera une bonne solution pour atteindre la base de données de manière relativement rapide.

### Base de donnée : 

Pour la base de données, on a choisi 💥 **Firebase** 💥 qui est une très bonne solution pour développer rapidement une application avec les données en temps réel.  Cela permet également de gérer facilement l'inscription et la connexion des différents utilisateurs.
Comme c'est une base de donnée NoSQL, si les requêtes sont complexes, on pourrait utiliser PostgreSQL, qui nous permettrait de combler les éventuels lacunes de Firebase. Express.js servirait alors de pont entre les 2.

:construction:TODO:construction: : revérifier les technologies choisi

[ressource](https://archive.ph/rRy6y)