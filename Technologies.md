# Choix technologiques

## [JDK 17](https://adoptium.net/)

Pour pouvoir bénéficier des dernières fonctionnalités de Java ([record](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Record.html), [pattern matching](https://docs.oracle.com/en/java/javase/18/language/pattern-matching-switch-expressions-and-statements.html)), nous avons choisi de travailler avec la version 17 de Java. De plus, cette dernière est encore en LTS (Long Term Support).

## [Maven](https://maven.apache.org)

Nous l'avons choisi car il est largement utilisé par la communauté Java. Nous possédons également une certaine expérience avec ce gestionnaire de dépendances.

## [JUnit](https://junit.org/junit5/)

Étant une des librairies de test les plus utilisées et possédant une bonne documentation, JUnit est parfait pour notre situation.

## [dotenv-java](https://github.com/cdimascio/dotenv-java)

Nous avons choisi cette librairie car elle ne nécessite aucunes dépendances supplémentaires et sa documentation est très claire.

## [SDK AWS](https://github.com/aws/aws-sdk-java-v2/#using-the-sdk)

Pour communiquer avec les services d'Amazon, nous avons décidé d'utiliser leur SDK pour éviter de devoir réinventer la roue.

## [Spring Boot](https://spring.io/projects/spring-boot)

Etant une des librairies les plus utilisées pour développer des applications Java et possédant un écosystème très riche, nous avons décidé de l'utiliser pour réaliser notre `API`.

## [Jackson](https://github.com/FasterXML/jackson)

Ayant déjà utilisé cette librairie pour le projet précédent, nous l'avons à nouveau choisie pour sa facilité d'utilisation.

## [JCommander](https://jcommander.org/)

La documentation fournie étant au top et la librairie très petite, nous sommes parti sur cette dernière pour réaliser un `CLI` simple.

## [Methanol](https://mizosoft.github.io/methanol/)

Pour pouvoir réaliser des requêtes HTTP gérant les fichiers, nous avons choisi cette librairie car elle est très légère et n'est qu'un wrapper autour du [HttpClient](https://docs.oracle.com/en/java/javase/17/docs/api/java.net.http/java/net/http/HttpClient.html) de Java.

## Gestion des données sensibles
Nous avons choisi de transmettre les données sensibles (clés d'accès) à nos containers docker via un fichier .env, étant donné que l'alternative des docker secrets nécessite d'utiliser [Docker Swarm](https://docs.docker.com/engine/swarm/).