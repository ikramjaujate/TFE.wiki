Dans la réalisation d'un projet de cette envergure, le choix des technologies est important.

### 🖥 Frontend

![React](http://www.entabiz.com/wp-content/uploads/React.png)

En ce qui concerne la technologie frontend, j'ai décidé d'utiliser `React` car elle me permet de créer des interfaces utilisateur ou des composants d'interface utilisateur rapides et interactifs pour les utilisateurs d'applications web et mobiles.

1. Il permet de générer le DOM ("Document Object Model", structure des éléments qui sont générés dans le navigateur web lors du chargement d'une page) de **manière dynamique**, ce qui nous permet de visualiser les changements de données sans devoir recharger/render à nouveau la page entière, mais seulement le composant qui a été mis à jour. 

2. Il est soutenu par une large communauté, ce qui nous permet d'avoir un **grand nombre de libraires** disponibles.

3. Elle est constituée de composants qui sont **réutilisables**, ce qui rend l'application plus évolutive et plus facile à maintenir car les erreurs se produisent dans la fonctionnalité du composant lui-même.

Ces avantages permettent d'améliorer l'expérience de l'utilisateur lors de la navigation dans l'application web, la rapidité du chargement des pages et facilitent la maintenance de l'application.

### ⚙️ Backend

![Nodejs](https://brandslogos.com/wp-content/uploads/images/large/nodejs-logo.png)

Comme pour le frontend, le choix du backend est également essentiel. Dans ce cas, j'ai décidé de travailler avec `Node.js` et ce pour plusieurs raisons.

1. Les tâches courantes comme la lecture ou l’écriture dans la base de données sont exécutées rapidement et il capables de gérer des connexions simultanées à haut débit

2. Permet de travailler en **MVC**, ce qui permet une structure correcte du code.

2. Il est soutenu par une large communauté, ce qui nous permet d'avoir un **grand nombre de libraires** disponibles. 

2. Étant un **système asynchrone**, il permet **d’accélérer** les applications web. Il est capable d'envoyer gros volumes de données sans bloquer le serveur qui reste ainsi disponible pour traiter d’autres tâches.

2. Étant extensible, il nous permet d'ajouter de nombreux outils utiles et est personnalisable.
 
2. Permet un développement **multiplateforme** qui est axé sur tous les types d'appareils et de plateformes d'OS (iOS, Android, desktop et web). Le code est réutilisable et entièrement compatible avec tous les principaux systèmes d'exploitation, notamment Linux, Windows, ainsi que macOS, ce qui va nous permettre de rendre notre Web Application accessible depuis toutes les plateformes.


### 💾 Database

![Postgres](https://www.linuxtricks.fr/upload/postgresql-logo.png)

Mon choix pour la base de données est `PostgreSQL` pour plusieurs raisons.

1. Puisque que les données doivent être **ordonnées** et **structurées** et que des **relations** doivent exister entre les différentes données, il est essentiel d'utiliser une base de données SQL afin de garantir l'organisation de ces dernières.

2. PostgreSQL utilise le **langage SQL**, qui est le langage le plus utilisé pour les bases de données relationnelles.

3. PostgreSQL est entièrement compatible ACID. ACID est un acronyme pour Atomicité, Cohérence, Isolation et Durabilité. Il garantit donc que les transactions n'interfèrent pas entre elles. Cela garantit les informations contenues dans les bases de données et la **pérennité** des données dans le système.

4. Il est **hautement compatible** avec plusieurs langages de programmation.

5. Il dispose de l'option **Hot-Standby** qui permet aux utilisateurs d'accéder aux tables en mode lecture pendant que les processus de sauvegarde ou de maintenance sont en cours. 

PostgreSQL jouit d'une solide réputation en matière de fiabilité, de robustesse des fonctionnalités et de performances.

### 🔓 Serveur web

![Caddy](https://user-images.githubusercontent.com/1128849/36338535-05fb646a-136f-11e8-987b-e6901e717d5a.png)

Au niveau du serveur web, mon choix se porte sur `Caddy Server` et ce pour plusieurs raisons

1. Possède une **configuration très simple** qui nous permettra de le mettre en place en quelques minutes. 

2. Utilise **Let's Encrypt** pour mettre le site en **HTTPS** complet automatiquement, sans aucune configuration. 

3. Il est multiplateforme et je serais en mesure d'exécuter Caddy directement par le biais de Docker, ce qui rendra sa mise en œuvre encore plus facile.

4. **Renouvellement** des certificats SSL/TLS de **manière automatique**.

Comme vous pouvez le constater, Caddy intègre le protocole HTTPS **configuré par défaut** et il fournit une sécurité de bout en bout dès le début.

