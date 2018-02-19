Là encore, pas de complication. Il me faut un tomcat 8, je l'installe depuis les paquets.

Pour le passer en débug sur ubuntu ce qui me semble le plus simple est d'éditer `/etc/default/tomcat8` et de décommenter la ligne avec la config de la VM permettant le débug sur le port 8000:

```
# To enable remote debugging uncomment the following line.
# You will then be able to use a java debugger on port 8000.
JAVA_OPTS="${JAVA_OPTS} -Xdebug -Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n"
```
