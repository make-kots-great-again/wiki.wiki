<center> <h1> Scrum meeting lundi 16/11/2020 </h1> </center>

## Daniel

* **rapport :** Il a update la doc de l'API.
* **problèmes :** /
* **points d'amélioration :** /

## Edwin

* **rapport :** Il a fini la US de l'ajout de produit d'ajout de produits existant dans la DB. Il reste à faire la US d'ajout de produit n'existant pas dans la DB mais ça dépend d'abord du Web. Il a aussi commencé la US de suppression de produits. Ne doit pas oublier de faire des tests unitaires pour ses US. 
* **problèmes :** Lecture de la requête (demandé à Daniel) et le problème d'appel du pop-up (demandé à Morgan)
* **points d'amélioration :** /

## Emile

* **rapport :** (occupé sur le projet de C#)
* **problèmes :** / 
* **points d'amélioration :** / 

## Martin

* **rapport :** A fait le schéma sur Aegle du module électronique. Il a aussi fait des retouches sur le code barre, de manière à ce qu'on récupère un champ bien particulier de la DB, au lieu de récupérer l'id du groupe.
* **problèmes :** Lors de l'interfaçage entre le scanner et le module il y a un shield (un microcontroleur arduino sur lequel on vient greffer un autre arduino spécialisé dans une tâche bien particulière). Dans notre cas, le shield gère la connexion avec le scanner. Il n'a pas pu trouver un schéma bien net de ce shield sur le net. Il ne sait pas s'il faut mettre ce shield dans le schéma Aegle. Par contre il n'est peut être pas nécessaire d'ajouter le schéma de ce shield sur le schéma car pas très utile. Le soucis n'est pas encore réglé.
* **points d'amélioration :** /

## Morgan

* **rapport :** Finie US M7 + fix d'un bug où le owner était mauvais. Pair programming avec Edwin. Splitter la Us d'ajout de produit en "ajout de porduit existant" et "non existant" Ajout d'une release dans la master (apk). 
* **problèmes :** Bug sur ma US M7 qu'il a fix. Les listes individuelles affichait parfois que des produits étaient de groupes.
* **points d'amélioration :** /

## Louis

* **rapport :** A fait des test unitaires pour les différentes entitées (group, shopping list, product). A aussi fait des test unitaires pour le service shopping list (add et remove a product to a list).
* **problèmes :** ça a prit un peu de temps de reprendre et comprendre la structure déjà existante. Mais une fois la structure comprise, ça a roulé. 
* **points d'amélioration :** /

# Changements/suggestions

**Attention : ** Il existe un onglet realese sur github. Il faut l'utiliser pour mettre en ligne les différentes realeses des projets.