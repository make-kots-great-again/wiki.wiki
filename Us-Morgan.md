### US M5 : Connexion mobile (mail + mdp)

---

### Table des matières

- [Description de la US](#description-de-la-us)
- [Description detaille](#description-detaille)
- [Comportement attendu](#comportement-attendu)
- [Critere acceptation](#critere-acceptation)
- [Capture ecran de la fonctionnalite](#capture-ecran-de-la-fonctionnalite)
- [Demo de la fonctionnalite](#demo-de-la-fonctionnalite)
- [Tests mis en place](#tests-mis-en-place)
  * [Test 1](#test-1)
  * [Test 2](#test-2)

---

### Description de la US

En tant qu'utilisateur j'aimerais pouvoir me connecter via une adresse mail et un mot de passe afin de lier mon application mobile à mon compte (web).

---

### Description detaille

- La page Login doit être la première page que l'utilisateur doit voir.
- Il faut un champ de texte pour que l'utilisateur puisse mettre son adresse mail ou bien son pseudo.
- Il faut un champ de texte pour que l'utilisateur puisse mettre son mot de passe.
- Il faut masqué le mdp (en utilisant la technique des * à la place des lettres).
- Il faut 1 bouton "Sign in" permettant de l'identifier.
    - Lorsque l'on clique sur le button "sign in" il va vérifier si le pseudo/mail et mdp sont correctes via une requete vers l'api.
    - Requête API utilisé : "**_`https://kotsapp.herokuapp.com/server/api/login`_**"
- Si les identifiants sont incorrectes : 
    - Un "pop-up" (Toast en terme Android) apparait sur l'écran afin d'indiquer à l'utilisateur qu'il y a une erreur.
        - Msg d'erreur : "**_`⚠️ Incorrect username or password.`_**"
- Si les identifiants et mdp sont correctes : 
    - Passe à la page suivante (Activité suivante).
- Il faut 1 button "Qr Scan" permettant de lancer le scan de code QR.
    - Ceci permettra a l'utilisateur d'utiliser la camera de son smartphone au lieu d'utiliser son clavier afin de se logger.

---

### Comportement attendu

L'utilisateur va saisir son adresse mail ou son pseudo ainsi que son mot de passe dans les champs appropriés, et ensuite cliquer sur le bouter "Sign In" pour s'identifier.

Si la combinaison de pseudo/mail et mot de passe est correcte (Reponse reçu via une requête vers l'API), l'utilisateur est redirigé vers la page suivante de l'application mobile.

Si la combinaison de pseudo/mail et mot de passe n'est PAS correcte, l'utilisateur va voir un "pop-up" lui notifiant que sa combinaison de mail/pseudo et mot de passe n'est pas correcte.

---

### Critere acceptation

Pour le premier champ (Email ou Username) :
- Doit être soit un pseudo ou une adresse mail d'un utilisateur déjà existant dans la base de donnée.

Pour le second champ (Password) :
- Doit être le mot de passe qui correspond au pseudo/ mail saisie dans le champ précédent.

---

### Capture ecran de la fonctionnalite

![](img/5_mock.png)

---

### Demo de la fonctionnalite

![](img/morgan_demo1.gif)

---

### Tests mis en place

#### Test 1

**Vérifie si l'utilisateur a saisie une combinaison correcte de mail/pseudo et mot de passe.**

> Je veux vous montrer le message d'erreur approprié lors d'un cas de figure où la combinaison est incorrecte.

![](./img/morgan_demo2.gif)

#### Test 2

1. **Vérifie si l'utilisateur est bien connecté à internet.**

> J'ai désactivé la connection internet (intentionelement) afin de pouvoir visualiser le message d'erreur correspondant.
- Message d'erreur : **`"⚠️ No internet connection !"`**

2. **Vérifie si l'API est accesible.**

> J'ai entré un lien erroné afin de voir le message d'erreur correspondant.
- Message d'erreur : **`"⚠️ Error connecting to Database"`**

![](./img/morgan_demo3.gif)

---

### Lien Trello

[Carte trello](https://trello.com/c/PmvKBpp4)