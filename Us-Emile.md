## (US 2) En tant qu’utilisateur j’aimerais pouvoir me connecter afin d’avoir accès à mon compte.

### Todo front end
- Implémenter la page “connection” comportant un formulaire
    de connection.
- Ajouter un bouton (ou élément cliquable) avec comme label "connection" dans la
    barre de navigation. Lors d'un clique sur ce bouton l'utilisateur est redirigé vers la page "connection". 

### Technical Task : page "connection" et formulaire de connection

Le formulaire doit être constitué des éléments suivants :

1.  Un **label** suivit d’un **champ textuel** sur une ligne:
    -   Le label contient l’inscription : *Email*.
    -   Vérifier la validité de l’email : présence d’un “@” dans le mail
        et d’un “.” après le “@”.
    -   Ce champ est obligatoire.

2.  Un **label** suivit d’un **champ textuel** sur une ligne:
    -   Le label contient l’inscription : *Mot de passe*.
    -   ce champ ne doit pas être vu en clair
    -   Ce champ est obligatoire.

### Technical Task : Backend API
- Envoyez les informations propre à l'utilisateur vers la base de données via la requête API suivante:
    
    > **POST /api/login** : envoi des identifiants de l'utilisateur (E-mail et Mot de passe)

* **type** : POST

* **Input** : Pseudo et Mot de passe
    
* **output** : JSON avec les attributs suivants

![login_JSON.JPG](img/login_JSON.JPG)

### Technical Task : autre
- Permettre à l'utilisateur de garder la connection pour un certain temps avec un système de token
- rediriger l'utilisateur vers la page d'accueil lorsqu'il s'est connecté à son compte   

### Validation de la US:
- En tant qu'utilisateur je peux me connecter à mon compte.
- En tant qu'utilisateur je suis rediriger vers la page d'accueil après ma connection.
- En tant qu'utilisateur je peux aller sur mon profil (voir US3). 

### Mockups

![loginScreen.JPG](img/loginScreen.JPG)

## (US E9) En tant qu'utilisateur j'aimerais pouvoir introduire facilement la quantité que j'aimerais ajouter ou enlever à la réserve afin de mettre à jour celle-ci.

### Todo LCD
- Implementer un affichage sur le LCD qui permettra d'afficher la quantité que l'utilisateur veut modifier.
- Implementer un affichage sur le LCD qui permettra d'afficher un système de confirmation.

### Technical Task 
- Implementer une méthode qui permettra à l'utilisateur d'utilisé l'encodeur rotatif pour faire des actions tels que modifier la quantité de produit. 
- Implementer une méthode qui permettra à l'utilisateur d'utilisé l'encodeur rotatif pour faire des actions tels que choisir un choix dans la confirmation.

![](./img/setQuantity.gif)

### Validation de la US:
- En tant qu'utilisateur je peux choisir la quantité de produit avec l'affichage sur le LCD
- En tant qu'utilisateur je peux confirmer mon action


---

## (US E10) En tant qu'utilisateur j'aimerais pouvoir modifier le temps de péremption standard du produit (en jour) afin de pouvoir faire correspondre ce temps avec la réalité.

### Todo LCD
- Implementer un affichage sur le LCD qui permettra d'afficher le nombre de jour que l'utilisateur veut modifier.
- Implementer un affichage sur le LCD qui permettra d'afficher un système de confirmation.

### Technical Task 
- Implementer une méthode qui permettra à l'utilisateur d'utilisé l'encodeur rotatif pour faire des actions tels que modifier la temps moyen de péremption d'un produit. 
- Implementer une méthode qui permettra à l'utilisateur d'utilisé l'encodeur rotatif pour faire des actions tels que choisir un choix dans la confirmation.

![](./img/Peremption.gif)

### Validation de la US:
- En tant qu'utilisateur je peux choisir le temps moyen de péremption d'un produit.
- En tant qu'utilisateur je peux confirmer mon action.