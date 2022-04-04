# Gestion des devis

Un devis peut être générée toujours, et ce, peu importe l'état du projet.
 
## Fonctionnalités sous forme de User Stories

### **DE-1 :** `Consultation devis`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter la liste des devis actuelles sous forme d’une tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Preconditions 

- **Technical:**
  - La table `Devis` doit exister dans la DB.

- **Logique:**
  - /

#### 📋 Détail 

L'onglet Devis redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des devis récupérés depuis la base de données (voir requête API) sous forme d'un tableau. 

Dans le tableau, l'utilisateur peut distinguer si le client est une personne physique ou une société.
Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.

#### 🔓 Critères de validation 

- [ ] L'utilisateur peut consulter la table reprenant toutes les devis 
- [ ] Chaque ligne ne correspond qu'un seul devis
- [ ] Si aucun devis n'existe, l'utilisateur verra un message indiquant qu'aucune facture n'a été trouvé

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/quotation?show=0-10
```

Récupération de toutes les informations sur tous les devis disponibles dans la base de données

> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les données seront affichés<br/>
❌ Si la requête est erronée, alors un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

S'il existe plus de 10 devis, des petites flèches en dessous du tableau permettent de charger les 10 factures suivantes.

#### ⚠️ Points d'attention 

Si aucun client ne se trouve dans la base de données, un message indique qu'aucun client n'a été trouvé.

⏲ En attendant que les données chargent , un spinner est affiché.

### **DE-2 :** `Générer un devis`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir générer un nouveau devis pour un projet afin d'officialiser les propositions émises au client.

⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.**

### **DE-3 :** `Consulter les devis appartenant à un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter les devis actuelles appartenant à un projet en concret afin de retrouver les informations qui se trouvent dans cette dernière.

#### 📤 API 

Voici un exemple de l'API pour cette US : 

```json
method  : GET
url     : /api/projects?id=1
```

Les devis disponibles seront visibles sous forme d'un tableau.
L'utilisateur pourra voir un aperçu du devis sous format PDF.

> ⏲ En attendant les données, un spinner est affiché.

### **DE-4 :** `Envoyer devis par mail`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir envoyer un devis sous forme PDF par mail au client afin de mettre au courant un client les tarifs du projet demandé par ce dernier.

### **DE-5 :** `Recherche un devis`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir rechercher un devis sur base de certains critères afin de la retrouver facilement.

### **DE-6 :** `Trier la liste des devis`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier les devis sur base de certains critères afin de retrouver les factures plus facilement. 

⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet.**
