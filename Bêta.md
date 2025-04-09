## Rapport d'avancement de la version **Bêta**

Etant donné que nous n'avions aucune expérience avec **Firebase**, notre prototype alpha n'était pas adapté et nous avons dû modifier presque l'intégralité de nos fonctions pour que cela fonctionne mieux avec notre base de données.

### Ce qui a été fait 
* Authentification des utilisateurs et création de comptes
* Les utilisateurs peuvent ajouter d'autres utilisateurs en ami (following) via la barre de recherche (l'utilisateur ne se voit pas dans la barre de recherche)
* L'utilisateur peut se renommer et changer sa photo de profil
* L'utilisateur peut créer et rejoindre une ligue. Toutes les informations des différents écrans d'une ligue sont reliés à la base de données.
* L'utilisateur peut publier sa consommation. Les différentes statistiques (volume consommé, prix et points) de la publication ont un impact direct sur son profil et ses ligues.
* Les publications ont des photos que l'utilisateur et ses amis peuvent visionner
* Dans la barre de recherche, il est possible de vider la recherche avec un simple bouton
* Les points attribués aux catégories varient toutes les 3H. Si un utilisateur se connecte et que les points n'ont pas été mis à jour depuis au moins 3h, ils se mettent à jour tout seul.
* Menu "Top Boissons" sur l'écran principal qui affiche les boissons qui rapportent le plus de points actuellement, il est cliquable pour afficher plus d'informations
* Les publications peuvent renseigner le volume de la consommation qui va ensuite s'incrémenter dans les stats de ligue et de profil
* L'utilisateur peut consulter ses statistiques ainsi que sa collection
* L'utilisateur peut consulter ses dernières publications directement sur le Menu Principal
* L'utilisateur peut consulter dans l'onglet social sa liste d'amis qui se met à jour à chaque nouvel ajout ou suppression d'amitié
* Les profil des amis permet de consulter leur niveau d'XP, leurs dernières publications ainsi que leur nombre d'abonnés et d'abonnements

### Ce qui reste à faire
* Adapter la taille des images partout où elles apparaissent
* Avoir des images de base pour le profil et la ligue à la création
* les statistiques du profil ami  
* Gestion des badges
* Affichage des préférence dans les statistiques utilisateur
* N'afficher que les catégories où on a consommé dans la collection
* Lors de la modification du profil, afficher la photo de profil
* Afficher réellement les boissons en tendance
* Etoffer les catégories
* Rendre clickable les nom des amis dans les listes d'amitié des profils ami
* Peut-être afficher la collection sur les profils ami et pas seulement les publications
* Mettre en place le thème sombre et les notifications
* Améliorer les couleurs de l'application