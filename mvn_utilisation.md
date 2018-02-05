maven life cycles et phases

**clean**
* pre-clean
* clean
* post-clean

**default** 	
* validate, 
* initialize, 
* generate-sources, 
* process-sources, 
* generate-resources, 
* process-resources, 
* compile, 
* process-classes, 
* generate-test-sources, 
* process-test-sources, 
* generate-test-resources, 
* process-test-resources, 
* test-compile, 
* process-test-classes, 
* test, 
* prepare-package, 
* package, 
* pre-integration-test, 
* integration-test, 
* post-integration-test, 
* verify, 
* install, 
* deploy

**site**
* pre-site, 
* site, 
* post-site, 
* site-deploy

si on fait `mvn compile` toutes les phases du cycle de vie default sont exécutées jusqu'à compile inclusivement.
`mvn clean deploy site-deploy` permet faire le ménage de builder et déployer le code et la doc.

On peut aussi appeler des goal hors cycle de vie comme 
```bash
mvn archetype:generate
mvn checkstyle:check
```

Note: les phases du cycle de vie sont associées à des goals et ces goals dépendent du packaging du projet (jar, war, ear, etc.)

On peut associer des goals de divers plugins à une phases dans le pom.



Générer un projet maven:
```bash
mvn archetype:generate -DgroupId=com.test -DartifactId=mytest
```
Si on ne fournit pas de paramètres il suffit de répondre aux questions. 