<center> <h1> Scrum Meeting lundi 30 novembre </h1> </center>

### Daniel
* **Rapport : ** Ajout de la navigation rapide dans le groupe. Les pages réserve et réserve management existe déjà, mais les données affichées ne sont pas encore correctement affichées. 
* **Problèmes : ** On drop les tables en production quand on veut ajouter une nouvelles tables. Ce n'est pas propre en production car on perd à chaque fois les données stockées dans la database. 
* **Améliorations : **Maintenant on a plsu toutes les ytables affichées sur la même page au niveau des groupes, la navigation rapide rend le groupe plus clair.
### Edwin
* **Rapport : ** Fini l'implémentation de la US permettant d'update des quantités de produits sur mobile. On peut maintenant changer la quantités des produits sur mobile. Et ces changements sont répercutés sur le web. Il a aussi implémenté le scanner au niveau de la liste d'achat.
* **Problèmes : ** Comprendre le refactor de Morgan. Mais une fois cette difficulté passée, ça allait mieux. Par contre petit soucis sur le téléphone : quand on arrive dans la liste d'achat, le téléphone s'éteint de lui-même.
* **Améliorations : ** /
### Emile
* **Rapport : **Il était en attente du code API de Daniel. Il a fait un refactor sur la réserve pour obtenir un résultat qui correspondait mieux aux attentes du projet. 
* **Problèmes : **/
* **Améliorations : ** /
### Martin
* **Rapport : **Il a travaillé sur le déploiement continu, histoire de pouvoir tester le frontend et backend avant de déployer sur heroku. Daniel et lui ont eu des soucis avec les tests backends sur github action car ont ne peut pas simuler de database en ligne. Il a mis en place l'envois de produit vers la réserve.
* **Problèmes : ** Il reste un soucis lors de l'envoi de produit vers la réserve : les produits sont bien ajouté sur le serveur mais le module ne reçoit pas correctement le code 200 disant que l'ajout a bien été effectué.
* **Améliorations : ** tentative d'amélioration niveau du déploiement continu mais pas concluant pour le moment.
### Morgan
* **Rapport : ** A implémenté la US M18 relative à l'affichage des notes. De plus, il a rajouté le fait qu'on puisse, sur mobile, ajouté une note lorsqu'on ajoute un produit. Il a aussi fait une nouvelle release de l'application mobile, on est à la version 2.0. Il a fait un refactor pour le login. Il a transférer toutes les requêtes API dans un fichier java dédié. Il a aussi fait des tests unitaires sous android. US Perso) : Mise en place de test spécial android (Android Instrumented Tests) Problèmes : J'ai passé 2h à comprendre la documentation et mettre en place les test.    => La documentation n'est pas complètement à jour !
* **Problèmes : **/
* **Améliorations : **/
### Louis
* **Rapport : ** A du abandonner le développement du module électronique pour un problème de réseau personnel. Donc il a fait du refactoring sur les dummies datas => passage de l'anglais au français. 
* **Problèmes : ** des problèmes avec les exports au niveau du backend. Maintenant résolu.
* **Améliorations : ** /

## Remarques et commentaires
