<center> <h1> Documentation et schémas </h1> </center>

## Schéma de la base de données :

Schéma final de notre base de données :

![](img/database_Sprint_5.png)

## Documentation des tables de la base de données :

### Users

La table permettant de stocker les données relatives aux utilisateurs :

* ***id_user*** : *Clé primaire*. champ texte uuidv4 contenant l'identifiant unique d'un utilisateur.
* **nom** : varchar. Champ texte contenant le nom d'un utilisateur.
* **prénom** : varchar. Champ texte contenant le prénom d'un utilisateur.
* **email** : varchar. Champ texte contenant l'adresse mail d'un utilisateur.
* **username** : varchar. Champ texte contenant le pseudonyme d'un utilisateur
* **password** : varchar. Champ texte contenant le mot de passe hashé d'un utilisateur.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### Groups

La tabe permettant de stocker les données relatives aux groupes. Un groupe est une association de plusieurs Utilisateurs dans le but de partager une liste de courses et une réserve :

* **id_group** :  *Clé primaire*. champ texte uuidv4 contenant l'identifiant unique d'un group.
* **nom** : varchar. Champ texte contenant le nom d'un groupe.
* **description_optionnelle** : varchar. Champ texte optionnel contenant la description d'un groupe.
* **created_at** : datetime. Champ obligatoire de Postgresql. Contient la date de création de la donnée.
* **updated_at** : datetime. Champ obligatoire de Postgresql. Contient la dernière date de modification de la donnée.

### groupsUsers

### ElementsListeCourse

### Produits

### Reserve

