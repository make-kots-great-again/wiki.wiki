# Configurations Serveur

On a **Node.js** en backend et nous avons décidé d'utiliser **Express** comme serveur. Express le framework d'application Web gratuit et open-source Node.js. Construit sur le [httpmodule](https://nodejs.org/api/http.html) intégré Node.js , Express nous aide à configurer le routage et gère le cycle de demande / réponse. Express (et les autres frameworks Web de l'écosystème Node.js) rend le développement et la maintenance d'un serveur Web beaucoup plus convivial que de le faire à l'aide des utilitaires intégrés Node.js.

L'écosystème pris en charge par la communauté autour d'Express fournit d'innombrables extensions sous forme de **middleware** pour ajouter tout type de fonctionnalité comme les id des requêtes, le module [passport](http://www.passportjs.org/) pour gérer l'authentication etc...

## Web hosting service (Heroku)

La mise en production se déroule sur les serveurs d'Heroku, une plateforme en tant que service (PaaS) permettant de déployer des applications sur le Cloud très facilement. Heroku se base sur le contenu de notre projet pour configurer les serveurs.

## Github Actions / Intégration Continue (CI) 
Comme expliqué ci-dessus, nous hébergeons notre site-web ainsi que notre base de données sur Heroku. Initialement nous avions configuré manuellement l'application Heroku (variables d'environnement, lien vers le repository-github, ...) et celle-ci surveillait notre répository Github afin de déployer notre application lors d'un push dans la master. Lors de le mise en place de l'intégration continue avancée (ajout des tests, ...), nous nous sommes vites rendu comptes des désavantages que que notre méthode procurait. Nous avons dès lors complètement revu notre système d'intégration continue. Voici un comparatif de la méthode qu'on utilisait initialement et celle qu'on a utilisé pour les 2 derniers sprints.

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
- ✅ Workflow simple à comprendre, bien que plus compliqué que le précédent.

Résultat sur GihHub : 
![CI-Heroku](img/CI-Heroku.png)

Le code de ce Github-Actions workflow est consultable [ici](https://github.com/make-kots-great-again/web/blob/sprint-6/.github/workflows/CI.yml).

