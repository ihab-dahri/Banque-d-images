Ihab Dahri

# Banque d'images

Application web qui permet de parcourir une banque d'images classées par catégorie.

Par défaut, la page affiche 50 images choisies au hasard. Le mode personnalisé permet
de choisir une catégorie et un nombre d'images. Si la demande n'est pas possible,
un message d'erreur s'affiche.

L'application suit une architecture MVC : une seule servlet reçoit toutes les requêtes
et les confie à la bonne commande, le modèle gère les images en mémoire, et les pages
sont affichées avec des JSP. Les dépendances sont gérées avec CDI.
