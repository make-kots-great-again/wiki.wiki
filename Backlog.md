# Backlog

## User-Stories

1.  (US 1) En tant que visiteur j’aimerais pouvoir créer un compte afin
    de pouvoir accéder au service proposé.

2.  (US 2) En tant qu’utilisateur j’aimerais pouvoir me connecter afin
    d’avoir accès à mon compte.

3.  (US 3) En tant qu’utilisateur j’aimerais avoir accès à mes données
    personnelles afin de pouvoir les visualiser et modifier au besoin.

4.  (US 4) En tant qu’utilisateur j’aimerais pouvoir consulter le code
    QR associé à mon compte afin de me logger rapidement sur l’app
    mobile.

5.  (US 5) En tant qu’utilisateur j’aimerais pouvoir me connecter par le
    biais d’un code QR ou des mon identifiant & mot de passe afin de
    lier mon application mobile à mon compte (web).

6.  (US 6) En tant que visiteur j’aimerais avoir une page d’accueil afin
    d’avoir plus d’informations sur le service proposé.

7.  (US 7) En tant qu’utilisateur j’aimerais pouvoir naviguer entre les
    différentes fonctionnalités du site afin de pouvoir les
    consulter/utiliser.

8.  (US 8) En tant qu’utilisateur j’aimerais pouvoir avoir un aperçu de
    tous les groupes auxquelles j’appartient afin de les consulter.

9.  (US 9) En tant qu’utilisateur j’aimerais avoir accès à une liste de
    courses personnelle afin que personne ne puisse les voir.

10. (US 10) En tant qu’utilisateur j’aimerais pouvoir ajouter des
    éléments dans une liste de course afin de la remplir.

11. (US 11) En tant qu’utilisateur j’aimerais pouvoir créer un
    groupe/une association afin de pouvoir réunir d’autres utilisateurs.

12. (US 12) En tant qu’admin de groupe j’aimerais pouvoir ajouter des
    utilisateurs au groupe afin de peupler celui-ci.

13. (US 13) En tant qu’utilisateur j’aimerais pouvoir consulter la liste
    de course d’un groupe afin de pouvoir visualiser ce qu’il faut
    acheter.

14. (US 14) En tant qu’utilisateur j’aimerais pouvoir entrer dans un
    mode “achat” afin d’avoir accès à une liste composée de mes courses
    personnelles et celle de mon groupe actif

15. (US 15) En tant qu’utilisateur (en mode achat) j’aimerais pouvoir
    distinguer mes courses de celles du groupe afin de savoir pour
    j’achète un éléments de dite liste.

16. (US 16) En tant qu’utilisateur j’aimerais pouvoir cocher dans une
    liste de courses les éléments que je suis en train d’acheter afin de
    visualiser ce qu’il me reste à acheter durant ces courses.

17. (US 17) En tant qu’utilisateur admin, j’aimerais pouvoir modifier le
    nom d’un groupe, afin qu’il puisse correspondre à mes envies du
    moment

18. (US 18) En tant qu’utilisateur j’aimerais pouvoir quitter un groupe
    afin de ne plus faire partie de celui-ci.

19. (US 19) En tant qu’admin d’un groupe j’aimerais pouvoir désigner un
    nouvel admin afin de permettre à un autre utilisateur du groupe de
    devenir le nouvel admin.

20. (US 20) En tant qu’admin d’un groupe j’aimerais pouvoir supprimer
    celui-ci afin de pouvoir l’enlever de mes groupes personnels lorsque
    celui-ci n’a plus d’utilité.

21. (US 21) En tant qu’utilisateur j’aimerais pouvoir modifier la
    position d’un élément (drag&drop et pour tout type de liste) afin de
    trier une liste avant de faire mes courses.

22. (US 22) En tant que visiteurs j’aimerais avoir accès à des
    informations afin de pouvoir contacter les web-masters.

23. (US 23) En tant qu’utilisateur je dois pouvoir scanner un produit
    non-existant dans l’application afin de pouvoir l’ajouter
    manuellement à l’application en y ajoutant les informations de ce
    produit.

## Users-Stories en détails

### (US 1) En tant que visiteur j’aimerais pouvoir créer un compte afin de pouvoir accéder au service proposé


#### Todo front end

-   Implémenter une page d’accueil sur laquelle on tombera lorsqu’on se
    connectera au site.

-   Implémenter sur la page d’accueil un bouton dans le coin en haut à
    droite. Le bouton doit porter l’inscription “s’inscrire”.

-   Implémenter une page d’inscription comportant un formulaire
    d’inscription.

-   Quand le bouton est cliqué, il doit renvoyer vers la page
    d’inscription.

#### Technical Task : formulaire d’inscription

Le formulaire doit être constitué des éléments suivants :

1.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Username*.

    -   Le champ textuel est limité à 40 caractères max.

    -   Sous le champ doit se trouver l’inscription : “l’identifiant
        permettant de vous connecter au site”.

    -   Ce champ est obligatoire.

2.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Nom*.

    -   Le champ textuel est limité à 40 caractères max.

    -   Sous le champ doit se trouver l’inscription : “Votre nom de
        famille”.

    -   Ce champ est obligatoire.

3.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Prénom*.

    -   Le champ textuel est limité à 40 caractères max.

    -   Sous le champ doit se trouver l’inscription : “Votre Prénom”.

    -   Ce champ est obligatoire.

4.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Email*.

    -   Le champ textuel est limité à 100 caractères max.

    -   Sous le champ doit se trouver l’inscription : “Un email valide”.

    -   Vérifier la validité de l’email : présence d’un “@” dans le mail
        et d’un “.” après le “@”.

    -   Ce champ est obligatoire.

5.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Mot de passe*.

    -   Le champ textuel est limité à 30 caractères max.

    -   Sous le champ doit se trouver une zone de texte indiquant l’état
        de validité du mot de passe. Indique aussi ce qu’il manque pour
        que le mot de passe soit valide

    -   Vérifier si le mot de passe est valide : il doit contenir au
        moins une **majuscule**, un **chiffre** et il doit faire plus
        que **8 caractères de long**.

    -   Ce champ est obligatoire.

6.  Un **label** suivit d’un **champ textuel** sur une ligne:

    -   Le label contient l’inscription : *Vérification Mot de passe*.

    -   Le champ textuel est limité à 30 caractères max.

    -   Juste après le `champ textuel` doit se trouver soit une image
        d’une croix rouge (la vérification est fausse) ou d’un V vert
        (la vérification est juste).

    -   Ce champ est obligatoire.

7.  Un **bouton** portant l’inscription “valider” qui quand il est
    cliqué:

    -   Si tous les champs obligatoires sont remplis, que le mot de
        passe est valide et que l’email est correct, il enregistre le
        nouvel utilisateur dans la base de données. Ensuite, il renvoie
        sur la page d’accueil.

    -   Si un ou plusieurs champs sont incorrectes : entoure de rouge
        les champs incorrectes et affiche le message “champs
        incorrects”.

    -   L’enregistrement d’un utilisateur se fera grâce à l’adresse API
        **/server/api/signup**.

#### Technical Task : Backend API

-   **requête /server/api/signup** : méthode POST. Reçois dans le body
    un jsons avec les paramètres suivant : username, nom, prenom, email,
    password. Sauvegarde les paramètres dans la base de données. Revois
    un code 201 indiquant que la requête c’est bien passée.

#### Technical Task : Database

-   ajout de la table Users. Cette table doit comporter les colonnes
    suivantes :

    1.  `ID` : UUIDv4, autoincrement, primary key

    2.  `USERNAME` : varchar(40)

    3.  `NAME` : varchar(40)

    4.  `FIRSTNAME` : varchar(40)

    5.  `PASSWORD` : hash512 avec sel

    6.  `SALT` : le sel utilisé pour le password

    7.  `EMAIL` : varchar(100) unique

### (US 2) En tant qu’utilisateur j’aimerais pouvoir me connecter afin d’avoir accès à mon compte.


### (US 3) En tant qu’utilisateur j’aimerais avoir accès à mes données personnelles afin de pouvoir les visualiser et modifier au besoin.


#### Todo front end

-   Implémenter un bouton (ou élément cliquable) “Mon Profil” dans la
    barre de navigation.

-   Implémenter la page “Mon Profil”.

-   Implémenter l’interface de modification du profil.

-   Implémenter le pop-up de modification du mot de passe (au sein de
    l’interface de modification du profil).

#### Technical Task : page "Mon Profil 

-   Afficher les données personne les de l’utilisateur. Voir image
    ci-dessous. (l’image ne représente pas la style finale!)

-   Bouton “Modifier” afin de pouvoir passer en mode édition.

    ![ts3_1 mock](img/TS3_1_mock.png)

#### Technical Task : Modification du profil

-   Les données personnelles de l’utilisateur se transforme en champs :

    -   **champ textuel** contenant le *Pseudo* actuel.

    -   **champ textuel** contenant le *Nom* actuel.

    -   **champ textuel** contenant le *Prénom* actuel.

    -   **champ textuel** contenant l’adresse *Email* actuel.

-   Bouton “Enregistrer” afin de pouvoir enregistrer les modifications
    effectués et sortir du “mode édition”.

    -   La vérification de la validité des champs doit être appliqué
        (email unique,...)

    -   Si email non valide, toutes les autres informations sont quand
        même mise à jour.

-   Bouton “Annuler” afin de pouvoir annuler les modifications effectués
    et sortir du “mode édition”.

-   Bouton “Modifier mon mot de passe” se trouvant à coté du mot de
    passe. Ce bouton fera apparaître un pop-up afin de pouvoir modifier
    le mot de passe. (voir Technical Task : Modification du mot de
    passe).

    ![ts3_2 mock](img/TS3_2_mock.png)

#### Technical Task : Modification du mot de passe

-   création d’un pop-up “Modifier mot de passe” contenant :

    1.  Un **label** avec en dessous un **champ textuel** :

        -   Le label contient l’inscription : *Mot de passe actuel*

        -   Le champ textuel est initialement vide

        -   Le champ textuel est obligatoire

    2.  Un **label** avec en dessous un **champ textuel** :

        -   Le label contient l’inscription : *Nouveau mot de passe*

        -   Le champ textuel est initialement vide

        -   Le champ textuel est obligatoire

    3.  Un **label** avec en dessous un **champ textuel** :

        -   Le label contient l’inscription : *Confirmer nouveau mot de
            passe*

        -   Le champ textuel est initialement vide

        -   Le champ textuel est obligatoire

    4.  Un **bouton** “Enregistrer”

    5.  Un **bouton** “Annuler” qui ferme le pop-up sans enregistrer les
        modifcations

    6.  Remarques :

        -   Tant que le nouveau mot de passe ne remplit pas les
            contraintes minimales, la bordure du champ est rouge et en
            dessous de celui-ci, un texte affiche les contraintes.

        -   Tant que la confirmation du nouveau mot de passe ne
            correspond pas au nouveau mot de passe du champ précédent,
            la bordure de ce champ-ci est rouge et un texte en dessous
            de ce champ indique que les mots de passes ne coïncident
            pas.

        -   Lors du clique sur le bouton **enregistrer**, une
            vérification est faite afin de vérifier que le mot de passe
            actuel correspond bien au mot de passe encoder dans le champ
            **mot de passe actuel**

    7.  Validations des champs est OK :

        1.  Le nouveau mot de passe est encrypté et modifier dans la
            base de données via L’API.

        2.  Le pop-up est fermé

    8.  Validations des champs est NOK :

        1.  Le pop-up tremble et la bordure du champ **mot de passe
            actuel** devient rouge.

        2.  Un texte rouge en dessous de ce champ indique que le mot de
            passe est incorrecte.

        3.  Quand l’utilisateur clique sur le champ **mot de passe
            actuel** son contenu est effacé et la bordure rouge ainsi
            que le texte d’erreur disparaissent.

#### Todo API

-   **GET /api/user/X/** : récupération de toutes les informations
    personnelles du user X tel que photo, pseudo, nom, prénom, adresse
    mail.

-   **PATCH /api/user/X/** : permet de mettre à jour les informations
    personnelles de l’utilisateur tel que photo, pseudo, nom, prénom,
    adresse mail.

-   **PATCH /api/user/X/password/** : permet de mettre à jour le mot de
    passe de l’utilisateur.


