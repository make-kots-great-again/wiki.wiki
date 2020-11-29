
# Rapport de Sprint

## Sprint 4

##### Responsables : 

* **_Edwin Autome_**
* **_Anh-Emile Pham_**

---

### Lien vers la release

Platforme | Lien & Détails
---------|----------|
 **Web** | https://kotsapp.herokuapp.com/ (Héberger sur Héroku)
 **Mobile** | [Make-kots-great-again.apk](https://github.com/make-kots-great-again/mobile/blob/master/release/make-kots-great-again_v1.apk) (***Version 1.0***)
 **Electronique** | Disponible à la fin du projet (release matériel)

---

### Bilan du Sprint

Ce sprint est la continuation du sprint précédent. Nous avons levé le pieds durant ce sprint 4 comme conseiller par nos professeurs. Nous avons ainsi donc tenter de lever la charge de travail pour le projet durant ce sprint afin de pouvoir travailler sur d'autres projets. Nous avons surtout débugger notre application sur toutes ses branches (Front-end, Back-end, Mobile et Electronique). Il y a eu la réalisation de plusieurs tests unitaires pour la partie web et quelques ajouts de fonctionnalité sur le mobile. Il y a eu des mises à jours au niveau des schémas de la DB et du module électronique qui ont été réalisé.

---

### Les avancements

**Web** :

- Mise à jours de la documentation de l'API
- Débugging d'erreur Front-end et Back-end
- Réalisation de tests unitaires

**Mobile** :

- Possibilité d'ajout de produit (existant dans la DB) à la liste (vue)
- Possibilité d'ajout de produit (existant dans la DB) dans la DB (via une requête API)
- Correction de bug
- On peut désormais voir le propriétaire des différents produits
- Release d'une permière version de l'application (en **```.apk```**)

**Electronique** :

- Réalisation du schéma Eagle
- Retouche sur le code-barre (connection)

---

### Récapitulatif des objectifs du Sprint

#### Users Stories prévues

##### Web

* **US 9** : Liste de courses perso
* **US 30** : Génération du code barre de groupe
* **US 31** : produits COMMUN dans la liste de course
* **US 32** : différence dans les liste de course entre produits COMMUN et PERSO

##### Mobile

* **US M7** : Savoir qui à ajouter un produit dans une liste de course
* **US M8** : Ajouter produit dans une liste
* **US M9** : Suppression produit dans une liste
* **US M10** : Modification quantité produit dans une liste

##### Electronique

* **US E4** : Connection groupe
* **US E5** : Connection auto groupe
* **US E7** : Scanner code-barre produit
* **US E8** : Consulter le produit scanné

#### Users Stories terminées

Pour ce sprint-ci, nous avions prévu de faire beaucoup de US mais nous avons peut-être vu trop gros et en avons pris trop pour ce sprint. Malgré cela, nous avons réussi à mettre en place la majorité des US story que nous avions prévu. 

---

#### Timesheet

Lien vers [clockify](https://clockify.me/shared/5fb575d52bc1cb18627b6156)

---

#### Schémas et Analyses

![](img/database_Sprint_4.png)
---

#### Tests unitaires

**Web**

* Test pour les differentes entitées (groups, shopping list, products).
    * Service Shopping list: ajout et retrait de produit.

**Mobile**

* Quelques tests sont déjà mis en place, mais pas encore de test "robuste".
* Sera fait au prochain sprint.

**Electronique**

* Pas de tests unitaires encore implémentés, mais sera fait par la suite.

---

#### Vélocité de l’équipe

Observation :

* Meilleur communication entre les groupes 
* Meilleur connaissance de nos limites en terme de travail et moral

Nous avons commencé à lever le pieds sur le projet afin de ne pas trop nous surmener mais nous avons quand même vu trop gros sur les tâches à faire cette semaine.

Récapitulatif des **`points`** pour ce sprint :

- Total de points prévus : **`146`**
- Total des points implémentés : **`89`**

Nous pouvons estimer notre vélocité à environ **60,96%** durant le sprint 4.

---

#### Objectif du prochain Sprint

A discuter !