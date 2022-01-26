# Gestion des matériaux

Le matériel comprend tous les équipements appartenant à l'entreprise et/ou loués par cette dernière.

Un matériel sera associé à un ou plusieurs projets, en fonction du nombre d'unités de ce matériel dont dispose l'entreprise.



### Différents états que peut prendre un matériel

Si l'entreprise dispose de plusieurs unités pour un matériel spécifique, celui-ci apparaîtra toujours comme disponible mais avec un symbole d'attention.

### **MA-1 :** `Consulter la liste de matériel disponible`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter la liste de matériel disponible sous forme d’une tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Preconditions 

- **Technical:**
  - La table `Materiel` doit exister dans la DB.


- **Logique:**
  - /

#### 📋 Détail 

L'onglet Matériel redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des matériaux disponibles et utilisables récupérés depuis la base de données (voir requête API) sous forme d'un tableau. Ce tableau affichera les informations suivante : 

- `nom`
- `quantite`
- `statut`


Dans ce tableau, l'utilisateur peut distinguer le type de matériel, combien d'unités sont disponibles. Si un matériel est utilisé par un projet et, par conséquent, plus disponible, il sera mis dans un status 'INDISPONIBLE'

Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.

#### 🔓 Critères de validation 



#### ⚠️ Points d'attention 

Si aucune projet ne se trouve dans la base de données, un message indique qu'aucun projet n'a été trouvé.

⏲ En attendant que les données chargent , un spinner est affiché.

### **PRJ-2 :** `Consulter le détail d’un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter le détail d’un projet en cours sous forme d’une tableau afin de retrouvé toutes les informations appartenant au projet.

### **PRJ-3 :** `Rechercher un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher un projet en concret afin de le retrouver facilement.


### **PRJ-4 :** `Filtrer un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir filtrer les projets sur base de certains critères afin de retrouver les projets plus facilement. 

Les critères pour le trie des projets sont : 
  - `Satus`
  - `Client`
  - `Date`
  - `...`


### **PRJ-5 :** `Ajouter d’un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir ajouter un nouveau projet afin de faire croître ma liste de projets et de garder toutes ses informations dans mon système.

#### ⚠️ Points d'attention 

Un nouveau projet peut être ajouté à un client existant. Cependant, si le projet appartient à un nouveau client, ce dernier doit être ajouté au système d'information avant que le nouveau projet puisse être ajouté.


### **PRJ-6 :** `Modifier le contenu d’un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier les clients sur base de certains critères afin de retrouver les clients plus facilement. 

### **PRJ-7 :** `Supprimer un projet`

#### 🔐 : ADMIN

> En tant qu’utilisateur je souhaite pouvoir supprimer les données d'un projets afin de ne pas garder des informations obsolètes dans le système.

#### ⚠️ Points d'attention 


