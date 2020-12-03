## US 5 Bis : Connexion mobile (QR)

---

### Description de la US

En tant qu’utilisateur j’aimerais pouvoir me connecter par le biais d'un code QR afin de lier mon application mobile à mon compte (web).

---

### Description detaillée

- La page PageQR est accessible depuis l'activité Login est appuyant sur le bouton "QR Scan".
- Il faut une surfaceView pour pouvoir afficher ce que la caméra envoi à l'application.
- Il faut une cameraSource pour utiliser une instance de la caméra.
- Il faut une Textview pour spécifier à l'utilisateur de scanner un code QR.
- Il faut un BarcodeDetector paramétré pour scanner les code QR qui seraient présent dans l'activité.

  - Á chaque détection d'un code QR, l'application fera une requête API sur l'url "**_`https://kotsapp.herokuapp.com/server/api/user/groups`_**".

- Si le code QR est valide, l'application passe à l'activité suivante (Page2).
- Si le code QR est invalide, l'application retourne à l'activité précédante (Login).

---

### Comportement attendu

- Une fois appuyé sur le bouton "QR Scan", l'application lance l'activité "Page_Qr" sur laquelle se trouve la surface d'affichage de la caméra.

  - Si l'utilisateur n'a pas encore donné l'autorisation à l'application d'accéder à la caméra de son appareil, un pop-up apparaît pour lui demander l'autorisation en question. L'activité "Page_Qr" ne sera pas lancée temps que cette demande n'aura pas été acceptée.

- Si l'utilisateur scanne un code QR valide, il sera connecté et donc rediriger vers l'activité "Page2".

- Si l'utilisateur scanne un code QR invalide, il sera redirifé sur l'activité Login.

---

### Critere acceptation

- Si l'application n'a pas l'autorisation d'accéder à la caméra, elle demande à l'utilisateur de la lui donner.

  - Si l'utilisateur accepte, il accedera alors à l'activité "Page_Qr".
  - Si l'utilisateur refuse, il restera dans l'activité "Login".

- Si l'on détecte un code QR valide, l'utilisateur est connecté.
- Si l'on détecte un code QR invalde, on retoure à l'activité "Login".

---

### Capture ecran de la fonctionnalite

![](img/page2_screen.png)

(la vue de la caméra est volontairement noircie mais c'est bien là que l'on affiche ce que la caméra envoie)

---

### Demo de la fonctionnalite

1. Démos de demande de permission

![](img/edwin_qr_code_perm_granted.gif)

![](img/edwin_qr_code_perm_not_granted.gif)

2. Démo avec un code QR valide

![](img/edwin_qr_code_valide.gif)

3. Démo avec un code QR invalide

![](img/edwin_qr_code_invalide.gif)

---

### Tests mis en place

1. Les permissions d'accès à la caméra sont-elles bien accordées

![](img/edwin_qr_code_perm_granted.gif)

- Message d'erreur : **`"camera permission granted"`**

![](img/edwin_qr_code_perm_not_granted.gif)

- Message d'erreur : **`"camera permission not granted"`**

---


## US 8 : Ajouter un produit dans un liste

---

### Description de la US

En tant qu'utilisateur j’aimerais pouvoir ajouter un produit existant dans la db dans une liste afin de la remplir.

---

### Description détaillée

- L'activité Page2 affiche un popup lorsque l'utilisateur presse le bouton "Add product".

- Le popup contient:
  - Un AutoCompleteTextView permettant de rechercher un produit en particulier.
    - Le seuil de l'AutoCompleteTextView vaut 3.
  - Un Textview affichant "Quantité :".
  - Un NumberPicker permettant de choisir la quantité de produit à ajouter dans la liste.
    - Ce NumberPicker peut aller de 1 à 20.
  - Un TextView affichant "Propriétaire :".
  - Un RadioGroup pour grouper les deux RadioButton suivant:.
    -  Un RadioButton affichant "Moi". Ce bouton est coché par défaut.
    -  Un RadioButton affichant "Groupe".
  - Un Button affichant "Ajouter"

- Quand l'utilisateur écrit dans l'AutoCompleteTextView et qu'il a franchi le seuil, l'application fera la requête API pour récupérer la liste des produit contenant le pattern écrit par l'utilisateur.
  - Route de la requête : "http://kotsapp.herokuapp.com/server/api/products/:pattern"
  - Le header contiendra la clé "Authorization" ayant pour valeur le token de l'utilisateur.
  - Il n'y a pas de body.

- Les informations utilent de la réponses sont le nom et le code des produits.

- Si l'utilisateur se trouve dans sa liste personnelle, les boutons de type Radio ne seront pas affiché.

- Lors de l'utilisation du bouton "Ajouter", l'application fera la requête API pour ajouter le produit dans la liste
  - Route de la requête : "http://kotsapp.herokuapp.com/server/api/shoppingList/addProduct/:groupID".
  - Le header contiendra la clé "Authorization" ayant pour valeur le token de l'utilisateur.
  - Le body contiendra un JsonObject de la forme suivante:
    - La propriété "code" correspond au code du produit écrit dans l'AutoCompleteTextView
    - La propriété "quantity" correspond à la valeur du NumberPicker
    - La propriété "groupProduct" vaudra true si le bouton radio correspondant est coché, sinon la propriété n'est pas mise dans le JsonObject

    ```JSON
    {
        "code": 18192,
        "quantity": 2,
        "groupProduct": true
    }
    ```

    nb: l'API assume que le produit est pour l'utilisateur de base si la propriété "groupProduct" n'est pas "true".

- Une fois la réponse de l'API reçue, le popup se fermera et l'application affichera un Toast contenant le message de la réponse de la requête afin d'informer l'utilisateur du résultat de la requête.

---

### Comportement attendug

L'utilisateur appuiera sur le bouton "Ajouter produit" de l'activité Page2 pour faire apparaitre le popup lui permettant de choisir un produit à ajouter et d'en paramétrer la quantité ainsi que le propriétaire de ce produit (lui ou le groupe)

Dans le popup, l'utilisateur rentre le nom du produit dans le champ de texte prévu à cet effet. Il sélectionne la quantité et coche le bouton pour choisir si ce produit est pour lui ou pour le groupe.

Quand il a fini de "paramétrer le nouveau produit", il appuie sur le bouton "Ajouter".

Le popup se ferme et l'utilisateur peut voir un message apparaitre en bas de l'écran lui indiquant l'issue de la requête (succès ou l'erreur reçues par la requête).

---

### Critères d'acception

- Lorsque l'utilisateur appuie sur le bouton "Ajouter produit" dans l'activité Page2, le popup apparait.

- Lorsque l'utilisateur franchi le seuil de l'AutoCompleteTextView, la liste des produits potentiels correspondants au pattern s'affichent.

- Lorsque l'utilisateur veut ajouter un produit dans sa liste personnelle, les boutons radio sont invisibles.

- Lorsque l'utilisateur veut ajouter un produit dans une liste de groupe, les boutons radio sont visibles et le bouton radio "Moi" est déjà coché.

- Lorsque l'utilisateur appuie sur le bouton "Ajouter" du popup, celui-ci se ferme et un Toast affiche le message de la réponse de la requête.

---

### Capture d'écran de la fonctionnalité

1. Bouton "Ajouter produit"

  ![](img/page2_addProductBtn.png)

2. Popup

  ![](img/addProduct_popup.png)

3. Recherche produit

  ![](img/addProcutPopup_autocomplettextview.png)
  
---

### Démo de la fonctionnalité

1. Ajout de produit dans une liste de groupe pour l'utilisateur
   
   ![](img/addProduct_group_owner.gif)

2. Ajout de produit dans une liste de groupe pour le groupe

  ![](img/addProduct_group_.gif)

3. Ajout de produit dans une liste personnelle

  ![](img/addProduct_personal.gif)

4. Produit inconnu

  ![](img/addProduct_unknownProduct.gif)

5. Produit déjà présent dans la liste

  ![](img/addProduct_alreadyExist.gif)

---

### Tests mis en place

---