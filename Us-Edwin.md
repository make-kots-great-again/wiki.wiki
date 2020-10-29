## US 5 Bis : Connexion mobile (QR)

---

### Description de la US

En tant qu’utilisateur j’aimerais pouvoir me connecter par le biais d'un code QR afin de lier mon application mobile à mon compte (web).

---

### Description detaille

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

2. Démo avec un code QR invalide

![](img/edwin_qr_code_invalide.gif)

---

### Tests mis en place

1. Les permissions d'accès à la caméra sont-elles bien accordées

![](img/edwin_qr_code_perm_granted.gif)

- Message d'erreur : **`"camera permission granted"`**

![](img/edwin_qr_code_perm_not_granted.gif)

- Message d'erreur : **`"camera permission not granted"`**

---
