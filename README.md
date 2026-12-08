# Banque d'images

Application web Java EE qui affiche des galeries d'images.

**Auteur :** Ihab Dahri

## Fonctionnalités

- **Mode aléatoire** : affiche 50 images au hasard.
- **Mode personnalisé** : on choisit une catégorie et un nombre d'images.
- Un message d'erreur s'affiche si la demande est impossible.

## Technologies

- Java 17, Jakarta EE 10
- Servlet, JSP, CDI
- GlassFish 7, Maven

## Architecture (MVC)

- **Contrôleur** : une seule servlet `FrontController` (patron Front Controller), qui délègue le travail à des commandes (patron Command) : `RandomGalleryCommand` et `CustomGalleryCommand`.
- **Modèle** : `Image`, `ImageCategory` et `ImageBank`, gérés par `GalleryService`.
- **Vues** : `gallery.jsp`, `custom.jsp` et `error.jsp`.
- **CDI** : les dépendances sont injectées avec `@Inject`. Une méthode producer choisit la bonne commande à chaque requête.

## Comment ça marche

1. Au démarrage, la servlet charge toutes les images du dossier `images/` en mémoire.
2. Chaque requête arrive sur `FrontController`.
3. Le producer CDI choisit la commande selon le paramètre `page` de l'URL.
4. La commande récupère les images via `GalleryService`, puis indique la vue à afficher.
5. La servlet transfère la requête à la JSP, qui affiche le résultat.

## Lancement

```bash
mvn clean package
asadmin deploy --force=true target/banque-images.war
```

Puis ouvrir : http://localhost:8080/banque-images/
