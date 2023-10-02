## Légende
* **{options}** = paramètre obligatoire
* **(options)** = paramètre optionnel

## Répertoire
### `pwd`
* Afficher le nom du répertoire de travail en cours

### `mkdir (options) {répertoires}`
* Créer des répertoires
> Options:
> * `-m mode`, `--mode=mode` créer les répertoires avec le mode d'accès indiqué. Celui-ci est donné sous forme symbolique, comme dans chmod (1) en > utilisant le mode par défaut comme valeur de départ.
> * `-p`, `--parents` créer les répertoires parents s'ils manquent. Ils sont créés avec l'autorisation d'accès umask modifiée par « u+wx ». Ne pas considérer les répertoires déjà existants comme des erreurs. Ainsi, si le répertoire /a existe, alors « mkdir /a » est une erreur, mais « mkdir -p /a » n'en est pas une.
> * `--verbose` afficher un message pour chaque répertoire créé. Ceci est essentiellement utile en conjonction avec l'option --parents.

### `cd (répertoire)`