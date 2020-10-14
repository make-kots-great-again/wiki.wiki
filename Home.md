# Make Kots Great Again

Introduction
============

En préambule, je me dois de dire que, dans les problèmes et solutions
proposées ci-dessous, nous ne pourrons en faire quelques-unes. Ne soyez
pas effrayer par la quantité de choses pouvant être faites dans le cadre
de ce projet. Si j’ai mis autant d’éléments, c’est pour montrer **les
possibilités du projet** !

Description des problèmes rencontrer dans les communautaires :
==============================================================

-   Le partage des différentes tâches nécessaires pour faire en sorte
    que le kot reste propre.

-   Le respect des tâches, une fois celles-ci distribuée

-   L’achat des différentes courses commus, on ne sait pas qui achète
    quoi ou ce qu’il faut acheter. Résultat parfois plus de PQ, du
    produit vaiselle manquant, ...

-   Manque d’originalité dans les repas $\rightarrow$ peu ou pas d’idées
    dans les plats faciles à faire. Ce qui donne pas mal de redondance
    dans les repas commus. Et chercher une idée originale mais pas chers
    peu prendre du temps, il faut aussi s’adapter au régime alimentaire
    de chacun, ...

-   Gestion des courses commu : lors des repas qu’est ce qu’on a déjà en
    stock, que faut-il acheter, qu’est ce qu’il y a dans le frigo ...

-   Le bruit dans les kots résultant des teufs des uns et des autres :
    cela peut arriver qu’en toute bonne fois certains membres du kot
    aient envie de se faire une bonne grosse teuf à l’ancienne quand toi
    tu as une journée de 8h30 à 18h00 le lendemain.

-   Lors de la recherche d’un nouveau kot, on n’est jamais sûr de sur
    qui on va tomber. Un cokoteur un peu pourri peut vite pourrir
    l’ambiance complète du kot.

-   Pouvoir aussi choisir son kot en fonction des études des gens qui
    sont dedans. Cela pourrait intéresser certaines personnes d’être
    avec des gens ayant le même type d’étude, de manière à pouvoir
    s’entraider pour les cours !

-   Etre sûr d’avoir une bonne connection wifi. En arrivant dans un
    nouveau kot on peut se retrouver sans connection wifi, ou alors avec
    un débit beaucoup trop lent pour être intéressant.

-   Pouvoir s’organiser facilement des petites soirées chill avec ses
    cokoteurs autour d’un jeu ou un animé.

-   Problème avec la gestion de l’argent commu on peut utiliser
    Tricount, mais au moment des remboursements cela peut prendre des
    mois, parce que les gens doivent avoir accès à des moyens de
    versement tels que easy banking et finissent par oublier avant de
    faire le versement

Proposition de solutions pour les divers problèmes
==================================================

1.  **partage des tâches :** coder un outils permettant une génération
    automatique du tableau des tâches, pour tout un quadrimestre, en
    fonction de diverses contraintes (par exemple les indisponibilités
    de chacun, les personnes présente ou non pendant les vacances ...).
    Pour ceux aimant le papier, on pourrait aussi rajouter la
    possibilité d’envoyer par **PDF** le tableau au format A4, et ainsi
    pouvoir l’afficher dans un commu.

2.  **Respect des tâches :** On pourrait implémenter une sorte de
    checklist, du même genre que dans trello. Ajouter une date à
    laquelle ladite tâche doit être effectuée, et sinon envoyer un
    rappel via l’app android. On pourrait aussi imaginer permettre
    d’ajouter une petite photo en preuve que la tâche a été faite, via
    de nouveau le GSM.

3.  **Achat des diverses courses commu :** Tenir à jour une petite liste
    récapitulative des produits qu’il manque au kot, et ainsi voir en
    tout temps ce qui doit être acheter. Permettre aussi de tenir un
    compte du stock (pour le PQ par exemple), et envoyer une notif ou un
    avertissement lorsque le stock tombe sous un certains seuil. De
    plus, on pourrait imaginer utiliser la géolocalisation pour envoyer
    une notif avec les éléments à acheter quand la personne passe près
    ou est dans un magasin !

4.  **Manque d’originalité des repas :** Tenir une liste de recettes sur
    le site, chacune étant classifiée en fonction de différents tags,
    permettant ainsi de faire des sélections pour chaque semaine, en
    faisant en sorte de varier les recettes, et de respecter différentes
    contraintes si demandé (repas végétarien ; avec des légumes de
    saison ; sans gluten ; en tenant compte des allergies/préférences
    alimentaires de chacun). Pour permettre une évolution collaborative
    des recettes, on pourrait mettre une sorte de petit éditeur de
    recette, pour que les utilisateurs puissent rajouter, après review
    par un admin, des recettes à celles déjà présentes sur le site.

5.  **Gestion des courses commu :** Permettre de tenir une liste des
    aliments commu disponible. On pourrait profiter des codes barres
    présents sur les produits pour les rajouter facilement en utilisant
    l’appareil photo d’un smartphone, qui permettrait de détecter le
    produit scanner. Il ne resterait qu’à introduire la quantité
    d’aliments à rajouter/enlever et le tour serait jouer. Bien sûr, si
    l’élément n’a pas de code barre, on devra laisser la possibilité à
    l’utilisateur de rentrer l’aliment manuellement. De plus, on peut
    aussi faire en sorte de prévenir quand un aliment approche de sa
    date de péremption. L’avantage serait qu’on pourrait, avec cette
    fonctionnalité, mettre en avant le côté environnement friendly de
    notre app, en permettant ainsi de réduire le gaspillage des éléments
    dans le frigo $\rightarrow$ car liste toujours à jour des éléments
    dont on dispose, ainsi que la date d’achat.

6.  **Le bruit dans les kots :** Une sorte d’agenda collaboratif
    reprennant les dates des gros jours de chacun, et permettant de
    déterminer le/les meilleurs jours pour une teuf au kot. Si jamais
    aucun jour ne convient à tout le monde, mise en place d’une
    rotation, comme ça c’est pas toujours le même qui doit dormir avec
    du bruit. *Dans le cadre de cette solution, il y aurait possibilité
    de travailler avec nextcloud, un outil open-source permettant de
    générer et de tenir un calendrier*.

7.  **Recherche de cokoteur :** On peut imaginer de pouvoir donner un
    rating aux gens sur le siteweb, permettant ainsi de savoir avec quel
    genre d’individu on peut kotter !
    `Cette idée est à creuser, je rame un peu pour trouver une solution élégante à celui-ci.`

8.  **Pouvoir organiser facilement des soirées chill :** avoir un petit
    système d’événements, pour que les gens sachent ce qui est proposé
    et peuvent choisir de rejoindre ou non les événements. De plus on
    pourrait faire en sorte que lorsqu’un événement est déterminé comme
    étant “viable”, il soit automatiquement rajouté au calendrier

9.  **Problème des remboursements :** On pourrait utiliser l’API de
    tricount, et rajouter à ça un petit module permettant de faire des
    versements facile via paypal. Ou alors faire en sorte que lorsque
    quelqu’un veut se faire rembourser, il peut envoyer une notif aux
    personnes lui devant de l’argent, et si celles-ci acceptent de le
    rembourser, elles sont débitées automatiquement de leur compte.

10. **Problème de wifi :** *Là par contre je rame pour celle-là, donc je
    compte sur l’aide du public :p *

Avantages du projet
===================

-   Utilisation possible de plusieurs fonctionnalités intéressantes du
    smartphone(notifications, appareil photo, géolocalisation). Cela
    permet de garantir un programme conséquent sur le smartphone et
    différent du website

-   On a bien une ODD, car on peut promovoir le côté écologique de
    l’application.

-   L’appli/le website seront modulable $\rightarrow$ On pourra très
    facilement découper les différentes fonctionnalités en petits
    modules. Ainsi le développement du projet fonctionnera très bien en
    accord avec la méthodologie scrum. L’organisation des sprints sera
    simple.

-   Utilisation possible d’outils **Open-Source**. Cela pourrait montrer
    que nous sommes capable d’utiliser aussi bien des outils déjà
    existant en plus de savoir coder.

Schéma explicatif du projet
===========================
![schema explicatif du projet](img/shema_explicatif_proj.png)