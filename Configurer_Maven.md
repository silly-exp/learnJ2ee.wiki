# Configurer Maven.

https://maven.apache.org/settings.html

Les settings maven (fichier settings.xml) ont pour vocation a recueillir la configuration du projet qui est propre à un environnement donné et qui ne doit pas être publiée. Par exemple les dépôts locaux ou les information d'authentification.

## Settings

* settings global pour l'installation Maven: ${maven.home}/conf/settings.xml
* settings propre à l'utilisateur: ${user.home}/.m2/settings.xml

Les paramètres des deux fichiers sont fusionné en donnant priorité aux valeurs de la conf utilisateur.

Commande pour indiquer quels fichiers de settings prendre s'ils ne sont pas dans les répertoires par défaut.
```bash
mvn install --settings c :\user\settings.xml --global-settings c :\global\settings.xml
````