# Gestion du personnel

Le personnel englobe de l'ensemble des employés / ensemble de personnes physiques, avec des fonctions différentes et qui peuvent être attribués à un ou plusieurs projets.

Un employé peut être affecté à un seul projet au maximum, sauf dans le cas des peintres qui peuvent être affectés à plusieurs projets.

### Différents états pris par le personnel

Un employé possède un état en particulier : 

`Available` ✅ 

>  État pris par un employé qui n'a pas encore été affecté à un projet.

`Unavailable` ❌

>  État que prend un employé dans le cas où il est déjà affecté à un projet.

### Types d'employés

Un employé est classé selon le type de fonction qu'il exerce. Dans ce projet, un employé ne peut être que : électricien, plombier, peintre, jardinier...


## Fonctionnalités sous forme de User Stories

### **PE-1 :** `Consultation personnel`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter la liste du personnel actuel sous forme d’une tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Preconditions 

- **Technical:**
  - La table `Person` doit exister dans la DB.
  - La table `Address` doit exister dans la DB.
  - La table `Personnel` doit exister dans la DB.

- **Logique:**
  - /

#### 📋 Détail 

L'onglet Personnel redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des employés récupérés depuis la base de données (voir requête API) sous forme d'un tableau. Ce tableau affichera les informations suivante : 

- `DisplayName`
- `Function`
- `Phone`
- `State`

Dans le tableau, l'utilisateur peut distinguer si un employé est déjà affecté à un projet ou non.

Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.

#### 🔓 Critères de validation 

- [ ] L'utilisateur peut consulter la table reprenant tous le personnel 
- [ ] Chaque ligne ne correspond qu'un un seul employé
- [ ] Si aucun employé n'existe, l'utilisateur verra un message indiquant qu'aucun client n'a été trouvé

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/personnel?show=0-10
```

Récupération de toutes les informations personnelles sur tous le personnel disponibles dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les données seront affichés<br/>
❌ Si la requête est erronée, alors un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

S'il existe plus de 10 employés, des petites flèches en dessous du tableau permettent de charger les 10 clients suivants.

#### ⚠️ Points d'attention 

Si aucun employé ne se trouve dans la base de données, un message indique qu'aucun client n'a été trouvé.

⏲ En attendant que les données chargent , un spinner est affiché.

### **PE-2 :** `Ajouter employé`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir ajouter un nouveau employé à l'entreprise afin de faire croître ma liste d'employés disponible ainsi que de garder toutes ses informations sur celui-ci dans mon système.


#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : POST
url     : /api/personnel
body : 
{
  "DisplayName" : "...name...",
  "function" : "...function...",
  "..."
}
```

Récupération de toutes les informations personnelles sur tous le personnel disponibles dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors un message de validation sera affiché en haut à droite de la page indiquant que l'employé a correctement été ajouté <br/>
❌ Si la requête est erronée, la nouvelle donnée ne sera pas ajoutée dans la base de données et un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

#### 🔓 Critères de validation 

- [ ] L'utilisateur peut ajouter un nouveau matériel 
- [ ] Un matériel ne peut pas être ajouté si celui-ci existe déjà dans la base des données

### **PE-3 :** `Modification d'un employé`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir modifier les données d'un employé afin de maintenir à jour les données de ce dernier.

#### ⚠️ Points d'attention 

La seule chose qui peut être modifiée en tant que donnée d'un employé est son numéro de téléphone.

### **PE-4 :** `Suppression d'un employé`

#### 🔐 : ADMIN, SEC

> En tant qu’utilisateur je souhaite pouvoir supprimer les données d'un employé afin de ne pas garder des informations obsolètes dans le système.

```json
method  : DELETE
url     : /api/personnel?id=1
body    :
{
    "id": "...id..."
}
```

#### ⚠️ Points d'attention 


Dans le cas où un employé est affecté à un projet dont l'état est `In Progress`, l'employé ne pourra en aucun cas être supprimé.

> L'employé doit être désaffecté du projet sur lequel il travaille.

### **PE-5 :** `Rechercher un employé en particulier`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher un employé afin de le retrouver facilement.

### **PE-6 :** `Trier la liste du personnel`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier le personnel disponible sur base de certains critères afin de retrouver les clients plus facilement. 

⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.** 






