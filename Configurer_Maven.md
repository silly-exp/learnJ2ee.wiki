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

## Ajout d'un certificat pour accéder à un nexus privé:
Copie du Keystore Java dans le projet
```bash
cp /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/security/cacerts cacerts-et-nexus
```

Récupération du certificat du nexus
```bash
keytool –printcert –rfc –sslserver url.du.serveur.nexus.fr > certificat-nexus.cert
 -printcert          Imprime le contenu d'un certificat
 -rfc                        sortie au style RFC
 -sslserver <server[:port]>  Port et hôte du serveur SSL
```
Importe un certificat du nexus le keystore cacerts-et-nexus
```bash
echo –e "changeit\nchangeit\noui" | keytool -importcert -trustcacerts -file certificat-nexus.cert -alias forge_din_dev -keystore cacerts-et-nexus
 -importcert         Importe un certificat ou une chaîne de certificat
 -trustcacerts       certificats sécurisés issus de certificats CA
 -file <filename>    nom du fichier d'entrée
 -alias <alias>                  nom d'alias de l'entr▒e ▒ traiter
 -keystore <keystore>            nom du fichier de cl▒s
 ```
 Le echo donne les réponses au question posées par keytool en mode interractif

Et puis à la fin ben ça marche pas mieux...