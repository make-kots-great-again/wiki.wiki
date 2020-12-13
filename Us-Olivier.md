### US 1 : Création de compte

---

### Table des matières

- [Description de la US](#description-de-la-us)
- [Description detaille](#description-detaille)
- [Comportement attendu](#comportement-attendu)
- [Validation de la US](#Validation-de-la-US)
- [Tests mis en place](#tests-mis-en-place) 
- [Liens utiles](#Liens-utiles)

---

### Description de la US

(US 1) En tant que visiteur j’aimerais pouvoir créer un compte afin de pouvoir accéder 
au service proposé.

---

#### Prérequis

- Pas de prérequis la US1 apart mise en place de technologies utilisé. 

---

### Description detaille

##### Front end

-   Implémenter une page d’accueil sur laquelle on tombera lorsqu’on se connectera au site.

-   Implémenter sur la page d’accueil un bouton dans le coin en haut à
    droite. Le bouton doit porter l’inscription “s’inscrire”.

-   Implémenter une page d’inscription comportant un formulaire d’inscription.

-   Quand le bouton est cliqué, un message apparait sur le site "confirmer votre mail" et 
    il doit rediriger vers la page de connexion. 

##### Technical Task : formulaire d’inscription  

<h3 align="center">
    <a>
    <img src="./img/US_1_mock.png" width="670" height="400" alt="">
    </a>
</h3>

Le formulaire doit être constitué des éléments suivants :

1.  Un **label** suivit d’un **champ textuel** sur une ligne : 

    -   Le label contient l’inscription : *pseudonyme*.

    -   Le champ textuel est limité à 40 caractères max & 4 caractères min.
    
    -   Ce champ est obligatoire.

2.  Un **label** suivit d’un **champ textuel** sur une ligne :

    -   Le label contient l’inscription : *Nom*.

    -   Le champ textuel est limité à 40 caractères max & 4 caractères min.

    -   Ce champ est obligatoire.

3.  Un **label** suivit d’un **champ textuel** sur une ligne :

    -   Le label contient l’inscription : *Prénom*.

    -   Le champ textuel est limité à 40 caractères max & 4 caractères min.

    -   Ce champ est obligatoire.

4.  Un **label** suivit d’un **champ textuel** sur une ligne :

    -   Le label contient l’inscription : *Email*.

    -   Le champ textuel est limité à 100 caractères max.

    -   Vérifier la validité du courrier électronique : présence d’un “@” dans le mail
        et d’un “.” après le “@”.
        
    -   Juste après le `champ textuel` doit se trouver soit une image
        d’une croix rouge (courrier électronique n'est pas valide) ou d’un V vert
        (courrier électronique est valide).
        
        *   courrier électronique n'est pas valide
            <h3 align="center">
              <a>
              <img src="./img/US_4_mock.png" width="490" height="95" alt="">
              </a>
            </h3>
                
        *   courrier électronique est valide
            <h3 align="center">
              <a>
              <img src="./img/US_5_mock.png" width="490" height="85" alt="">
              </a>
            </h3>

    -   Ce champ est obligatoire.

5.  Un **label** suivit d’un **champ textuel** sur une ligne :

    -   Le label contient l’inscription : *Mot de passe*.

    -   Le champ textuel est limité à 30 caractères max.

    -   Sous le champ doit se trouver une zone de texte indiquant l’état
        de validité du mot de passe. Indique aussi ce qu’il manque pour
        que le mot de passe soit valide

    -   Vérifier si le mot de passe est valide : il doit contenir au
        moins une **majuscule**, un **chiffre** et il doit faire plus
        que **8 caractères de long**.

    -   Ce champ est obligatoire.

6.  Un **label** suivit d’un **champ textuel** sur une ligne :

    -   Le label contient l’inscription : *Vérification Mot de passe*.

    -   Le champ textuel est limité à 30 caractères max.

    -   Juste après le `champ textuel` doit se trouver soit une image
        d’une croix rouge (la vérification est fausse) ou d’un V vert
        (la vérification est juste).
        
        *   la vérification est juste
            <h3 align="center">
              <a>
              <img src="./img/US_3_mock.png" width="490" height="90" alt="">
              </a>
            </h3> 
        
        *   la vérification est fausse
            <h3 align="center">
              <a>
              <img src="./img/US_2_mock.png" width="460" height="110" alt="">
              </a>
            </h3> 
             
    -   Ce champ est obligatoire.

7.  Un **bouton** portant le nom “S'inscrire” est uniquement actif :

    -   Si tous les champs obligatoires sont remplis, que le mot de
        passe est valide et que le courrier électronique est correct, il enregistre le
        nouvel utilisateur dans la base de données et affiche un message.
        
        ![ts3_1 mock](img/US_6_mock.gif) 

8.  Un **bouton** portant le nom “S'inscrire” est uniquement désactivé :

    -   Si un ou plusieurs champs du formulaire sont incorrectes : entouré de rouge
        les champs incorrects et affiche le message “champs incorrects”.
        
        ![ts3_1 mock](img/US_7_mock.gif) 
        
---

##### Technical Task : Backend API

-   **requête /server/api/signup** : méthode POST. Reçois dans le body un `JSON` 
    avec les champs suivant :
    
    ```json
    {
        "username": "projet123",
        "firstName": "projet",
        "lastName": "projet",
        "email":"projet@gmail.com",
        "password":"projet"
    }
    ```
    
    *   Si tout se passe bien, le serveur envoie un code HTTP 201 et la réponse suivante en 
        body de la requête : 
        
        ![ts3_1 mock](img/US_8_mock.gif)
    
    *   Si l'utilisateur existe déjà, le serveur envoie un code HTTP 409 et la réponse 
        suivante en body de la requête : 
            
        ![ts3_1 mock](img/US_9_mock.gif)
        
    *   Si un ou plusieurs champs obligatoires du `JSON` envoyé sont incorrectes/absents, 
        le serveur envoie un code HTTP 404 et la réponse suivante en body de la requête : 
                
        ![ts3_1 mock](img/US_10_mock.gif)
    
##### Technical Task : Database (PostgreSQL)

-   Création d'une base de données `kots`

-   Création de la table `users` qui comporte les colonnes suivantes :

    1.  `userId` : [uuidv4](https://www.npmjs.com/package/uuidv4 "uuidv4"), auto-généré, primary key

    2.  `username` : varchar(40) unique

    3.  `firstName` : varchar(40)

    4.  `lastName` : varchar(40)
    
    5.  `password` : mot de passe hashé par [bcrypt](https://www.npmjs.com/package/bcrypt "bcrypt")

    6.  `email` : varchar(100) unique validé par [email-validator](https://www.npmjs.com/package/email-validator "email-validator")

-   Création de l'utilisateur dans la table `users` :

    ![ts3_1 mock](img/US_11_mock.gif)

----

### Comportement attendu

L'utilisateur va remplir tous champs obligatoires du formulaire d'inscription et le button 
"S'inscrire" s'active afin qu'il puisse créer un compte.

Si un ou plusieurs champs du formulaire sont incorrectes, un message d'erreur est affiché sur 
le champ contenant l'erreur. 

Si le pseudo ou le mail choisi sont déjà présent dans notre base de données, un message 
d'erreur est affiché. 

---

### Validation de la US

- En tant que visiteur du site, j’aimerais pouvoir créer un compte afin de pouvoir accéder 
 au service proposé.e peux créer un compte".
 
---

### Tests mis en place

#### Test unitaire de l'entité User

**Vérifie tous les champs que comporte un utilisateur dans notre système.**

<h3 align="center">
  <a>
    <img src="./img/US_12_mock.png" width="600" height="580" alt="">
  </a>
</h3>

#### Test d'intégration pour la route /signup

**Vérifie si la route /signup permet de créer un utilisateur.**
**Vérifie qu'on peut pas créer deux utilisateurs ayant le même adresse mail ou username.**

<h3 align="center">
  <a>
    <img src="./img/US_13_mock.png" width="600" height="160" alt="">
  </a>
</h3>


### Liens utiles 
- **Cartes Trello :**
  - [US 1](https://trello.com/c/9tKHiSFU/20-us-1-cr%C3%A9ation-de-compte-utilisateur)
  - [TS 1.1](https://trello.com/c/fA7sfoAW/65-ts-11-cr%C3%A9er-la-page-dinscription)
  - [TS 1.2](https://trello.com/c/OvyArKKW/124-ts-12-impl%C3%A9menter-le-requ%C3%AAte-api-server-api-signup)
  - [TS 1.3](https://trello.com/c/Mso3PlFv/64-ts-13-cr%C3%A9er-la-table-user-dans-la-db)

