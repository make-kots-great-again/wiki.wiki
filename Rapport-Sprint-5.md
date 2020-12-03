
# Rapport de Sprint

## Sprint 5

##### Responsables : 

* **Morgan Valentin**
* **Louis Arys**
* **Martin Michotte**

---

### Lien vers la release

Platforme | Lien & Détails
---------|----------|
 **Web** | https://kotsapp.herokuapp.com/ (Héberger sur Héroku)
 **Mobile** | [Make-kots-great-again.apk](https://github.com/make-kots-great-again/mobile/blob/master/release/make-kots-great-again_v2.apk) (***Version 2.0***)
 **Electronique** | [Vidéo](https://www.youtube.com/watch?v=MRyMc7qnhNM&fbclid=IwAR0ariD-_xdMMduXAzQil11WMy_isJZu5U_sSJDhCNQbUQG96cy0OArouxk) de présentation du module électronique.


### Bilan du Sprint

Côté web, le sprint a été assez chargé, car il a fallu implémenter la page de la réserve, ainsi que les multiples fonctionnalités qui allait avec. Comme nous voulions implémenter un maximum des fonctionnalités de celle-ci avant la présentation, nous avons passé beaucoup de temps dessus. Globalement la programmation de cette page s'est passé correctement, moyennant la correction de quelques bugs. Au final, toutes les fonctionnalités n'ont pas pu être implémentées, mais la plupart des essentielles sont faites.

Coté électronique, le sprint fu assez intense car un problème de réseau chez un membre du groupe entravait le bon fonctionnement du module. On pensait avoir fait des erreurs dans la programmation de celui-ci mais après de longues heures de débuggage, il s'est avéré que cela ne venait pas du module mais du firewall du réseau. Nous avons finalement échangé nos taches afin de travailler sur le module dans un réseau où celui-ci n'était pas bloqué par le firewall.

Nous avons aussi complètement revu notre système d'intégration continue. Voici un comparatif de la méthode qu'on utilisait avant et celle qu'on a implémenté maintenant.

Côté mobile, ce fut un spring intense également. Etant donné qu'on pensais qu'on aurait un sprint supplémentaire qui finalement n'a pas été le cas, on a dû faire un trie dans les fonctionnalités les plus importantes à mettre en place. 

C'est le sprint où il y a eu le plus de nouvelles fonctionnalités (côté mobile).
On a également une nouvelle release de l'application mobile (on est à la version 2).

---

## Intégration continue

**Intégration continue (avant) :**

1. `PUSH` sur master déclenche un workflow `github-actions` :
   1. `build` du frontend
   2. `push` dans la branche master
2. `PUSH` sur master déclenche aussi une action `Heroku`:
   1. Heroku `fetch` la branche master
   2. Heroku `build` le backend 
   3. Heroku `run` l'application

- ❌ Pour chaque push sur le master de la part d'un développeur, l'action Heroku est exécuté 2 fois: une première fois lors du push du développeur et une seconde fois lors du push du Github-Actions.
- ❌ Aucun test n'étais effectué.
- ❌ Impossibilité pour les développeurs n'ayant pas accès au compte Heroku de voir si le code était correctement déployé. (pas d'accès au logs, ...)
- ✅ Workflow assez simple à comprendre
  

**Intégration continue (après) :**
1. `PUSH` sur master déclenche un workflow `github-actions` :
   1. exécution simultané des :
      - `test-unitaires frontend`
      - `test-unitaires backend`
   2. si les tests ont tous réussi : `build` du frontend 
   3. `PUSH` des modification sur Heroku 
   
- ✅ Plus de lien direct entre Heroku et le repository git
- ✅ Plus de déploiement intempestif/inutile
- ✅ Testing du code avant déploiement et pas de déploiement si un test ne passe pas.
- ✅ Logs et statut du déploiement accessible à tous. 
- ✅ Workflow simple à comprendr, bien que plus compliqué que le précédent.

---

### Les avancements

**Web** :

- Mise en place de la page réserve.
- Mise en place d'une navigation intra-groupe.
- Débugging d'erreurs Front-end et Backend.
- Réalisation de tests-unitaires.
- Larges améliorations de la documentation du backend. 

**Mobile** :

- Lors de ce sprint, nous avons terminé la page 2 du mobile et bien avancé dans la page 3 qui concerne le "mode achat".
    * Mise en évidence de produit de groupe, de produit qui nous appartient.
    * Mise à jour des quantités lors de la modifications de ceux-ci, suppression de produit d'une liste.
    * Structure de la page 3.
    * Concept de note de produit,...

**Electronique** :

* Lors de ce sprint nous avons terminé la conception du prototype du module électronique. Concrètement nous avons donc :
    * Ajouté la fonctionnalité d'ajout de produit dans la réserve: il est désormais possible de scanner le code-barre d'un produit, d'encoder la quantité à ajouter/retirer de ce produit, d'ajouter le délais de péremption du produit et de confirmer l'envoie à la réserve du groupe.

    * Créé une vidéo de présentation du fonctionnement complet du module électronique.

---

### Récapitulatif des objectifs du Sprint

#### Users Stories prévues

##### Web

* **US 23**: Page réserve de groupe
* **US 24** : Side-bar page Réserve
* **US 25** : Vue de consultation de la réserve
* **US 26** : Vue de gestion de la réserve
* **TS 26.1** : Popup de modification d'un article avant confirmation
* **US 27** : Validation élément en attente dans la réserve
* **US 28** : Ajout auto articles en réserve après 24h00

##### Mobile

* **US M9** : Suppression produit dans une liste.
* **US M10** : Modification quantité produit dans une liste.
* **US M11** : Mise en evidance des produits de groupe.
* **US M12** : Mettre en evidence les produits dont l'utilisateur actuellement logger à ajouter.
* **US M13** : Boutton pour mener a la page 3 (Mode Achat).
* **US M14** : Liste avec les produits à acheter (checkbox|produit+marque+quantite).
* **US M15** : Systeme de trie des produits affichee (group=1|autre=2|moi=3).
* **US M17** : Boutton ne pas ajouter à la reserve.
* **US M16** : Boutton ajouter produit à la reserve.
* **US M18** : Afficher note produit.

##### Electronique

* **US E7** : Scanner code-barre produit.
* **US E8** : Consulter le produit scanné.
* **US E11** : Valider ou annuler l'ajout d'un produit.
* **US E13** : Ajouté produit scanné à la réserve.

#### Users Stories terminées

##### Web

* **US 23**: Page réserve de groupe
* **US 24** : Side-bar page Réserve
* **US 25** : Vue de consultation de la réserve
* **US 26** : Vue de gestion de la réserve
* **TS 26.1** : Popup de modification d'un article avant confirmation
* **US 27** : Validation élément en attente dans la réserve

##### Mobile

* **US M9** : Suppression produit dans une liste.
* **US M10** : Modification quantité produit dans une liste.
* **US M11** : Mise en evidance des produits de groupe.
* **US M12** : Mettre en evidence les produits dont l'utilisateur actuellement logger à ajouter.
* **US M13** : Boutton pour mener a la page 3 (Mode Achat).
* **US M14** : Liste avec les produits à acheter (checkbox|produit+marque+quantite).
* **US M15** : Systeme de trie des produits affichee (group=1|autre=2|moi=3).
* **US M17** : Boutton ne pas ajouter à la reserve.
* **US M18** : Afficher note produit.

##### Electronique

* **US E7** : Scanner code-barre produit
* **US E8** : Consulter le produit scanné
* **US E11** : Valider ou annuler l'ajout d'un produit 
* **US E13** : Ajouté produit scanné à la réserve

---

#### Timesheet

Lien vers [clockify](https://clockify.me/shared/5fc7ff1358c3285b1a06b79a)

---

#### Schémas et Analyses

![](img/database_Sprint_5.png)
---

#### Tests unitaires

**Web**

* Mise en place de tests basiques pour la partie réserve.

**Mobile**

* Mise en place de quelques test spéciaux android (Instrumented tests).

**Electronique**

* Malheureusement nous n'avons pas eu le temps d'implémenter des tests unitaires pour l'électronique. Il aurait que nous nous familiarisions avec un environnement de test comportant du hardware externe et cela n'est pas quelque chose de commun. Nous avons dès lors décidé de mettre cela de coté et avons réaliser des tests manuellement. 

---

#### Vélocité de l’équipe

Observation :

* Petits problèmes avec les horaires de travail des membres du groupe.
* Nécessité de beaucoup travailler pour obtenir un résultat correct pour la démo

Nous pensions avoir un peu plus de temps pour avancer dans notre application (un sprint de plus). Nous avons donc dû mettre les bouchées double par rapport au sprint précédant pour finir les fonctionnalités principales dans les temps. Notre seul regret pour ce sprint final c'est de ne pas avoir pu implémenter toutes les fonctionnalitées prévues pour notre application. La quantité de travail était trop importante pour pouvoir mettre toutes nos idées en place. 

Récapitulatif des **`points`** pour ce sprint :

- Total de points prévus : **`243`**
- Total des points implémentés : **`198`**

Nous pouvons estimer notre vélocité à environ **81,48%** durant le sprint 5.



---

#### Notes Scrum Meeting

Nous n'avons pu malheureusement pas implémenter toutes les fonctionnalités de notre application

* **Problèmes rencontrés** : 
    * La plupart des problèmes que nous avons rencontrés lors de ce sprint étaient souvent dû au fait que nous reprennons de plus en plus le code des autres, et qu'il faut un peu de temps pour comprendre ce que les autres ont fait de leur côté. Nous avons aussi eu quelques soucis de communication entre les différents membres de l'équipe. Il faut que nous prévenions les autres membres quand des changements de nom d'attributs ou des modifications de la base de données sont faites au niveau du frontend.
* **Améliorations** : 
    * Nous avons fait beaucoup plus de pair-programming durant ce sprint, surtout sur des parties critiques/compliqués du code. De plus, nous comprenons de plus en plus facilement le code écrit par les autres membres de l'équipe. 

Ainsi, pour éviter de rencontrer les problèmes de ce sprint, nous avons convenus de mettre un message sur notre groupe de discussion lorsque des changements, au niveau de l'API, risquent d'impacter le frontend et/ou le mobile.

Nous pourrions aussi faire en sorte de mieux documenter le code, pour que sa prise en main par des personnes autres que l'auteur soit plus rapide.

---

#### Objectif du prochain Sprint

* Du côté Mobile :
    * Optimisation du code.
    * Correction de certains bugs.
    * Passage d'anglais à français de l'application mobile.

* Du côté Web :
    * Refactoring du code.
    * Correction des bugs.
    * modification des messages de retour du backend.
    * conversion des écritures en anglais vers le français.
    * Amélioration de la documentation du code.
    
* Du côté Electronique :
    * Correction des bugs.