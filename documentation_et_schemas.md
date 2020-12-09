<center> <h1> Documentation et schémas </h1> </center>

## Schéma de la base de données :

Schéma de la forme final de notre base de données :

![](img/database_version_finale.png)

## Documentation des tables de la base de données :

### Users

La table permettant de stocker les données relatives aux utilisateurs :

* ***userId*** : *Clé Primaire*. uuidv4. Champ texte contenant l'identifiant unique d'un utilisateur.
* **lastname** : varchar. Champ texte contenant le nom d'un utilisateur.
* **firstname** : varchar. Champ texte contenant le prénom d'un utilisateur.
* **email** : varchar. Champ texte contenant l'adresse mail d'un utilisateur.
* **username** : varchar. Champ texte contenant le pseudonyme d'un utilisateur
* **password** : varchar. Champ texte contenant le mot de passe hashé d'un utilisateur.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### Groups

La table permettant de stocker les données relatives aux groupes. Un groupe est une association de plusieurs Utilisateurs dans le but de partager une liste de courses et une réserve :

* **groupId** :  *Clé Primaire*. uuidv4. Champ texte contenant l'identifiant unique d'un group.
* **groupName** : varchar. Champ texte contenant le nom d'un groupe.
* **groupDescription** : varchar. Champ texte optionnel contenant la description d'un groupe.
* **groupbarCode** : varchar. Champ texte contenant le code barre du groupe. Ce code barre permet de récupérer un token d'identification utilisable par le module électronique.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### groupsUsers

La table permettant de faire le lien entre la table Groups et la table Users. Stocke aussi les données relatives à cette liaison :

* **id_group_user** : *Clé Primaire*. uuidv4. Champ texte contenant l'identifiant unique d'une relation group-user. 
* **groupId** : *Clé Secondaire*. uuidv4. Champ texte référençant un group.
* **userId** : *Clé Secondaire*. uuidv4. Champ texte référençant un utilisateur.
* **role** : varchar. Champ texte contenant le degré de permission d'un utilisateur pour un groupe particulier (admin, member ou personnal).
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### Products

La table permettant de stocker les données relatives aux produits du site. C'est dans cette table que se trouveront les caractéristiques immuables des différents produits :

* **code** : *Clé Primaire*. integer. Champ numérique contenant le code barre du produit. Ce code barre doit correspondre au code barre du produit en magasin.
* **product_name** : varchar. Champ texte contenant le nom du produit. 
* **half_peremption_date** : integer. Champ numérique contenant le nombre de jour moyen avant que le produit périme.
* **brands** : varchar. Champ texte contenant la marque du produit.
* **ingredients** : varchar. Champ texte contenant l'ensemble des ingrédients rentrant dans la composition du produit.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### ShoppingList

La table permettant de stocker les données relatives aux listes de courses. C'est dans cette table que se retrouve les données rentrées par les utilisateurs lorsqu'ils veulent ajouter un ou plusieurs éléments dans leur liste.

* **id** : *Clé Primaire*. uuidv4. Champ texte contenant l'iddentifiant unique d'un produit dans la liste de course. 
* **id_group_user** : *Clé Secondaire*. uuidv4. Champ texte référençant une entrée dans la table userGroups. 
* **code** : *Clé Secondaire*. integer. Champ numérique référençant un produit.
* **quantity** : integer. Champ numérique contenant la quantité de produit que l'on désire acheter.
* **productNote** : varchar. Champ texte contenant une information optionnelle introduite par l'utilisateur.
* **groupProduct** : boolean. Champ booléen permettant de savoir si un produit est pour un utilisateur en particulier ou pour un groupe.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### Reserve

La table permettant de stocker les données relatives à la réserve. C'est dans cette table qu'on va stocker les produits que les utilisateurs veulent mettre dans leur réserve. 

* **id** : *Clé Primaire*. uuidv4. Champ texte contenant l'iddentifiant unique d'un produit dans la réserve. 
* **groupId** : *Clé Secondaire*. uuidv4. Champ texte référençant un group.
* **code** : *Clé Secondaire*. integer. Champ numérique référençant un produit.
* **quantity** :  integer. Champ numérique contenant la quantité de produit que l'on possède dans la réserve.
* **valid** : boolean. Champ booléen permettant de savoir si un produit a été validé ou non. Un produit validé apparaît dans la réserve alors qu'un produit non-validé sera apparaît dans la réserve de management.
* **expiringIn** : integer. Champ numérique contenant le nombre de jours avant qu'un produit ne soit périmé.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

## Schéma PCB électronique :

![schema_elec](img/Scanner_schematic.png) 

Notons que le schéma ci-dessus n'inclut pas le [shield Arduino](https://www.banggood.com/nl/USB-Host-Shield-Compatible-For-Google-Android-ADK-Support-U-NO-MEGA-Module-p-1384907.html?utm_source=googleshopping&utm_medium=cpc_organic&gmcCountry=BE&utm_content=minha&utm_campaign=minha-be-nl-pc&currency=EUR&cur_warehouse=CN&createTmp=1&utm_source=googleshopping&utm_medium=cpc_bgs&utm_content=xibei&utm_campaign=xibei-ssc-be-nl-all-0228&gclid=CjwKCAiAiML-BRAAEiwAuWVggnft35usINRJFuaitNS02siUJyRdRsXTAkJI9ikxePRi5F017tmdaRoCwPsQAvD_BwE) permettant de faire l'interfaçage entre le scanner USB et l'arduino. A terme nous comptions utiliser un scanner bear-bones et l'inclure dans notre pcb. Nous n'avons malheureusement pas eu le temps d'implémenter cela. 