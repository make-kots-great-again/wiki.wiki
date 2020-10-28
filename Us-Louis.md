# (US 1) En tant que visiteur j’aimerais pouvoir créer un compte afin de pouvoir accéder au service proposé

## Prérequis

* **Aucuns**

## Todo front end

-   Implémenter une page d’accueil sur laquelle on tombera lorsqu’on se
    connectera au site ***(Voir Mockup 1)***.
-   Mettre comme titre à cette page d'acceuil **Kots app** ***(Voir Mockup 1)***.
-   Implémenter sur la page d’accueil un bouton dans le coin en haut à
    droite. Le bouton doit porter l’inscription **INSCRIPTION** ***(Voir Mockup 1)***.
-   Quand le bouton est cliqué, il doit renvoyer vers la page
    d’inscription.
-   Implémenter une page d’inscription comportant un formulaire
    d’inscription ***(Voir Mockup 2 et Mockup 3)*** .
-   Envoyer les données de l'utilisateur vers la base de donnée lors de la validation du formulaire.

## Todo Backend

* Implémenter la requête API : ***/server/api/signup***

## Todo Database

	*	Implémenter une table Users

## Mockups

### Mockup 1

![home.png](img/home.png)

### Mockup 2

![signup.png](img/signup.png)

### Mockup 3

![signup_error.png](img/signup_error.png)

## Technical Tasks

### Technical Task : formulaire d’inscription

Le formulaire doit être constitué des éléments suivants :

1. Un champ **Nom**

   * Limité à 40 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Un nom est requis* s'affiche en dessous.

2. Un champ **Prénom**

   * Limité à 40 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Un prénom est requis* s'affiche en dessous voir ***Mockup 3***.

3. Un champ **Pseudonyme**

   * Limité à 40 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Un pseudonyme est requis* s'affiche en dessous ***Mockup 3***.

4. Un champ **Adresse Mail**

   * Limité à 100 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Une addresse email est requise* s'affiche en dessous ***Mockup 3***.
   -   Il faut vérifier la validité de l’email : présence d’un “@” dans le mail et d’un “.” après le “@”.

5. Un champ **Mot de passe**

   * Limité à 30 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Un mot de passe est requis* s'affiche en dessous ***Mockup 3***.
   -   il faut vérifier si le mot de passe est valide : il doit contenir au moins une **majuscule**, un **chiffre** et il doit faire plus que **8 caractères de long**.

6. Un champ **Confirmez votre mot de passe**

   * Limité à 30 caractères maximum.

   -   Obligatoire.
   -   Si le champ n'est pas rempli, il est entouré de rouge.
   -   Si le champ n'est pas rempli, le message *Veuillez confirmer votre mot de passe* s'affiche en dessous ***Mockup 3***.
   -   il faut vérifier si le contenu du champ est équivalent au contenu du champ **mot de passe**.
   -   Si le contenu du champ n'est pas équivalent au champ mot de passe, il doit être entouré de rouge.
   -   Si le contenu du champ n'est pas équivalent au champ mot de passe, il doit afficher en-dessous *Les mots de passe ne correspondent pas* .

7. Un bouton **S'INSCRIRE**

   * Si tous les champs obligatoires sont valides, il envoye les données à la base de données à l'aide de la fonction API ***/server/api/signup***
   * Si un ou plusieurs champs sont incorrects, il ne fait rien.

##### Pour tous les champs :

Un champ obligatoire non-remplis doit afficher à sa droite symbole attention rouge ***Mockup 3***.

Un champ remplis doit afficher à sa droit un symbole de **V** vert ***Mockup 3***.

##### Pour le formulaire :

En vue de la User-story de vérification de l'addresse mail : mettre une ligne de texte *Un compte non-vérifié est supprimé après une semaine*. ***Vers la US ?***

En vue de la User-story de login d'un utilisateur inscrit : mettre un lien hyper-texte vide avec l'inscription : *Déjà un compte ? connectez-vous*. ***Vers la US 2***

### Technical Task : le bouton Inscription

* Quand le bouton est cliqué, il doit rediriger vers l'url suivante : **/register**.
* Il doit faire partie de la navbar du site ***Mockup 1, Mockup 2, Mockup 3***
* Il doit disparaître de la navbar une fois l'utilisateur connecté.

### Technical Task : Requête API /server/api/signup

- **type de la requête** : POST

- **Input de la requête** : JSON avec les attributs suivants : 

  ​														![api_signup.png](img/api_signup.png)

-   **Output de la requête** : JSON avec les attributs suivants :

    ![api_signup_output.png](img/api_signup_output.png)

    l'attribut **success** permet de savoir si la requête aboutie ou non.

    l'attribut **message** permet d'avoir une explication textuelle de l'état de l'attribut **success**.

    L'attribut **user** contient les données de l'utilisateur telles qu'elles ont été stockées dans la base de données. Si une erreur survient durant l'enregistrement de l'utilisateur, l'attribut **user** ne sera pas dans le JSON.

    **Attention : ** ne pas faire attention à l'attribut ***personnalGroup*** c'est un ajout dû à une autre User-Story.

### Technical Task : ajout de la table Users

-   Cette table doit comporter les colonnes suivantes :
    1.  ID : UUIDv4, autoincrement, primary key.
2.  USERNAME : varchar(40).
    3.  NAME : varchar(40).
4.  FIRSTNAME : varchar(40).
    5.  PASSWORD : hash512 avec sel.
6.  SALT : le salage utilisé pour le password.
    7.  EMAIL : varchar(100) unique.
8.  UPDATED_AT : champ obligatoire lors de la création d'une table avec PostgreSQL.
    9.  CREATED_AT : champ obligatoire lors de la création d'une table avec PostgreSQL.

## Critères d'acceptation

	*	Les points des 3 ***TODOs*** doivent être implémentés.
	*	Les ***Technical Tasks*** doivent être implémentées.
	*	La documentation doit être faites.
	*	Les tests unitaires (s'il en faut) doivent être implémentés.

## Liens utiles

### cartes trellos liées

* [US 1](https://trello.com/c/9tKHiSFU/20-us-1-cr%C3%A9ation-de-compte-utilisateur)
* [TS 1.1](https://trello.com/c/fA7sfoAW/65-ts-11-cr%C3%A9er-la-page-dinscription)
* [TS 1.2](https://trello.com/c/OvyArKKW/124-ts-12-impl%C3%A9menter-le-requ%C3%AAte-api-server-api-signup)
* [TS 1.3](https://trello.com/c/Mso3PlFv/64-ts-13-cr%C3%A9er-la-table-user-dans-la-db)