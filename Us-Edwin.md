## US M9 : Supprimer un produit dans une liste

---

### Description de la US

En tant qu'utilisateur j’aimerais pouvoir supprimer un produit d'une liste afin de mettre à jour ma liste.

---

### Description détaillée

- Popup
  - Il faut un text demandant à l'utilisateur s'il est sur de vouloir supprimer le produit

  - Il faut un bouton "NON"
    - Lorsque l'on clique sur le bouton, le popup se ferme.
    - On remet la vue à jour pour être sûr des données affichées.

  - Il faut un bouton "OUI"
    - Lorsque l'on clique sur le bouton, une requête API est envoyé pour supprimer le produit.
    - Route API : "**_https://kotsapp.herokuapp.com/server/api/shoppingList/removeProduct/{itemId}_**".
    - "**_{itemId}_**" correspond à l'id du produit dans la liste, permettant de savoir qu'il s'agit de ce produit dans cette liste.
    - Un Toast apparaît affichant le message contenu dans la réponse de la requête API
    - On remet la vue à jour pour être sûr des données affichées (s'assurer de la suppression du produit).

---

### Comportement attendu

- Dans la liste des produits, lorsque l'utilisateur appuie sur le bouton "-" d'un produit et qu'il arrive à 0, un popup s'affiche lui demandant s'il souhaite supprimer ce produit de la liste.
  - Si le produit appartient à l'utilisateur ou au groupe, le nombre diminue.
  - Si le produit appartient à quelqu'un d'autre, le nombre n'est pas modifié.

- Si l'utilisateur appuie sur le bouton "oui" du popup, une reqête API est envoyé au serveur qui va supprimer le produit dans la liste. Le popup va ensuite se fermer et la vue va s'actualiser pour montrer la liste sans le produit venant d'être supprimer. Un Toast affichera le message contenu dans la réponse de la requête.

- Si l'utilisateur appuie sur le bouton "non" du popup, le popup se ferme et la vue de la page2 est actualisée.

---

### Critères d'acception

- Si l'utilisateur appuie sur le bouton "oui" du popup:
  - Une requête API est envoyée.
  - Le popup doit se fermer.
  - La réponse de la requête est affichée dans un Toast.
  - La vue de l'utilisateur doit s'actualiser.

- Si l'utilisateur appuie sur le bouton "non" du popup:
  - Le popup doit se fermer.
  - La vue de l'utilisateur doit s'actualiser

---

### Capture d'écran de la fonctionnalité

![](img/deleteProductPopup.png)

---

### Démo de la fonctionnalité

1. Suppression d'un produit personnel

  ![](img/deletePersonnalProduct.gif)

2. Suppression d'un produit de groupe

  ![](img/deleteGroupProduct.gif)

3. Annulation de la suppression

  ![](img/denyDeleteProduct.gif)

---

### Tests mis en place

---

### Liens

- [Carte Trello](https://trello.com/c/MopHvPcT)
- [deleteProductPopup.java](https://github.com/make-kots-great-again/mobile/blob/master/makekotsgreatagain/app/src/main/java/com/morgan/make_kots_great_again/deleteProductPopup.java)