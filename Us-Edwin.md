## US M10 : Modification de la quantité d'un produit dans une liste

---

### Description de la US

En tant qu'utilisateur j’aimerais pouvoir modifier les quantités d'un produit d'une liste afin de mettre à jour ma liste.

---

### Description détaillée

- Chaque élement de la liste doit disposer d'un bouton "+" et d'un bouton "-" pour modifier la quantité du produit lui correspondant.
  - La quantité actuelle du produit est affichée entre ces deux boutons.
  - La quantité minimale d'un produit est de 1.
  - La quantité maximale d'un produit est de 20.
  - L'utilisateur ne peut pas modifier un produit qui ne lui appartient pas.

- Le bouton "Mode achat" permettant de lancer la page 3 vérifiera si des produits ont été modifiés et enverra une requête API afin de mettre à jour la liste dans la db et l'application si ceux-ci on été modifié.
  - Route API : **_https://kotsapp.herokuapp.com/server/api/shoppingList/updateQuantity/{productUID}_**
    - **_{productUID}_** est l'uuid du produit dans la liste, il permet de savoir qu'il s'agit de ce produit dans cette liste. Il fait parti des attribut de chaque objet Product.
  - Header de la requête : **"Authorization": {current_user_token}**
  - Corps de la requête (JSonObject) :

    ```json
    {
      "quantity": 2
    }
    ```

  - Type de la requête : **_PATCH_**

---

### Comportement attendu

- Si aucune quantité n'a été modifiée, l'application lance la page 3.

- Si une ou plusieurs quantités ont été modifiées, l'application se chargera de mettre à jour les données dans la base de données (requête API) et lancera ensuite la page 3.

- Si l'utilisateur essaie de modifier un produit dont il n'est pas la propriétaire, il ne pourra pas modifier la quantité de ce produit.

---

### Critères d'acception

- Avant de lancer la page 3 (mode achat), l'application doit toujours vérifié si une ou plusieurs quantités de produits ont été modifiés.

- Lorsqu'une ou plusieurs quantités de produits ont été modifiés, l'application mets à jour les quantités dans la db avant d'afficher la page 3 (liste d'achat).

---

### Capture d'écran de la fonctionnalité

![](img/page2_buttons_quantity.png)

---

### Démo de la fonctionnalité

1. Modifier la quantité en local

    ![](img/updateLocalQuantity.gif)

2. Modifier une seule quantité et envoyer les données dans la base de données

    ![](img/updateOneQuantity.gif)

3. Modifier plusieurs quantités et envoyer les données dans la base de données

    ![](img/updateMultipleQuantity.gif)

4. Passage à la page 3 (Mode achat) sans aucun modification de quantité

    ![](img/noUpdateQuantity.gif)

5. Empécher l'utilisateur de modifier la quantité d'un produit dont il n'est pas le propriétaire

    ![](img/cannotUpdateQuantity.gif)

---

### Tests mis en place

- Tests unitaires
  
    ```java
    package com.morgan.make_kots_great_again;

    import android.util.Log;

    import junit.framework.TestCase;

    import java.util.ArrayList;

    public class Page2Test extends TestCase {



        public void testQuantitiesHaveBeenChanged() {
            ArrayList<Product> prod = new ArrayList<Product>();
            ArrayList<Product> prod_mod = new ArrayList<Product>();

            Page2 page2 = new Page2();
            Product product1 = new Product(123, "product1", "brand1", "group", 1, "123-uid", "note");
            Product product2 = new Product(456, "product2", "brand2", "group", 1, "456-uid", "note");
            Product product3 = new Product(789, "product3", "brand3", "group", 1, "789-uid", "note");

            prod.add(product1);
            prod.add(product2);
            prod.add(product3);

            prod_mod.add(product1);
            prod_mod.add(product2);
            prod_mod.add(product3);

            assertEquals(false, page2.quantitiesHaveBeenChanged(prod, prod_mod));
        }
    }
    ```

    ```java
        /**
        * Compare both Arraylists (products & products_modified) in ordre to detect if we have modified the quantities
        *
        * @param products
        * @param products_modified
        * @return true if any quantity has been changed or false if nothing has been changed
        */
        public boolean quantitiesHaveBeenChanged(final ArrayList<Product> products, final ArrayList<Product> products_modified)
        {
            boolean qty_changed = false;

            for(int i = 0; i<products.size(); i++)
            {
                if(!products.get(i).equals(products_modified.get(i)))
                {
                    qty_changed = true;
                    break;
                }
            }

            return qty_changed;
        }
    ```

---

### Liens

- [Carte Trello](https://trello.com/c/sILyofBw)
- [Page2.java](https://github.com/make-kots-great-again/mobile/blob/master/makekotsgreatagain/app/src/main/java/com/morgan/make_kots_great_again/Page2.java)