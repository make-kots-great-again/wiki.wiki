### US M5 : Connexion mobile (pseudo/mail + mot de passe)

---

### Table des matières

- [Description de la US](#description-de-la-us)
- [Description detaille](#description-detaille)
- [Supplement sur la requete API utilisee](#supplement-sur-la-requete-api-utilisee)
  * [Requete](#requete)
  * [Reponse](#reponse)
  * [Reponse correcte](#reponse-correcte)
  * [Reponse incorrecte](#reponse-incorrecte)
- [Comportement attendu](#comportement-attendu)
- [Critere acceptation](#critere-acceptation)
- [Capture ecran de la fonctionnalite](#capture-ecran-de-la-fonctionnalite)
- [Demo de la fonctionnalite](#demo-de-la-fonctionnalite)
- [Tests mis en place](#tests-mis-en-place)
  * [Test 1](#test-1)
  * [Test 2](#test-2)
- [Instrumented Android Tests](#instrumented-android-tests)
  * [Tests special android mis en place](#tests-special-android-mis-en-place)
    + [Fonction original](#fonction-original)
  * [Resultat des tests](#resultat-des-tests)
    + [Demo](#demo)
- [Liens](#liens)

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
    - L'utilisateur est redirigé vers la page suivante (Activité suivante).
- Il faut 1 button "Qr Scan" permettant de lancer le scan de code QR.
    - Ceci permettra a l'utilisateur d'utiliser la camera de son smartphone au lieu d'utiliser son clavier afin de se logger.

---

### Supplement sur la requete API utilisee

#### Requete

Requête API **POST** où l'on envoie le _`pseudo ou l'adresse mail`_ ainsi que le _`mot de passe`_.

Exemple :

```json
{
    "pseudo": "james",
    "password":"toto"
}
```

#### Reponse

#### Reponse correcte

Lors d'une réponse correcte (pseudo/mail et mot de passe correcte)


```json
{
    "success": true,
    "user": {
        "userId": "75fdddd5-e98f-4d55-b551-018d382dde0c",
        "username": "james",
        "userEmail": "james@gmail.com",
        "token": "JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyRW1haWwiOiJqYW1lc0BnbWFpbC5jb20iLCJ1c2VySWQiOiI3NWY4ODAzNS1lOThmLTRkNTUtYjU1MS0wMThkYjgyZGRlMGMiLCJpYXQiOjE2MDY1NTk4ODQsImV4cCI6MTYwNzE2NDY4NH0.u2GGdq31839473hd83uWTzmY7vcdf1nWoT5nHXkK8qWndhf"
    }
}
```

#### Reponse incorrecte

Lors d'une réponse incorrecte (pseudo/mail et mot de passe incorrecte)

```json
{
    "success": false,
    "message": "Authentication failed !"
}
```

Donc pour savoir si l'utilisateur a entrée la bonne combinaison de pseudo/mail et mot de passe, on regarder le champs "**`success`**" :
- Si celui-ci est à "**false**" => Mauvaise combiaison.
- Si celui-ci est à "**true**" => On le redirige vers la prochaine page (activité).

---

### Comportement attendu

L'utilisateur va saisir son adresse mail ou son pseudo ainsi que son mot de passe dans les champs appropriés, et ensuite cliquer sur le boutton "Sign In" pour s'identifier.

Si la combinaison de pseudo/mail et mot de passe est correcte (réponse reçu via une requête vers l'API), l'utilisateur est redirigé vers la page suivante de l'application mobile.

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

**L'utilisateur a saisie une combinaison incorrecte de mail/pseudo et mot de passe.**

![](./img/morgan_test1.gif)

#### Test 2

**Vérifie si l'utilisateur est bien connecté à internet.**

> J'ai désactivé la connection internet (intentionelement) afin de pouvoir visualiser le message d'erreur correspondant.
- Message d'erreur : **`"⚠️ No internet connection !"`**

![](./img/morgan_test2.gif)

---

### Instrumented Android Tests

Il y a 2 types de test sous android :
1. **Junit** :
    - Le classic, c'est les tests qui permettent de tester une fonction qui ne dépend pas d'un **`context`** particulier ou d'une **`activité`**.
    - Ce qu'on utilise souvent dans la programmation JAVA.
2. **Instrumented Android Test** :
    - Des tests un peu spéciaux, qui permettent de tester une fonction se trouvant dans une **`activité`** ou qui dépendent d'une **`activité`**.
    - Pour notre application mobile, la plupart des tests seront de ce types.

#### Tests special android mis en place

```java
@RunWith(AndroidJUnit4.class)
public class TestLogin {

    @Rule
    public ActivityScenarioRule<Login> activityRule = new ActivityScenarioRule<>(Login.class);

    //Test de la fonction "isConnectedToInternet()" permettant de savoir si un utilisateur à accès à internet.
    @Test
    public void test_isConnectedToInternet(){
        activityRule.getScenario().onActivity(activity -> {
            Login login = new Login();
            login.isConnectedToInternet(activity);
        });
    }

    //Test de la fonction "launch_page2()" permettant d'accéder à la page2.
    @Test
    public void test_launch_page2(){
        activityRule.getScenario().onActivity(activity -> {
            Login login = new Login();
            login.launch_page2(activity);
        });
    }
```

##### Fonction original

```java
    /**
     //-----------------------------------------------------------
     // Function that checks if user is connected to internet
     //-----------------------------------------------------------
     * @param activity
     * @return (boolean) true if user is connected, false otherwise
     */
    protected boolean isConnectedToInternet(Activity activity) {
        ConnectivityManager connectivityManager = (ConnectivityManager) activity.getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo networkInfo = connectivityManager.getActiveNetworkInfo();
        boolean result = networkInfo != null && networkInfo.isConnected();
        if (!result){
            Toast.makeText(activity, "⚠️ No internet connection !", Toast.LENGTH_SHORT).show();
            return false;
        }
        return true;
    }
```

```java
    /**
     //-----------------------------------------------------------
     // Function that destroy current activity and launch "Page2"
     //-----------------------------------------------------------
     * @param activity
     */
    protected void launch_page2(Activity activity){
        Intent intent = new Intent(activity, Page2.class);
        activity.startActivity(intent);
        activity.finish();// Kills curent activity
    }

```

---

#### Resultat des tests

![](./img/morgan_test_result.png)

##### Demo

![](./img/morgan_test_result.gif)

---

### Liens

- [Carte trello](https://trello.com/c/PmvKBpp4)
- [Login.java](https://github.com/make-kots-great-again/mobile/blob/master/makekotsgreatagain/app/src/main/java/com/morgan/make_kots_great_again/Login.java)
- [Test special android - TestLogin.java](https://github.com/make-kots-great-again/mobile/blob/USM18_noteProduit/makekotsgreatagain/app/src/androidTest/java/com/morgan/make_kots_great_again/TestLogin.java)