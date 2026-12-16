# Banque d'images
Auteur:Ihab Dahri

Une  appli web qui affiche des images tirées d'une banque de 82 catégories.
Par défaut on voit 50 images au hasard. Le bouton "Personnalisé" permet de choisir
une catégorie et le nombre d'images à afficher.

J'ai utilisé une architecture MVC avec une seule servlet (FrontController) qui reçoit
toutes les requêtes et les passe à la bonne commande (RandomGalleryCommand ou
CustomGalleryCommand). Les images sont chargées en mémoire au démarrage, et l'affichage
se fait avec des JSP. Les dépendances sont gérées avec CDI.

Pour lancer le projet (Java 17, Maven, GlassFish 7) :

    mvn clean package
    asadmin deploy --force=true target/banque-images.war

Puis aller sur http://localhost:8080/banque-images/
