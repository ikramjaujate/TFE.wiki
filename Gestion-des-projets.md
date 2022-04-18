# Gestion des projets

Un projet englobe toute activité réalisée par les employés de l'entreprise et est, par default, associé à un devis.

## Différents états

Un projet peut avoir plusieurs états : 
   - **PRE-SALE** ⏮ : Création d'un devis
   - **ACCEPTED** 🆗 : Devis accepté ET signé par un client
   - **IN PROGRESS** ⏳: En cours de travaux
   - **DONE** ✅: Projet terminé ET facturation 
   - **CLOSED** 🔒 : Facture payé par le client
   - **CANCELED** ❌ : Le projet est annulé

## Flow des événements

* Contact avec le client et état des lieux 
  - `Pas de SYSTÈME D'INFORMATION`
* Création d'un projet pour le dit client 
  - `État du projet` : ⏮
* Génération d'un devis sous forme de PDF
  - `Enregistrement de celui-ci`
* Signature du devis par le client 
  - `Pas de SYSTÈME D'INFORMATION`
* Changement du status du projet
  - `État du projet` : 🆗
* À la date X le projet démarre
  - `État du projet` : ⏳
* Travaux terminé
  - `État du projet` : ✅
* Génération d'une facture sous forme de PDF
* Facture payée par le client
  - `État du projet` : 🔒

### **PRJ-1 :** `Consulter la listes des projets`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir consulter la liste des projets actuels sous forme d’une tableau afin de pouvoir rapidement consulter les informations de ceux-ci. 

#### 📌 Preconditions 

- **Technical:**
  - La table `Project` doit exister dans la DB.
  - La table `Person` doit exister dans la DB.
  - La table `Company` doit exister dans la DB.

- **Logique:**
  - /

#### 📋 Détail 

L'onglet Project redirige l'utilisateur vers cette page. Celle-ci reprend l'ensemble des projets récupérés depuis la base de données (voir requête API) sous forme d'un tableau. Ce tableau affichera les informations suivante : 

- `nom`
- `startDate`
- `statut`
- `Person`

Dans le tableau, l'utilisateur peut distinguer si le projet est associé une personne physique ou une société. De plus, des informations importantes telles que l'état du projet et un lien vers le devis generé se retrouveront aussi dans le tableau.

Le tableau doit contenir un système de pagination. L'utilisateur doit pouvoir afficher entre 10/20 éléments par page.


#### 🔓 Critères de validation 

- [ ] L'utilisateur peut consulter la table reprenant tous les projets 
- [ ] Chaque ligne ne correspond qu'un seul projet
- [ ] Si aucun projet n'existe, l'utilisateur verra un message indiquant qu'aucun client n'a été trouvé
- [ ] Les projets en cours seront les premiers visibles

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

#### 🔓 Critères de validation 

- [ ] L'utilisateur peut ajouter un nouveau projet 


#### ⚠️ Points d'attention 

Un nouveau projet peut être ajouté à un client existant. Cependant, si le projet appartient à un nouveau client, ce dernier doit être ajouté au système d'information avant que le nouveau projet puisse être ajouté.


### **PRJ-6 :** `Modifier le contenu d’un projet`

#### 🔐 : ADMIN, SEC 

> En tant qu’utilisateur je souhaite pouvoir trier les clients sur base de certains critères afin de retrouver les clients plus facilement. 

### **PRJ-7 :** `Supprimer un projet`

#### 🔐 : ADMIN

> En tant qu’utilisateur je souhaite pouvoir supprimer les données d'un projets afin de ne pas garder des informations obsolètes dans le système.

#### ⚠️ Points d'attention 

Lors de la suppression d'un projet, plusieurs possibilités existent. Avant tout, aucun projet ayant un état contraire à CLOSED ne peut être supprimé.


S'il existe des éléments associé à celui-ci tels qu'un devis ou une facture, je ne peux pas le supprimer.

> Solution est de le désactiver, ce qui entraine à l'invisibilité de ce dernier mais lors de la consultation d'une facture ou d'un devis, les informations seront là.


