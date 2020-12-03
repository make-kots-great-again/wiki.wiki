<center> <h1> rapport réu lundi S7 </h1> </center>

## Daniel

**problème** :  a eu un peu de mal à implémenter le group-by from scratch, ce qui lui a prit pas mal de temps.  

**à faire** : il doit encore faire en sorte que les + ne soient plus tous lier entre eux

## Edwin

Le code QR scan fonctionne.  

**problème** : Martin l'a bien aidé, et Edwin lui doit donc une bière. Donc y a pas eu trop de soucis.

## Emile

Emile a un peu développer les US E9 et E10. Il a pu essayer sur le LCD. Il a aussi fait le manuel pour expliquer comment utiliser les nouvelles fonctionnalités. Il doit juste rajouter un truc par rapport aux US. Il attend le feu vert pour mettre le code dans le master.

**problème** : ça va relativement. Il oublie parfois juste qu'il faut des loops, et il est encore en train de prendre le langage en mains.

## Martin 

Il a bien avancé dans les US qu'il devait faire.  On sait se connecter à un réseau wifi, on peut choisir le réseau sur lequel on se connecte et le réseau, une fois connecté est retenu en mémoire pour un co plus rapide. Petit problème de timeout, mais il n'a pas trouvé comment le résoudre. Possiblement lié à la faible puissance du récepteur wifi du module. Il a aussi rajouté les étapes à suivre pour se co au module sur le wiki.

**problème** : juste le soucis avec les timeouts.

## Morgan

La page de Sign In est appriori bonne. Maintenant, sur la partie mobile, on peut afficher les listes de groupe de l'utilisateur, ainsi que les éléments de ces listes.  On peut passer d'une liste à l'autre.  Il reste à faire fonctionnalités qui permettent d'ajouter/retirer du contenu à partir du mobile

**problème**: Quand il fait des requêtes et qu'il reçoit des objets en JSON, il manquait de requêtes pour traité ces objets facilement.  Il a donc dû un peu improviser pour que ça fonctionne.  Un autre soucis, c'est que quand il fait des requêtes à l'API, il ne recevait pas assez vite les éléments de la database ; donc l'appli crachait.

## Louis

Il a implémenté la US 9 et le fait de pouvoir supprimer des produits de la liste de course. Pour finir la US 9, il reste à faire les tests unitaires et la documentation du code.

**problème** : le manque de documentation de l'API lui a fait perdre pas mal de temps, car il a dû aller regarder dans le code row pour retrouver l'input et l'output attendus par les requêtes.

# Point d'amélioration 

Faire la doc de l'API directement après avoir écrit le code, pas attendre le dernier moment.

Pour le moment, nous avons aussi un fort déséquilibre entre le temps passé à coder le programme, que le temps passé à développer la doc et le wiki.