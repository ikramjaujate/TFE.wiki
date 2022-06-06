Dans la réalisation d'un projet de cette envergure, le choix des technologies est important.

### 🖥 Frontend

![React](http://www.entabiz.com/wp-content/uploads/React.png)

En ce qui concerne la technologie frontend, React permet de créer des interfaces utilisateur dynamiques et modernes pour les applications web et mobiles.

1. **DOM Virtuel** : Il permet de générer un DOM de manière dyna- mique, ce qui nous permet de visualiser les changements de don- nées sans devoir recharger la page entière, mais seulement le com- posant qui a été mis à jour.

2. **Grande communauté** : Il est soutenu par une vaste communauté ce qui nous permet de bénéficier d’une large gamme de librairies open-source.


3. **Composants réutilisables** : React facilite la construction de pe- tits composants logiques et réutilisables. Ceci permet d’éviter la duplication de code et rend celui-ci plus maintenable.

Ces avantages permettent d’améliorer l’expérience de l’utilisateur lors de la navigation dans l’application web, la rapidité du chargement des pages et facilitent la maintenance de l’application.

### ⚙️ Backend

![Nodejs](https://brandslogos.com/wp-content/uploads/images/large/nodejs-logo.png)

Comme pour le frontend, le choix du backend est également essentiel. Dans ce cas-ci, j’ai décidé de travailler avec Node.JS et ce, pour plusieurs raisons.

1. **Grande communauté** : Comme pour React, il est soutenu par une large communauté, ce qui nous permet d’avoir un grand nombre de librairies disponibles.

2. **MVC** : Il s’intègre facilement avec un design patterna de type MVC.

2. **Asynchrone** : Le traitement des requêtes se fait de manière asyn- chrone ce qui lui permet de traiter des gros volumes de données sans bloquer le serveur


### 💾 Database

![Postgres](https://www.linuxtricks.fr/upload/postgresql-logo.png)

Mon choix de base de données est PostgreSQL pour les raisons suivantes :

1. **DB Relationnelle** : Les données de ce projet étant intrinsèque- ment liées entre elles par le biais de diverses relations, il est es- sentiel d’utiliser une base de données SQL d’autant plus que cela permet de garantir la structure des données.

2. **SQL** : PostgreSQL utilise le langage SQL, qui est le langage le plus utilisé pour les bases de données relationnelles

3. **Compatible** : PostgreSQL est entièrement compatible ACID. ACID est un acronyme pour Atomicité, Cohérence, Isolation et Durabilité. Il garantit donc que les transactions n’interfèrent pas entre elles. Cela garantit l’intégrité des données contenues dans les bases de données et la pérennité des données dans le système.

4. **Hot-Standby** : Il dispose de l’option Hot-Standby qui permet aux utilisateurs d’accéder aux tables en mode lecture pendant que les processus de sauvegarde ou de maintenance sont en cours..

PostgreSQL est réputé dans son domaine en matière de fiabilité et de robustesse des fonctionnalités.

### 🔓 Serveur web

![Caddy](https://user-images.githubusercontent.com/1128849/36338535-05fb646a-136f-11e8-987b-e6901e717d5a.png)

Au niveau du serveur web, mon choix se porte sur Caddy Server et ce, pour plusieurs raisons.

1. **Simple** : Caddy est entièrement configurable dans un seul fichier (Caddyfile). Ceci rend la configuration très simple d’autant plus qu’il nécessite très peu de paramétrages.. 

2. **HTTPS par défaut** : Il utilise Let’s Encrypt pour sécuriser le trafic web en chiffrant celui-ci à l’aide de certificats SSL/TLS. Cette procédure est entièrement automatisée.
3. Il est multiplateforme et je serais en mesure d'exécuter Caddy directement par le biais de Docker, ce qui rendra sa mise en œuvre encore plus facile.

4. **Multiplateforme** : Caddy peut être dockerisé ce qui le rend por- table et facile à déployer
Comme vous pouvez le constater, Caddy intègre le protocole HTTPS **configuré par défaut** et il fournit une sécurité de bout en bout dès le début.

### Autres 

- Un **ORM** (Object-Relational Mappig) est un mécanisme permettant l’in- terfaçage/le mappage entre un backend et une base de données. Il s’im- plémente généralement à l’aide d’un package et inclut un grand nombre de fonctionnalités avancées.

- **Swagger** : Permet d’autogénérer en grande partie la documen- tation sur base de mes endpoints et il est open-source

- **Linter** : Dans le but d’éviter au maximum des erreurs de syntaxe, l'utilisation d'un Linter est nécessaire