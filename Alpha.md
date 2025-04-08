# Bienvenue sur le Wiki de ThristyQuest !

Cette application mobile est un projet étudiant de [Croguennoc Romain](https://github.com/CroguennocRomain), [Menard Paul](https://github.com/PaulDranem) et [Paitier Mathias](https://github.com/mpaitier). Le but de cette application est de pouvoir partager sa consommation d'alcool avec ses amis tout en étant en compétition avec ces derniers.

Sur ce wiki vous trouverez diverses informations sur le développement de notre application.

## Informations sur l'environnement et l'application
Notre application a été conçue pour les téléphones, principalement pour des téléphones en 1080 x 2400 px. Notre application fonctionne aussi bien sur Android 7 (Nougat) que sur Android 15 (VanillaIceCream).

## Modifications par rapport au projet initial
La principale différence par rapport à notre première ébauche de projet est la disparition de la fonctionnalité de la carte. En effet, il nous fallait réduire le nombre de fonctionnalités pour pouvoir mener à bien notre projet. Nous pouvons aussi noter que les badges à acquérir n'apparaissent désormais plus sur l'écran principal. De plus, nous avons ajouté un bouton d'ajout rapide d'ami lors de la recherche d'utilisateurs.

De plus on a également fait quelques changements de design par exemple par rapport à ce qu'on avait prévu (affichage de donnée sur deux lignes plutôt qu'une, ou utilisation de bouton "Valider"/"Anuller" plutot que des logos "V"/"X" après avoir testé les deux possibilités.

## Rapport d'avancement

### Ce qui a été fait 
* Interactions générales :
  * Barres de navigations en [bas](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/components/BottomNavBar.kt) et en [haut](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/components/TopBar.kt) de l'écran
  * Redirection vers une ligue si interaction
* Menu principal
  * [MainMenu](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/MainMenuScreen.kt) :
    * Section "Top Boisson" (qui affiche les boissons qui donnent le plus de points actuellement (change en fonction des boissons rarement utilisées)
    * Section "Ajouter une boisson" : 
      * Lorsque l'on clique dessus, un menu s'affiche pour entrer des informations sur la boisson (pour l'instant les informations ne servent pas)
      * Bouton valider et annuler
      * Entrées textes pour l'utilisateur
    * Section "Historique des publications" : 
      * Menu scrollable des publications passées du compte
      * On peut cliquer sur une publication pour voir plus d'informations la concernant
* Menu profil
  * Une page d'[inscription](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/LoginScreen.kt) pour se créer un compte (ou se connecter)
  * [profil](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/ProfileScreen.kt) : 
    * Bouton de tri en fonction du niveau de chaque boisson ou en fonction de son nom
    * Informations concernant chaque boisson liée au profil
    * Statistiques détaillées du profil
    * badges débloqués par le profil avec étapes de déverrouillage
    * Edit du profil
      * changement Nom, Prénom, Âge
      * changement photo de profil
  * [paramètres](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/SettingsScreen.kt) :
    * Modification du thème
    * Activation ou non des notifications
    * Informations liés à l'application
    * déconnexion
* Menu social : 
  * Redirection vers le [profil de l'ami(e)](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/social/FriendProfileScreen.kt) si on clique sur lui/elle
  * [Accueil](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/social/SocialScreen.kt) : 
    * Barre de recherche qui permet d'afficher les utilisateurs
    * Ajout rapide d'ami depuis la recherche (bière qui se vide et se rempli en fonction de l'état de l'amitié)
    * Affichage des ligues de l'utilisateur et son nombre; chaque ligue affiche sa photo, son nom, son nombre d'utilisateurs et la position de l'utilisateur
    * Bouton d'ajout de ligue : 
      * Création d'une ligue (**nom de ligue** et photo de ligue non obligatoire)
      * Ajout par l'entrée d'un code
    * Affichage des amis de l'utilisateur et son nombre; chaque ami est placé dans une grille à 3 colonnes où l'on peut voir sa photo de profil et son nom 
  * Contenu de la ligue : 
    * Affichage des [informations essentielles](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/screens/social/LeagueContentScreen.kt) telles que : 
      * Barre d'information et de navigation : 
        * Flèche pour retourner en arrière
        * Photo et nom de ligue 
        * Bouton de modification si l'utilisateur est le propriétaire de la ligue; fait apparaître un pop-up pour modifier la photo et/ou le nom de la ligue
      * Le niveau de la ligue avec une barre d'expérience
      * Le code de la ligue avec un bouton permettant de partager
    * Informations sur les [membres](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/components/LeagueMembersContent.kt) de la ligue : nombre de membres et liste des membres avec leur photo de profil, leur nom, leur niveau et leur classement (le propriétaire est identifiable par l'étoile)
    * Informations sur les [statistiques](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/components/LeagueStatsContent.kt) de la ligue; possibilité de choisir une "unité de mesure" pour la consommation totale
    * [Historique](https://github.com/mpaitier/ThristyQuest/blob/main/app/src/main/java/com/example/thirstyquest/ui/components/LeagueHistContent.kt) des publications de la ligue depuis sa création, possibilité de trier du plus ou moins récent ou inversement

### Ce qu'il reste à faire
* Toutes les interactions qui manipulent des données qui seront présentent dans notre base de données sont à revoir, telles que: la gestion des ligues, des amis, des publications ou encore du profil.
* Modifier la police d'écriture de l'application.
*Gérer la classe publication pour qu'on puisse afficher les publications sur les différents écrans
* Retenir les informations de connexion pour ne pas avoir à se connecter à chaque fois
* Menu principal : 
  * Gestion de la publication (appareil photo, noter sur un serveur toutes les informations d'une publication)
* Profil : 
  * Pouvoir trier la collection en fonction de la date de dernière modification
  
