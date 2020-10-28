#### (US 2) En tant qu’utilisateur j’aimerais pouvoir me connecter afin d’avoir accès à mon compte.

##### Todo front end
- Implémenter la page “connection” comportant un formulaire
    de connection.
- Ajouter un bouton (ou élément cliquable) avec comme label "connection" dans la
    barre de navigation. Lors d'un clique sur ce bouton l'utilisateur est redirigé vers la page "connection". 

##### Technical Task : page "connection" et formulaire de connection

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

##### Technical Task : Backend API
- Envoyez les informations propre à l'utilisateur vers la base de données via la requête API suivante:
    
    > **POST /api/login** : envoi des identifiants de l'utilisateur (E-mail et Mot de passe)

##### Technical Task : autre
- Permettre à l'utilisateur de garder la connection pour un certain temps avec un système de token
- rediriger l'utilisateur vers la page d'accueil lorsqu'il s'est connecté à son compte   

##### Validation de la US:
- En tant qu'utilisateur je peux me connecter à mon compte.
- En tant qu'utilisateur je suis rediriger vers la page d'accueil après ma connection.
- En tant qu'utilisateur je peux aller sur mon profil (voir US3). 