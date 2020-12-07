### (US 3) En tant qu’utilisateur j’aimerais avoir accès à mes données personnelles afin de pouvoir les visualiser et modifier au besoin.

#### Prérequis
- un utilisateur doit exister dans la DB. 
- la structure principale de la navbar.

#### Todo 
- Implémenter la page “profil”. (voir TS ci-dessous)
- Ajouter un bouton (ou élément cliquable) avec comme label "mon Profil" dans la
    barre de navigation. Lors d'un clique sur ce bouton l'utilisateur est redirigé vers la page "profil". 
- Implémenter le "mode édition" du profil. (voir TS ci-dessous)

#### Technical Task : page "profil 
- Récupérer les informations propre à l'utilisateur depuis la base de données via la requête API suivante: 
    > **GET /api/user/XXXX/** : récupération de toutes les informations
    personnelles du user ayant l'id XXXX tel que: photo, pseudo, nom, prénom, adresse
    mail.
    <br>:warning: En attendant les données du serveur, un `spinner`est affiché.
- Afficher les données personnelles de l’utilisateur. Voir mock-up ci-dessous. (l’image ne représente pas la style finale!)
- Ajouter un bouton “Modifier” en dessous de ces informations personnelles. Lors d'un clique sur celui-ci l'utilisateur doit, sans changer de page, passer en "mode édition". 

![ts3_1 mock](img/TS3_1_mock.png)

#### Technical Task : Modification du profil

- Afficher les données personnelles de l’utilisateur dans des champs : (voir mock-up ci-dessous)
  - **champ textuel** contenant le *Pseudo* actuel.
  - **champ textuel** contenant le *Nom* actuel.
  - **champ textuel** contenant le *Prénom* actuel.
  - **champ textuel** contenant l’adresse *Email* actuel.
  - **boutton** contenant le label "modifier mon mot de passe"
- Lors d'un clique sur le bouton “Modifier mon mot de passe” celui-ce fera apparaître un pop-up afin de pouvoir modifier le mot de passe. (voir Technical Task : Modification du mot de passe (ci-dessous)).
- Ajouter un bouton “Enregistrer”. Lors d'un clique sur celui-ci les étapes suivantes sont effectuées:
  1. Vérification de la validité des champs (email unique, ... voir validation lors de la création d'un user)
     - Si la vérification échoue : indiquer les champs qui pose problème ( la bordure du champ est rouge et en dessous de celui-ci, un texte affiche l'excepetion générée).
     - Si la vérification passe, les données sont envoyée à la DB via la requête API suivante :
    > **PUT /api/user/XXXX/** : permet de mettre à jour les informations
    personnelles de l’utilisateur avec l'id XXXX tel que: photo, pseudo, nom, prénom,
    adresse mail.

  2. Sortir du “mode édition” (et donc revenir sur à la consultation du profil).

- Ajouter un bouton “Annuler”. Lors d'un clique sur ce bouton, toutes les modifications effectués sont oubliée et on sort du “mode édition”.

![ts3_2 mock](img/TS3_2_mock.png)

#### Technical Task : Modification du mot de passe

- Lors d'un clique sur le bouton "modifier mot de passe" un pop-up avec le label “Modifier mot de passe” doit s'ouvrir contenant :
  1. Un **label** avec en dessous un **champ textuel** :
     - Le label contient l’inscription : *Mot de passe actuel*
     - Le champ textuel est initialement vide
     - Le champ textuel est obligatoire
  2. Un **label** avec en dessous un **champ textuel** :
     - Le label contient l’inscription : *Nouveau mot de passe*
     - Le champ textuel est initialement vide
     - Le champ textuel est obligatoire
  3. Un **label** avec en dessous un **champ textuel** :
     - Le label contient l’inscription : *Confirmer nouveau mot de passe*
     - Le champ textuel est initialement vide
     - Le champ textuel est obligatoire
  4. Un **bouton** “Enregistrer”
  5. Un **bouton** “Annuler” qui ferme le pop-up sans enregistrer les modifications.
  
* **Remarques** :
    - Tout clique en dehors du pop-up doit fermer celui-ci sans enregistrer les modifications.
    - Tant que le nouveau mot de passe ne remplit pas les contraintes minimales, la bordure du champ est rouge et en dessous de celui-ci, un texte affiche les contraintes.
    - Tant que la confirmation du nouveau mot de passe ne correspond pas au nouveau mot de passe du champ précédent, la bordure de ce champ-ci est rouge et un texte en dessous de ce champ indique que les mots de passes ne coïncident pas.
    - Lors du clique sur le bouton **enregistrer**, une vérification est faite afin de vérifier que le mot de passe actuel correspond bien au mot de passe encoder dans le champ **mot de passe actuel**
    
    
    **Validation des champs :**
    1. Validations des champs est OK :
       1. Le nouveau mot de passe est encrypté et modifier dans la base de données via L’API.
          
      > **PATCH /api/user/password/XXXX/** : permet de mettre à jour le mot de passe de l’utilisateur avec l'id XXXX.
    2. Le pop-up est fermé
       
    2. Validations des champs est NOK :
       - Le pop-up tremble et la bordure du champ **mot de passe actuel** devient rouge.
       - Un texte rouge en dessous de ce champ indique que le mot de passe est incorrecte.
       - Quand l’utilisateur clique sur le champ **mot de passe actuel** son contenu est effacé et la bordure rouge ainsi que le texte d’erreur disparaissent.

#### Validation de la US:
- En tant qu'utilisateur je peux consulter mes données personnelles dans un espace "profil".
- En tant qu'utilisateur je peux modifier ces données.
- En tant qu'utilisateur je peux modifier mon mot de passe. 

#### Tests: 

**Backend :**
![BEnd_UserService_UTests](img/BEnd_UserService_UTests.png)
![BEnd_Routes_ITests](img/BEnd_Routes_ITests.png)

**Fronted :**
![FEnd_ProfileComp_UTests](img/FEnd_ProfileComp_UTests.png)
![FEnd_ProfileService_UTests](img/FEnd_ProfileService_UTests.png)
![FEnd_QrGen_UTests](img/FEnd_QrGen_UTests.png)

---

### Liens utiles :
- **Cartes Trello :**
  - [US 3](https://trello.com/c/3hId0L9H)
  - [TS 3.1](https://trello.com/c/VF1KciHH)
  - [TS 3.2](https://trello.com/c/vEytJ7e0)
  - [TS 3.3](https://trello.com/c/jbK656mW)
- **Code source :**
    (principales fonctions)
  - Front-end :
    - [service: `getUserById`, `putUser`, `patchUserPwd`](https://github.com/make-kots-great-again/web/blob/master/client-side/src/app/core/services/user.service.ts)
    - [profile](https://github.com/make-kots-great-again/web/tree/master/client-side/src/app/features/components/profile)
  - Back-end :
    - [routes](https://github.com/make-kots-great-again/web/blob/master/server-side/routes/users.js)
    - [services: `listOneUser`, `putUser` et `patchUserPwd`](https://github.com/make-kots-great-again/web/blob/master/server-side/services/userService.js)
    - [repository: `put`, `patchPwd`et `findById`](https://github.com/make-kots-great-again/web/blob/master/server-side/repository/userRepository.js)
    - [controllers: `getOneUser`, `putOneUser` et `patchUserPwd`](https://github.com/make-kots-great-again/web/blob/master/server-side/controllers/userController.js)
    - [tests: `list-one-user`, `put-one-user`](https://github.com/make-kots-great-again/web/blob/master/server-side/tests/unit-tests/services/user-service.js)

- **Temps Clockify :**
  - [clocky](https://clockify.me/shared/5f99889db384876263e06d0b)
    > Temps consacré à la US assez élevé car il a fallu que j'apprenne dans la foulée comment utiliser `Angular` et `NodeJs`!