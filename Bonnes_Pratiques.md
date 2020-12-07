
# Bonnes pratiques 
Dans le cadre de ce projet, il nous est paru assez rapidement qu'un des plus gros challenge allait être de travailler tous ensemble sur la même base de code avec des éditeurs de texte et des versions de logiciels/frame-works pas spécialement identique. 

Nous avons dès lors, en plus de git/github et du workflow en feature-branch & dev/prod-branches, mis en place les choses suivantes :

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