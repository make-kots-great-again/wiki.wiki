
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
 **Mobile** | [Make-kots-great-again.apk](https://github.com/make-kots-great-again/mobile/blob/master/release/make-kots-great-again_v1.apk) (***Version 1.0***)
 **Electronique** | [Vidéo](https://www.youtube.com/watch?v=MRyMc7qnhNM&fbclid=IwAR0ariD-_xdMMduXAzQil11WMy_isJZu5U_sSJDhCNQbUQG96cy0OArouxk) de présentation du module électronique.


### Bilan du Sprint

Coté électronique, le sprint fu assez intense car un problème de réseau chez un membre du groupe entravait le bon fonctionnement du module. On pensait avoir fait des erreurs dans la programmation de celui-ci mais après de longues heures de débuggage, il s'est avéré que cela ne venait pas du module mais du firewall du réseau. Nous avons finalement échangé nos taches afin de travailler sur le module dans un réseau où celui-ci n'était pas bloqué par le firewall.

Nous avons aussi complètement revu notre système d'intégration continue. Voici un comparatif de la méthode qu'on utilisait avant et celle qu'on a implémenté maintenant.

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

- ddd

**Mobile** :

- ddd

**Electronique** :
Lors de ce sprint nous avons terminé la conception du prototype du module électronique. Concrètement nous avons donc :
- Ajouté la fonctionnalité d'ajout de produit dans la réserve: il est désormais possible de scanner le code-barre d'un produit, d'encoder la quantité à ajouter/retirer de ce produit, d'ajouter le délais de péremption du produit et de confirmer l'envoie à la réserve du groupe. 
- Créé une vidéo de présentation du fonctionnement complet du module électronique. 

---

### Récapitulatif des objectifs du Sprint

#### Users Stories prévues

##### Web

* **ddd** : ddd

##### Mobile

* **ddd** : ddd
##### Electronique
* **US E7** : Scanner code-barre produit
* **US E8** : Consulter le produit scanné
* **US E11** : Valider ou annuler l'ajout d'un produit 
* **US E13** : Ajouté produit scanné à la réserve

#### Users Stories terminées
  
##### Web

* **ddd** : ddd

##### Mobile

* **ddd** : ddd

##### Electronique
* **US E7** : Scanner code-barre produit
* **US E8** : Consulter le produit scanné
* **US E11** : Valider ou annuler l'ajout d'un produit 
* **US E13** : Ajouté produit scanné à la réserve

---

#### Timesheet

//UPDATE
Lien vers [clockify](https://clockify.me/shared/5fb575d52bc1cb18627b6156)

---

#### Schémas et Analyses

//UPDATE
![](img/database_Sprint_4.png)
---

#### Tests unitaires

**Web**

* ddd

**Mobile**

* ddd

---

#### Vélocité de l’équipe

Observation :

* ddd

ddd

Récapitulatif des **`points`** pour ce sprint :

- Total de points prévus : ddd
- Total des points implémentés : ddd

Nous pouvons estimer notre vélocité à environ ddd durant le sprint 5.

---

#### Objectif du prochain Sprint

A discuter !