# Gestion des clients

Un client englobe l'ensemble des personnes physiques avec ou sans numéro de TVA ainsi que les societés.
 
## Fonctionnalités sous forme de User Stories

### **CLI-1 :** `Consultation des clients`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur, je souhaite pouvoir consulter la liste des clients actuels (actifs ou non) sous forme d’un tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Préconditions 

- **Technique:**
  - La table `Person` ET `Company` doivent exister dans la DB.
  - La table `Address` doit exister dans la DB.
  - La table `Country` doit exister dans la DB.

- **Logique:**
  - /

#### 📋 Détail 

L'onglet **Client** redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des clients récupérés depuis la base de données (voir requête API) sous forme d'un tableau. Ce tableau affichera les informations suivantes : 

- 👤 / 🏢 (type of client)
- `DisplayName`
- `E-mail`
- `Phone`
- `VAT number`
- `Locality, postal code & country`

Dans le tableau, l'utilisateur peut distinguer si le client est une personne physique ou une société.
Le tableau doit contenir un système de pagination permettant à l'utilisateur de choisir le nombre d'éléments pouvant être affiché par page. Par défaut, le nombre est de 20.

#### 🔓 Critères de validation 

- [X] L'utilisateur peut consulter la table reprenant tous les clients.
- [X] Par défaut, l'utilisateur ne verra afficher que les clients actuellement **ACTIFS**. 
- [X] L'affichage des clients non-actifs se fera par le biais d'un bouton.
- [X] Un client non-actif sera barré.    
- [X] Chaque ligne ne correspond qu'à un seul client.
- [X] Si aucun client n'existe, l'utilisateur verra un message indiquant qu'aucun client n'a été trouvé.

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/clients?show=0-20
```

Récupération de toutes les informations personnelles sur tous les clients disponibles dans la base de données.

> ⏲  En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les données seront affichées<br/>
❌ Si la requête est erronée, alors un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

S'il en existe plus de 20 clients, des flèches en dessous du tableau permettent de charger les 20 clients suivants.

#### ⚠️ Points d'attention 

Si aucun client ne se trouve dans la base de données, un message indique qu'aucun client n'a été trouvé.

⏲  En attendant que les données chargent, un spinner est affiché.

### **CLI-2 :** `Ajouter client`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir ajouter un nouveau client afin de faire croître ma liste de clients et de garder toutes ses informations dans mon système.

#### ⚠️ Points d'attention 

Si un client a déjà été enregistré avec le même prénom, le même nom et éventuellement le même numéro de TVA, il ne peut pas être ajouté à nouveau.

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : POST
url     : /api/client
body : 
{
  "DisplayName" : "...name...",
  "email" : "...email...",
  "..."
}
```

Ajout de toutes les informations personnelles concernant le nouveau client dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors un message de validation sera affiché en haut à droite de la page indiquant que l'utilisateur a correctement été ajouté <br/>
❌ Si la requête est erronée, la nouvelle donnée ne sera pas ajoutée dans la base de données et un [[message d'erreur|]] sera affiché en haut à droite de l'écran.


### **CLI-3 :** `Modification client`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir modifier les données d'un client afin de maintenir à jour les données de ce dernier.

### **CLI-4 :** `Suppression client`

#### 🔐 : ADMIN 

> En tant qu’utilisateur je souhaite pouvoir supprimer les données d'un client afin de ne pas garder des informations obsolètes dans le système.

#### ⚠️ Points d'attention 

Lors de la suppression d'un client, plusieurs cas sont envisageables : 

1) Existe des éléments associé à celui-ci tels que :
   - Société
   - Devis
   - Facture

### **CLI-5 :** `Rechercher un client`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher un client afin de le retrouver facilement.

### **CLI-6 :** `Trier la liste des clients`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier les clients sur base de certains critères afin de retrouver les clients plus facilement. 


⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.**
