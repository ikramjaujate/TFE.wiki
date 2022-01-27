# Gestion des factures

Une facture ne peut être générée que lorsque le projet passe à un état `Done`.
 
## Fonctionnalités sous forme de User Stories

### **FA-1 :** `Consultation facture`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter la liste des factures actuels sous forme d’une tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Preconditions 

- **Technical:**
  - La table `Facture` doit exister dans la DB.

- **Logique:**
  - /

#### 📋 Détail 

L'onglet Facture redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des factures récupérés depuis la base de données (voir requête API) sous forme d'un tableau. 

Dans le tableau, l'utilisateur peut distinguer si le client est une personne physique ou une société.
Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.

#### 🔓 Critères de validation 

- [ ] L'utilisateur peut consulter la table reprenant toutes les factures 
- [ ] Chaque ligne ne correspond qu'un un seul facture
- [ ] Si aucune facture n'existe, l'utilisateur verra un message indiquant qu'aucune facture n'a été trouvé

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/invoice?show=0-10
```

Récupération de toutes les informations sur tous les factures disponibles dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les données seront affichés<br/>
❌ Si la requête est erronée, alors un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

S'il existe plus de 10 factures, des petites flèches en dessous du tableau permettent de charger les 10 factures suivantes.

#### ⚠️ Points d'attention 

Si aucun client ne se trouve dans la base de données, un message indique qu'aucun client n'a été trouvé.

⏲ En attendant que les données chargent , un spinner est affiché.

### **FA-2 :** `Consulter détail d'une facture`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter le détail d'une facture afin de connaître les informations qui se trouvent dans cette dernière.

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/invoice?id=1
```

La facture sera visible sous forme d'un document PDF sur le navigateur web.

> ⏲ En attendant les données, un spinner est affiché.

### **FA-3 :** `Télécharger facture`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir télécharger une facture sous forme PDF afin de l'enregistrer en local sur mon PC.

### **FA-4 :** `Recherche une facture`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher une facture sur base de certains critères afin de la retrouver facilement.

### **FA-5 :** `Trier la liste des factures`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier les factures sur base de certains critères afin de retrouver les factures plus facilement. 

⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.**
