# Gestion des matériaux

Le matériel comprend tous les équipements appartenant à l'entreprise et/ou loués par cette dernière.

Un matériel sera associé à un ou plusieurs projets, en fonction du nombre d'unités de ce matériel dont dispose l'entreprise.


### Différents états

Un matériel peut prendre plusieurs états :

`Available` ✅  

> Matériel disponible et non utilisé dans un projet

`Warning` ⚠️ 

> Matériel disponible en plusieurs unités mais déjà utilisé par un ou plusieurs projets

`Unavailable` ❌ 

> Matériel non disponible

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

L'onglet Matériel redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble du matériel disponibles et utilisables récupérés depuis la base de données (voir requête API) sous forme d'un tableau. Ce tableau affichera les informations suivante : 

- `nom`
- `quantite`
- `statut`

Dans ce tableau, l'utilisateur peut distinguer le type de matériel, combien d'unités sont disponibles. Si un matériel est utilisé par un projet et, par conséquent, plus disponible, il sera mis dans un status 'INDISPONIBLE'

Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.

#### 🔓 Critères de validation 


#### ⚠️ Points d'attention 

Si aucun matériel ne se trouve dans la base de données, un message indique qu'aucun matériel n'a été trouvé.

⏲ En attendant que les données chargent , un spinner est affiché.

### **MA-2 :** `Consulter le détail d’un matériel`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter le détail d’un matériau sous forme d’une tableau afin de retrouvé toutes les informations appartenant à ce dernier.

#### ⚠️ Points d'attention 

Si le matériel est déjà utilisé par un autre projet, une liste déroulante s'affichera contenant la liste du/des projets qui utilisent actuellement le matériau.

⏲ En attendant que les données chargent , un spinner est affiché.

### **MA-3 :** `Rechercher d'un matériel`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher un matériau en concret afin de le retrouver facilement.

### **MA-4 :** `Ajout d'un matériel à un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir ajouter du matériel à un projet afin de l'associer à un projet en spécifique.

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : POST
url     : /api/material
body    :
{
    "name": "...designation...",
    "price_HT": 0,
    "note": "...note..."
}
```
Ajout de toutes les informations concernant le nouveau matériel dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors un message de validation sera affiché en haut à droite de la page indiquant que l'utilisateur a correctement été ajouté <br/>
❌ Si la requête est erronée, la nouvelle donnée ne sera pas ajoutée dans la base de données et un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

#### ⚠️ Points d'attention 

Un matériel peut être attribué à un projet si celui-ci a le statut `Accepted` ou `In Progress`.
En outre, dans le cas où un matériel est déjà attribué et qu'il n'y a plus d'unités disponibles, il ne peut pas être ajouté au nouveau projet.

### **MA-5 :** `Désaffecter un matériau d'un projet`

#### 🔐 : ADMIN  

> En tant qu’utilisateur je souhaite pouvoir désaffecter un matériau associé à un projet afin de rendre ce matériel à nouveau disponible dans la liste de matériel.

#### ⚠️ Points d'attention 

Un nouveau projet peut être ajouté à un client existant. Cependant, si le projet appartient à un nouveau client, ce dernier doit être ajouté au système d'information avant que le nouveau projet puisse être ajouté.

Si un projet passe à un état 'Done', tous les matériaux seront automatiquement désaffectés du projet.

### **MA-6 :** `Ajouter du matériel`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir ajouter du matériel afin de faire croître ma liste de matériel disponible et de garder toutes ses informations dans mon système.

#### ⚠️ Points d'attention 

Un matériel peut être ajouté à un projet. Cependant, si le matériel appartient à un nouveau projet, ce dernier doit être ajouté au système d'information avant que le matériel puisse être ajouté.

### **MA-7 :** `Supprimer du matériel`

#### 🔐 : ADMIN

> En tant qu’utilisateur je souhaite pouvoir supprimer du matériel et ses données afin de ne pas garder des informations obsolètes dans le système.

#### ⚠️ Points d'attention 

Un matériel supprimé et qui a été précédemment utilisé par un ou plusieurs projets ne peut pas être supprimé, car il peut y avoir des éléments qui lui sont associés, comme un devis ou une facture.

⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.**