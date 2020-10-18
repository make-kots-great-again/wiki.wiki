# Rapport de Sprint

## Sprint 2

Responsables : Anh-Emile Pham & Edwin Autome

### Lien vers la release

le site est actuellement hébergé sur Heroku:
- https://kotsapp.herokuapp.com/

nous avons mis en place le wiki dans un repository à part entier:
- https://github.com/make-kots-great-again/wiki/wiki

### Bilan du Sprint

Ce sprint a été le commencement du projet au niveau du code et programmation. Nous avons mis en place une base de données,
les éléments essentiels du site et un prototype de l'application mobile. Nous avons aussi commander nos composants pour 
la partie electronique du projet.
Nous avons mis en place nos SCRUM meeting afin de respecter les bases de la méthode SCRUM.
Les corrections et conseils donnés par les professeurs ont été apporté dans les outils organisationnels(Trello, Clockify, ...).

### Les avancements

**Front-end :**

Mise en place du site web
- page d'acceuil
- page de connection
- page d'inscription
- envoi de données vers la DB via API

**Back-end**

Mise en place de la DB:
- création des tables, requêtes et procédures
- implémentation de la DB sur l'hébergeur Heroku 

**Mobile**

- Page de login
- Connection via email/pseudo et mdp
- Envoi de données vers la BDD via l'API
- Prototypage de l'utilisation de la caméra mobile pour scanner des codes QR

### Récapitulatif des objectifs du Sprint

- Fin des mise en place des sites organisationnels
- Prototypage de l'application mobile
- Mise en place du site internet avec les fonctionnalités essentielles comme connection et inscription

#### Users Stories prévues

-   **User-Story 1:** création de compte utilisateurs

-   **User-Story 2:** Connexion d'un utilisateur

-   **User-Story 3:** Accès & modification données personnelles

-   **User-Story 4:** Obtention code QR de connexion

-   **User-Story 5:** Connexion mobile via mail/pseudo et mdp

-   **User-Story 5Bis:** Connexion mobile via un code QR

-   **User-Story 6:** Page d'accueil 

-   **User-Story 7:** Navigations onglets

-   **User-Story 8:** Accès aux groupes de l'utilisateur

#### Users Stories terminées

-   **User-Story 1:** création de compte utilisateurs

-   **User-Story 2:** Connexion d'un utilisateur

-   **User-Story 3:** Accès & modification données personnelles 

-   **User-Story 5:** Connexion mobile via mail/pseudo et mdp

-   **User-Story 6:** Page d'accueil 

-   **User-Story 7:** Navigations onglets

#### Timesheet

- Voici un lien vers notre raport [timesheet](https://github.com/make-kots-great-again/wiki/blob/main/Clockify_Summary_Report_01_10_2020-15_10_2020.pdf) pour ce sprint.

#### Schémas et Analyses

vous trouverez ci-dessous un schéma ORM de notre base de donnée dans son état actuel :

![schema ORM de la base de donnée](img/database_schema2.png)

- *Users* : contient les données relatives aux utilisateurs.
- *Groups* : contient les données relatives aux groupes.
- *GroupsUsers* : permet de faire le lien entre les tables Users et Groups, tout en spécifiant le degré de permission de l'utilisateur.
- *ElementListeCourse* : contient les données relatives à l'introduction d'une ligne d'une liste de course.
- *Details Element* : contient les données fixes relatives à tout élément d'une course ou du garde-manger.

#### Tests unitaires
On a quelques test unitaires pour nos services et nos entities. Mocha est le test runner utilisé pour effectuer nos tests. On a également le tests reports et le code coverage pour nos tests. 

La User-Story 3 à été implémentée et testée aussi bien du coté front-end qu'au back-end. Toutes les fonctionnalités n'ont cependant pas été testées et ce par manque de temps. 

#### Vélocité de l’équipe

Nous avons mis en place le système de points par rapport à la vitesse/difficulté d'une User-Story sur notre Trello.
Nous nous sommes rendus compte que la partie Web demandait un peu plus de temps que la partie mobile tant que le back-end n'avançait pas.

Récapitulatif des `points` pour ce sprint :

- Total de points prévus : **102**
- Total des points implémentés : **62**
- Total des points toujours en cours : **40**
- Total des points non entamés : **10**

Il est à noter que les **40** points en cours sont pour la plupart à moitié terminés. On pourrait donc estimer notre vélocité pour ce sprint à **82** points avec un efficacité de **± 80%** !

#### Objectif du prochain Sprint

- Finir l'US 5Bis due pour le sprint précédent (sprint 2)
- US 9
- US 10
- US 12
- US 13
- US 23


TEST