
# Rapport de Sprint

## Sprint 3

##### Responsables : 

* **_Morgan Valentin_**
* **_Olivier Niyonkuru_**

---

### Lien vers la release

Platforme | Lien & Détails
---------|----------|
 **Web** | https://kotsapp.herokuapp.com/ (Héberger sur Héroku)
 **Mobile** | Bientôt disponible !
 **Electronique** | Disponible à la fin du projet (release matériel)

---

### Bilan du Sprint

Ce sprint est la continuation du sprint précédent. Nous avons pu récupérer le module électronique et commencer à programmer dessus. Quelques mise à jour dans la base de données (ajout de produits,...). Nous avons ajouter des fonctionnalité au niveau de la gestion des groupes (modification, suppression,...). Pour ce qui est du mobile, on peut visualiser les différentes listes de course d'un utilisateur ainsi que les éléments présents dans celles-ci. On peut également s'authentifier via un code QR.

---

### Les avancements

**Web** :

- Mise en place de liste personnelle.
- Modification du nom d'un groupe.
- Suppresion d'un groupe.
- Création de groupe.
- Création d'une liste de course par groupe.
- Ajout d'un produit dans une liste de course.
- Suppresion de produit d'une liste de course.
- Quitter un groupe.

**Mobile** :

- Identification via code QR
- Accès au listes de groupes
- Accès au listes individuelle
- Consultation des éléments de listes (groupes + individuelle)

**Electronique** :

- On a désormais le matériel pour la partie électronique.
- Connectivité à internet via arduino (de manière automatique ou manuel).
- Méthodes qui ont été réalisé faisant parti d'un tout (seront utilisé plus tard dans le projet).

---

### Récapitulatif des objectifs du Sprint

#### Users Stories prévues

##### Web

* **US 4** : Obtention de code QR de connexion.
* **US 8** : Accès aux groupes de l'utilisateur.
* **US 10** : Ajouter produit dans une liste
* **US 11** : Création de groupes
* **US 12** : Inviter memebres dans un groupe
* **US 13** : Consultation liste de course d'un groupe
* **US 17** : Modification nom de groupe
* **US 18** : Quitter groupe
* **US 20** : Suppression de groupe

##### Mobile

* **US M3** : Affichage du username dans la page suivant le log in.
* **US M4** : Sélectionner une liste de course parmis plusieurs.
* **US M5** : Consultation liste de course d'un groupe.
* **US M6** : Liste de course perso.

##### Electronique

* **US E1** : Création des templates pour les requêtes CRUD
* **US E2** : Connection auto wifi
* **US E9** : Introduire la quantité du produit.
* **US E10** : Introduire le temps de péremption moyen.

#### Users Stories terminées

Dans l'ensemble toutes les User-Stories ont été finies dans les temps.
Nous avons également mise en place une User-Storie prévue au sprint précédent :
* La **US M2** : Connexion Mobile (QR)
    * En tant qu’utilisateur j’aimerais pouvoir me connecter par le biais d'un code QR afin de lier mon application mobile à mon compte (web). 

---

#### Timesheet

Lien vers [clockify](https://clockify.me/shared/5f99a71a563e2f3495a3cc5e)

---

#### Schémas et Analyses

![](img/database_sprint3.png)

---

#### Tests unitaires

**Web**

* Nous avons pas mis en place d'autres tests pour l'instant, mais sera fait par la suite.

**Mobile**

* Quelques tests sont déjà mis en place, mais pas encore de test "robuste".
* Sera fait au prochain sprint.

**Electronique**

* Pas de tests unitaires encore implémentés, mais sera fait par la suite.

---

#### Vélocité de l’équipe

Observation :

* Meilleure maitrise de "git".
* Meilleure répartitions des taches.
* Mise en place de "pair programming".

Un constate une meilleure maîtrise de git surtout vis-à-vis des petit problèmes de "merge" avec conflit qui prenait parfois plus d'une heure à régler (dernier sprint). Durant ce sprint, l'équipe ont fait des merges qui ont pris que 5 minutes => Nette amélioration.

La répartition des tâches est dans l'ensemble mieux que le sprint précédent.

Dus à certaines fonctionnalités (US) fortement lié ensemble, on va commencer à faire du "pair programming" afin de gagner du temps.

Récapitulatif des **`points`** pour ce sprint :

- Total de points prévus : **`212`**
- Total des points implémentés : **`192`**
- US 9 (**20 points**) toujours en cours (**_212-192=20_**)

Il est à noter que les **`20`** points en cours sont à 75% terminés. On pourrait donc estimer notre vélocité pour ce sprint à **`192`** points avec un efficacité de **90,57%** !

---

#### Objectif du prochain Sprint

 US à faire  | Description (courte) | Platforme
---------|----------|----------|
 **US M7** | `Savoir qui à ajouter un produit dans une liste de course` | **Mobile**
 **US M8** | `Ajouter produit dans une liste` | **Mobile**
 **US M9** | `Suppression produit dans une liste` | **Mobile** 
 **US M10** | `Modification quantité produit dans une liste` | **Mobile**
 **US M11** | `Mode Achat` | **Mobile**