# Trunk Based Development

Nous utilisons principalement le concept de [trunk based development](https://trunkbaseddevelopment.com/). Tous les commits sont push directement sur la branche develop.

Lors d'une release, une pull request est créée pour merger develop dans master. Cette pull request est ensuite revue par un autre développeur.

# Protection des branches

La branche master est protégée. Elle ne doit pas être modifiée directement (à l'exception de modification de la documentation via l'interface web de GitHub). Pour modifier la branche master, il faut créer une pull request.