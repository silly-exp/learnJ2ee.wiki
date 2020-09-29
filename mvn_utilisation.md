maven life cycles et phases

**clean**
* pre-clean
* clean
* post-clean

**default** 	
* **validate**  - validate the project is correct and all necessary information is available
* initialize, 
* generate-sources, 
* process-sources, 
* generate-resources, 
* process-resources, 
* **compile** - compile the source code of the project 
* process-classes, 
* generate-test-sources, 
* process-test-sources, 
* generate-test-resources, 
* process-test-resources, 
* test-compile, 
* process-test-classes, 
* **test** - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed 
* prepare-package, 
* **package**  - take the compiled code and package it in its distributable format, such as a JAR.
* pre-integration-test, 
* integration-test, 
* post-integration-test, 
* **verify**  - run any checks on results of integration tests to ensure quality criteria are met
* **install** - install the package into the local repository, for use as a dependency in other projects locally 
* **deploy** - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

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