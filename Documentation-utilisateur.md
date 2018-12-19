# Documentation avec Jekyll dans Github

La documentation utilisateur est en toute logique versionnée avec le code qu'elle documente. J'ai donc choisi de l'inclure dans le dépôt git du projet. Comme github permet de générer un site static décent à partir du répertoire docs de la branche master, j'ai opté pour cette solution simple.

Pour l'activer aller dans l'onglet settings du projet et renseigner les informations nécessaires dans le cadre GitHub Pages. 

GitHub utilise Jekyll pour générer le site à partir des fichiers md de mon répertoire de documentation. Il est bien sur possible d'utiliser d'autre format de fichier mais le markdown de base devrait me suffire (oui le md de jekyll n'est pas github floavour...). Je ne me suis pas replongé dans jekyll puisque toute la partie installation est gérée par GitHub.

Tous les fichiers fichier.md du répertoire docs sont traduits en fichier fichier.html et mis en ligne à https://silly-exp.github.io/learnTech/

Voir la page de doc https://pages.github.com/ : il est aussi possible de créer un dépôt username.github.io qui sera automatiquement utilisé pour la page https://username.github.io.

# Autres possibilités

Autre site qui me semble intéressant pour la documentation des logiciels: https://readme.io/