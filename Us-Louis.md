# (US 9) En tant qu'utilisateur j'aimerais avoir accès à une liste de courses personnelle afin de pouvoir être le seul à voir les éléments contenus dans celle-ci.

### Prérequis

* **US1, US 2, US 7, US 8**

## Todo front end

-   Ajouter un groupe "personal" dans la page listant les groupes d'un utilisateur ***(US 8)*** ***(Mockup 1)***.
-   Rendre le nom du groupe dans la liste cliquable ***(TS9.1)***.
-   Quand le nom du groupe dans la liste est cliqué, rediriger l'utilisateur vers l'adresse **/group/:id_group/:role/:name_group** ***(TS9.1)***.
-   Implémenter la page permettant de visualiser sa liste personnelle de course ***(TS9.2)***.
-   Implémenter sur la page du groupe personnel une liste permettant de visualiser les éléments contenu dans celle-ci ***(TS9.3)***.

## Todo Backend

* Attribuer automatiquement un groupe personnel lorsqu'un utilisateur s'inscrit sur le site ***(TS9.4)***.

* Implémenter la requête API : ***/server/api/shoppingList/:group_id*** ***(TS9.5)***.
* Implémenter la requête API : ***/server/api/group/:group_id*** ***(TS9.5)***.

## Todo Database

* Modifier la table **GroupsUsers** et rajouter ***personal*** comme valeur possible pour la colonne *access_type*.
* Implémenter la table **ElementsListeCourse** pour contenir les éléments de la liste de course de l'utilisateur ***(TS9.6)***.
* Implémenter la table **Produits** pour contenir les détails *statiques* des éléments de la liste de course de l'utilisateur ***(TS9.7)***.

## Technical Tasks

### TS 9.1 : Nom du groupe cliquable + redirection vers page /group

* Rajouter un fond vert quand les *td* de la colonne name sont survolées ***(Mockup 2)***.
* Insérer des balises *<a>* dans les td de la colonne name.
* Implémenter la propriété RouterLink dans chacune de ces balises *<a>*.
* La redirection du RouterLink doit avoir la forme suivante : ***[routerLink]="['/group', <param_1>, <param_2>, <param_3>"*** où :
  * **<param_1>** : l'id du groupe.
  * **<param_2>** : le rôle de l'utilisateur dans le groupe.
  * **<param_3> **: le nom du groupe
* Rajouter une animation grossissante quand on survole les balises *<a>* ***(Mockup 2)***.
* Souligner le texte (le nom du groupe) contenu dans les balises quand on les survoles*<a>* ***(Mockup 2)***. 

### TS 9.2 : Implémenter la page contenant les détails d'un groupe

* Insérer le nom du groupe en grand et centré au-dessus de la page ***(Mockup 3)***.
* Insérer un titre **description du groupe** ***(Mockup 3)***.
* Insérer sous le titre **description du groupe** la description du groupe ***(Mockup 3)***.
* Afficher la liste des courses d'un utilisateur ***(TS 9.3)***.
* Récupérer la description du groupe à l'aide de la requête API ***/server/api/group/:group_id***.

### TS 9.3 : Implémenter la liste de course

* Implémenter un tableau avec 5 colonnes ***(Mockup 3)***.
  * colonne 1 : les images représentant l'élément, sans titre dans la *<td>* de la *<th>*.
  * colonne 2 : le nom des produits, avec le titre **Produit** dans la *<td>* de la *<th>*.
  * colonne 3 : le pseudonyme de l'utilisateur ayant introduit le produit dans la liste, avec le titre **Username** dans la *<td>* de la *<th>*.
  * colonne 4 : la quantité d'élément à acheter, avec le titre **Quantité** dans la *<td>* de la *<th>*.
  * colonne 5 : les actions pouvant être effectuées sur l'élément, avec le titre **Actions** dans la *<td>* de la *<th>*.
* Récupérer les éléments consitutif de la liste de courses grâce à la requête API ***/server/api/shoppingList/:group_id***
* Afficher ces éléments dans la liste ***(Mockup 3)***.
* Si la liste est vide, remplacer le tableau par la phrase : **Ce groupe n'a aucun élément dans sa liste de courses pour le moment !** ***(Mockup 4)***.

### TS 9.4 : Attribuer automatiquement un groupe personnel lorsqu'un utilisateur s'inscrit au site

* Modifier la requête api /server/api/signup.
* Si l'utilisateur est bien enregistré dans la base de données, créer un nouveau groupe et y ajouter le nouvel utilisateur
  * Générer automatiquement le nom du groupe en concaténant : **"Liste personnelle ** + **<pseudonyme_utilisateur>"**
  * Générer automatiquement la description du groupe en lui attribuant la phrase suivant : **"Votre groupe personnel. Vous êtes le seul à pouvoir y accéder et en voir le contenu."**
  * Attribuer à l'utilisateur son groupe personnel.

### TS 9.5 : Implémentation des requêtes API

#### requête API : /server/api/shoppingList/:group_id

* **Type** : GET
* **Input** : Aucuns, c'est le paramètre **:group_id** dans l'url qui permet de connaître le groupe pour lequel on veut la liste de course.
* **Output** : JSON avec les attributs suivants :

![list_output.png](img/list_output.png)

***success*** : état de la requête API.

***shoppingList*** : contient tous les éléments de la liste et leur détails :

* *product_name* : le nom du produit.
* *quantity* : la quantité de produit à acheter.
* *code* : le code barre du produit.
* *username* : le pseudonyme de l'utilisateur qui a introduit la demande d'achat pour ce produit.
* *id* : l'id du produit dans la table **ElementsListeCourse**.

#### la requête API : /server/api/group/:group_id

* **type** : GET

* **Input** : Aucuns, c'est le paramètre **:group_id** dans l'url qui permet de connaître le groupe dont on veut les détails.

* **output** : JSON avec les attributs suivants :

  ![personnal_group_output.png](img/personnal_group_output.png)

***success*** : état de la requête API.

***groupInfo*** : les informations sur le groupe

* **groupId** : id du groupe.
* **groupName** : le nom du groupe.
* **groupDescription** : la description du groupe.
* **users** : les utilisateurs ayant accès au groupe, ainsi que leurs informations utiles respective.
  * *username* : le pseudonyme de l'utilisateur
  * *email* : son email
  * *roleInThisGroup* : son rôle (son degré de permission) dans le groupe.

### TS 9.6 : La table ElementsListeCourse

La table doit contenir les colonnes suivantes :

![element_liste_course.png](img/element_liste_course.png)

* ***id_element*** : **primary key**, l'id d'une ligne de la table.
* **id_group_user** : *foreign key*, fait le lien avec la table **GroupsUsers**.
* **id_prod** : *foreign key*, fait le lien avec la table **Produits**
* **quantite** : *non-null*, la quantité du produit que l'on désire acheter.
* **date_ajout** : *non-null*, la date à laquelle le produit a été ajouté à la liste.
* **note** : *facultative*, information supplémentaire ajoutée. 

### TS 9.7 La table Produits

La table doit contenir les colonnes suivantes :

![produits.png](img/produits.png)

* ***id_prod*** : **primary key**, l'id d'un produit, c'est son code barre.
* **nom** : *non-null*, le nom du produit.
* **temps_d'expiration_moyen** : *non-null*, le temps moyen pour que le produit expire.
* **allergene** : *facultatif*, si le produit est un allergène.
* **categorie** : *non-null*, la catégorie d'aliment du produit.
* **is_new_product** : *non-null*, permet de savoir si le produit est natif de la base de données, ou s'il a été ajouté par un utilisateur.
* **ingredients** : *non-null*, les éléments constitutif du produit. défini à "none" s'il n'y en a pas.

## Mockups

### Mockup 1 

![personnal_attr.png](img/personnal_attr.png)

### Mockup 2

![group_highligh.png](img/group_highligh.png)

### 

### Mockup 3 

![personnal_list_items.png](img/personnal_list_items.png)

### Mockup 4 

![personnal_list_empty.png](img/personnal_list_empty.png)

## Critères d'acceptation

	*	Etant donné que je suis un utilisateur pas encore inscrit, lorsque je m'inscris au site web, alors le système m'attribue automatiquement un groupe personnel.
	*	Etant donné que je suis un utilisateur connecté au site web, lorsque je vais sur l'onglet groupe du site web, alors je vois toujours au minimum mon groupe personnel.
	*	Etant donné que je suis un utilisateur connecté au site web et que je veux avoir un groupe pour moi seul, lorsque clique sur le nom de mon groupe personnel, dans l'onglet groupe du site web, alors le système affiche une barre de navigation en enlevant l'options "membres" de celle-ci .
	*	Etant donné que je suis un utilisateur cherchant à avoir accès aux fonctionnalités des groupes pour son utilisation personnelle exclusivement, lorsque j'accède aux fonctionnalités du groupe personnel, alors le système me propose les mêmes fonctionnalités que pour un groupe classique.

## Liens utiles

### cartes Trello liées

* [US 9](https://trello.com/c/iZMiTWxS/33-us-9-liste-de-courses-perso)

* [TS 9.1](https://trello.com/c/R8NUXyJh/125-ts-91-nom-du-groupe-cliquable-redirection-vers-page-group)

* [TS 9.2](https://trello.com/c/T41Dcc2G/126-ts-92-impl%C3%A9menter-la-page-contenant-les-d%C3%A9tails-dun-groupe)

* [TS 9.3](https://trello.com/c/AmdlIZxj/127-ts-93-impl%C3%A9menter-la-liste-de-course)

* [TS 9.4](https://trello.com/c/OMhpJ1G1/128-ts-94-attribuer-automatiquement-un-groupe-personnel-lorsquun-utilisateur-sincrit-au-site)

* [TS 9.5](https://trello.com/c/53cfgS8U/129-ts-95-impl%C3%A9mentation-des-requ%C3%AAtes-api)

* [TS 9.6](https://trello.com/c/xVdhiqNd/130-ts-96-la-table-elementslistecourse)

* [TS 9.7](https://trello.com/c/MjsXgMTa/131-ts-97-la-table-produits)

  