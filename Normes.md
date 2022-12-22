# MonoRepo

Nous avons décidé d'utiliser une approche MonoRepo pour ce projet comme décrit [ici](https://blog.bitsrc.io/why-go-monorepo-413dac00ce7d). De plus, nous estimons que faire du multi-repo aurait rajouté une complexité inutile pour ce projet. De plus, cela simplicite grandement la gestion des GitHub Actions 

# REST

## DataObject

### Endpoint

Selon la norme, les endpoints devrait être de la forme `data-object/v1/objects/{key}`. Cependant, cette approche rend la gestion des dossiers difficile et offre trop de flexibilité à l'utilisateur, ce qui peut conduire à des erreurs comme indiqué au début dans cette [réponse](https://stackoverflow.com/a/62217375). Pour gérer ce cas, nous sommes partis sur des endpoints de la forme `data-object/v1/objects?objetName={key}`.

# HTTPS

Dans un environnement de production, les microservices devraient utiliser [HTTPS](https://www.thomasvitale.com/https-spring-boot-ssl-certificate/). Cependant, pour des raisons de simplicité, nous avons décidé de ne pas le faire dans le cadre de ce projet. De plus, aucune story n'était prévue pour cette fonctionnalité.

# Docker

## Synchronisation des containers

Par défaut, les containers sont déjà synchronisés avec l'[hôte](https://stackoverflow.com/a/60982142) et il n'est pas possible de modifier l'heure des containers. Nous n'avons donc rien effectué par rapport à la story liée au serveur NTP.

## Usernamespace

Par défaut, Docker utilise le [usernamespace](https://docs.docker.com/engine/security/userns-remap/) `root`. Etant donné que nous n'avons rien livré sur AWS car cela n'était pas demandé, nous n'avons pas mis en place de remapping. Nous avons cependant fait en sorte que chaque container soit lancé avec un utilisateur non root car nous estimons que c'est une bonne pratique.