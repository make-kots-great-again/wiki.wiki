# Améliorations et bugs restants

---

## Table des matières

- [Améliorations et bugs restants](#améliorations-et-bugs-restants)
  - [Table des matières](#table-des-matières)
  - [Web - Frontend](#web---frontend)
    - [Ameliorations - Bugs restants](#ameliorations---bugs-restants)
  - [Web - Backend](#web---backend)
    - [Ameliorations - Bugs restants](#ameliorations---bugs-restants-1)
  - [Mobile](#mobile)
    - [Ameliorations - Bugs restants](#ameliorations---bugs-restants-2)
  - [Electronique](#electronique)
    - [Ameliorations - Bugs restants](#ameliorations---bugs-restants-3)

---

## Web - Frontend

### Ameliorations - Bugs restants

ddd

---

## Web - Backend

### Ameliorations - Bugs restants

ddd

---

## Mobile

### Ameliorations - Bugs restants

Le seul problème restant réside sur le fait qu'un utilisateur possède une connection internet de très mauvaise qualité et qui pourrais potentiellement faire planter l'application dû au fait que l'application mobile attends pendant maximum 1 secondes avant de mettre à jour la vue avec les données venant de l'API.

Avec une connection de très mauvaise qualité, cette seconde ne serait pas suffisante et si on décide d'augmenter le temps d'attente, cela pénaliserait les utilisateurs ayant un débit internet moyen ou élevé.

---

## Electronique

### Ameliorations - Bugs restants

Pas de bugs réel hormis un problème de fonctionnement dans le réseau local d'un des membres du groupe. Nous n'avons malheureusement jamais compris pourquoi le même matériel et le même code ne fonctionnait pas chez lui. Nous ne pouvons que supposer qu'il s'agit d'une configuration de firewall dans son réseau. 

Pour ce qui est les améliorations, nous avons pleins d'idées tels que :
  -  utilisation d'un écran tactile remplaçant l'écran LCD et le bouton
  -  conception et réalisation d'un PCB sur mesure (les schéma eagle sont déjà fait)
  -  conception et réalisation d'un boîtier afin de protéger le module (et de le rendre plus user-friendly) 
  -  incorporation du scanner dans le boîtier (et non un scanner externe)
  -  ...

Avant de se lancer dans toutes ces améliorations, il serait néanmoins utile de faire une étude des marchés. 