<center> <h1> Git Workflow </h1> </center>

Pour l'utilisation de git et de github, nous avons définis différentes conventions. Ces conventions avaient pour but de permettre d'éviter au maximum les conflits durant les merges, et de permettre d'avoir toujours une version clean et fonctionnelle de nos applications sur la branche master.

Néanmoins, nos conventions étaient légèrement différentes entre les différentes parties du projet (web, modile, électronique).

## Workflow git du web

Nous avons séparé notre github en 3 parties principales :

* **La branche Master** : la branche de release. Tout ce qui se trouve dedans est voué à être déployé directement sur notre site en ligne, en production.  
* **Les branches Sprint** : les branches principales de chacun des sprints. C'est de ces branches que sont créés les branches de développement. Ce sont aussi dans ces branches que sont mergées les branches de développement. Ces branches permettent aussi de faire les tests finaux avant la mise en production
* **Les branches de développement** :  on en créé une par user-story devant être implémentée. C'est majoritairement dans ces branches que s'effectue le développement de l'application. Une branche de développement n'est mergée dans sa branche de sprint qu'une fois la fonctionnalité finie à 100%, la documentation faite, les tests unitaires implémentés et que tous les tests unitaires passent. Cela permet de garantir un minimum de bugs dans les branches de sprint.

Ainsi, le développement d'une User-Story se fait de la manière suivante :

1. Faire un pull de la branche de sprint active.
2. Créer une nouvelle branche à partir de la branche de sprint active.
3. Développer la User-Story en faisant des commits réguliers. Par exemple dès qu'une partie importante de la User-Story est implémentée.
4. Faire la documentation des routes API créées pour cette User-Story.
5. faire des tests unitaires pour le frontend et le backend de la User-Story.
6. Lorsque les tests unitaires passent à 100%, merger la User-Story dans la branche de sprint active.

 ## Workflow git du mobile

Le workflow utilisé du côté mobile a été légèrement simplifié par rapport au web, car nous n'avions pas de déploiement continu de ce côté. Ainsi donc, les deux types de branche utilisé étaient :

* **La branche Master** : la branche de release. On ne retrouve dedans que les fonctionnalités complètement implémentées. C'est à partir de cette branche que sera faites les versions de l'application.   
* **Les branches de développement** :  on en créé une par user-story devant être implémentée. C'est majoritairement dans ces branches que s'effectue le développement de l'application. Une branche de développement n'est mergé dans la branche master qu'une fois la fonctionnalité finie à 100%, la documentation faite, les tests unitaires implémentés et que tous les tests unitaires passent. Cela permet de garantir un minimum de bugs dans les branches de sprint.

Ainsi, le développement d'une User-Story se fait de la manière suivante :

1. Faire un pull de la branche master.
2. Créer une nouvelle branche à partir de la branche master.
3. Développer la User-Story en faisant des commits réguliers. Par exemple dès qu'une partie importante de la User-Story est implémentée.
4. Faire la documentation des routes API créées pour cette User-Story.
5. faire des tests unitaires pour le frontend et le backend de la User-Story.
6. Lorsque les tests unitaires passent à 100%, merger la User-Story dans la branche master.

## Workflow git du module électronique

Le workflow de notre github pour la partie Electronique est la même que pour la partie web :

* **La branche Master** : la branche de release. Tout ce qui se trouve dedans est voué à être déployer directement sur notre site en ligne, en production.  
* **Les branches Sprint** : les branches principales de chacun des sprints. C'est de ces branches que sont créer les branches de développement. Ce sont aussi dans ces branches que sont mergées les branches de développement. Ces branches permettent aussi de faire les tests finaux avant la mise en production
* **Les branches de développement** :  on en créé une par user-story devant être implémentée. C'est majoritairement dans ces branches que s'effectue le développement de l'application. Une branche de développement n'est mergé dans sa branche de sprint qu'une fois la fonctionnalité finie à 100%, la documentation faite, les tests unitaires implémentés et que tous les tests unitaires passent. Cela permet de garantir un minimum de bugs dans les branches de sprint.

Ainsi, le développement d'une User-Story se fait de la manière suivante :

1. Faire un pull de la branche de sprint active.
2. Créer une nouvelle branche à partir de la branche de sprint active.
3. Développer la User-Story en faisant des commits réguliers. Par exemple dès qu'une partie importante de la User-Story est implémentée.
4. Faire la documentation des routes API créées pour cette User-Story.
5. faire des tests unitaires pour le frontend et le backend de la User-Story.
6. Lorsque les tests unitaires passent à 100%, merger la User-Story dans la branche de sprint active.