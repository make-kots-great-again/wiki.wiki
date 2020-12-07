# Configurations Serveur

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

