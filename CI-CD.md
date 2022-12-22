# Tests

## Automatisation des tests d'intégration

Pour pouvoir automatiser le client, une action GitHub est lancée à chaque fois qu'une pull request est créée ou modifiée, ou que le code du client est modifié.

Ces tests auraient théoriquement dû être lancés après chaque réussite des tests unitaires, c'est à dire après la réussite des deux actions ([DataObject](https://github.com/AMT-TEAM09/AMT-Labelizer/tree/master/.github/workflows/dataObjectTests.yaml) et [Labelizer](https://github.com/AMT-TEAM09/AMT-Labelizer/tree/master/.github/workflows/labelizerTests.yaml)]) testant les microservices. Cela nécessite donc une logique supplémentaire permettant de déterminer quelles actions sont en train de se lancer et de lancer l'action de test du client une fois que les deux actions précédentes ont réussi.

Cependant, GitHub ne permet pas ce genre de comportement comme indiqué [ici](https://stackoverflow.com/a/67721490). C'est pour cette raison que nous sommes partis sur une solution utilisant les pull requests. Cela nous a également forcé à mettre en place une protection de la branche `master`.

## Accès au DataObject

Les tests du DataObject et les tests d'intégrations nécessitant tout deux d'accéder au DataObject, nous avons dû empêcher que ces actions s'exécutent en parallèle en utilisant la [concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency).

# Déploiement

Nous avons décidés de créer des actions permettant de pousser nos images sur Docker Hub. Ces actions sont lancées à chaque fois que du code est poussé sur la branche `master`.