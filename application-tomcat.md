


Là encore, pas de complication. Il me faut un tomcat 8, je l'installe depuis les paquets.

https://blog.trifork.com/2014/07/14/how-to-remotely-debug-application-running-on-tomcat-from-within-intellij-idea/

```
export JPDA_OPTS="-agentlib:jdwp=transport=dt_socket, address=8000, server=y, suspend=n"
```

Dans VSCode la config de débuggage doit ressembler à ça:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Remote debug localhost:8000",
            "projectName": "escaleport (docker)",
            "request": "attach",
            "hostName": "localhost",
            "port": 8000
        }
    ]
}
```

A noter qu'on peut utiliser le debugger en ligne de commande `jdb` pour tester plus rapidement la communication:
```
jdb -attach localhost:8000
```

doc ici: https://docs.oracle.com/javase/7/docs/technotes/tools/windows/jdb.html

