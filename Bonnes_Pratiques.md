
# Bonnes pratiques 
Dans le cadre de ce projet, il nous est paru assez rapidement qu'un des plus gros challenge allait être de travailler tous ensemble sur la même base de code avec des éditeurs de texte et des versions de logiciels/frame-works pas spécialement identique. 

Nous avons dès lors, en plus de git/github et du workflow en feature-branch & dev/prod-branches, mis en place les choses suivantes :

## La clean architecture

Une application composée de code sale/mal organisé peut très bien fonctionner. Le problème se posera le jour où elle ne fonctionnera plus, où l’infrastructure l’hébergeant changera, ou bien où elle devra évoluer. Le temps gaspillé et les ressources nécessaires à l’analyse du code, à son nettoyage ou à sa réécriture seront à même de mettre en péril le projet, voire même l’entreprise dans les cas les plus graves.

Avoir un code propre assurera la qualité et la stabilité de l’application. On mesure la stabilité d’une application ou d’un logiciel au coût de l’ajout d’une fonctionnalité qui reste stable dans le temps. Avec un code mal organisé et mal écrit, la dette technique va s’accumuler et l’application deviendra de plus en plus complexe à faire évoluer. La Clean Architecture fait le point sur les bonnes pratiques de développement permettant d’aboutir à un code source de qualité, clair, bien construit et organisé, testé et par conséquent maintenable et évolutif.

Lors de l’implémentation de cette architecture dans notre projet, il existe des règles ayant toutes pour maître-mot « l’indépendance » qu'on a du respecter : 

- Être **indépendante des frameworks** : les frameworks et librairies doivent être des outils, sans pour autant vous contraindre. 
- Être **testable** indépendamment : les tests doivent pouvoir être réalisés sans éléments externes (interface utilisateur, base de données ...)
- Être **indépendante de l’interface utilisateur** : l’interface utilisateur doit pouvoir changer de forme (console, interface web ...)
- Être **indépendante de la base de données** : il doit être possible de changer de SGBD.
- Être **indépendante de tout service ou système externe** : en résumé elle ne doit pas avoir conscience de ce qui l’entoure.

## Docker 

Nous avons utilisé **Docker** dans notre projet pour pouvoir travailler avec la team mobile car ils communiquent régulièrement avec l'api. Le backend et la base de donnée sont **_`dockerized`_**. Voici le [docker-compose.yml](https://github.com/make-kots-great-again/web/blob/master/docker-compose.yml "docker-compose.yml")

## Serveur Discord
Afin de faciliter l'organisation générale, les réunions, et la communication entre les différents développeurs, bous avons créé un serveur discord dédié à ce projet. (Vous trouverez la structure de celui-ci ci-dessous)

Toutes questions ou annonces sont faite dans les salons textuel approprié et alerte donc directement les personnes responsable. Ce système nous a permis de travailler tous ensemble et de manière optimale sur des technologies différentes. 

![Discord_server](img/Discord_server.png)

## Linters 
La mise en forme du code dépend fortement des configuration de l'éditeur de texte préféré de chaque développeur. Afin d'uniformiser tout cela, nous avons décider d'utiliser les linters suivant en fonction de technologies :

- **Frontend :** [TSLint](https://palantir.github.io/tslint/) (pré-installé avec Angular)
- **Backend :** [ESLint](https://eslint.org)
- **Mobile :** [Gradle Lint](https://developer.android.com/studio/write/lint#commandline)
- **Electronics :** [C/C++ Auto-formatter](https://code.visualstudio.com/docs/languages/cpp)

Nous avons également mis en place un Github-Action ([voir ici](https://github.com/make-kots-great-again/web/blob/sprint-6/.github/workflows/Linting.yml)) pour la partie `web` qui, lors de chaque `push` (peu importe la branche), applique les règles lint au code et met à jour les fichiers modifiés. Ainsi tout le code sur le répository distant (Github) est toujours linté correctement. 

![Web_linting](img/Web_linting.png)