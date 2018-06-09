## Spécificités sous Windows

## Installation

* Se placer à la racine du projet
* Lancer le script : `scripts/init.sh`
* Adapter les fichiers suivants à votre configuration :
  * .env
      * spécificité sous Windows : Mettre dans le fichier une ligne `COMPOSE_CONVERT_WINDOWS_PATHS=1`
  * docker-compose.yml
  * scripts/script-parameters.local.sh
  * conf/drupal/default/settings.local.php
* Exécuter les commandes suivantes :

```bash
docker-compose pull
docker-compose up
```

* Dans un autre terminal, pour se connecter au conteneur web :

```bash
docker-compose exec web /bin/bash
```

* Exécuter les commandes suivantes :

```bash
cd /project (si nécessaire)
./scripts/install.sh
```

## Traefik

S'il y a un reverse-proxy Traefik sur votre environnement de développement, vous pouvez accéder aux URLs suivantes :
* http://web.drupalfr8.docker.localhost
* http://varnish.drupalfr8.docker.localhost
* http://mail.drupalfr8.docker.localhost

D'autres noms de domaines peuvent être définis en utilisant les variables d'environnement, par exemple en utilisant un fichier .env. Voir le fichier example.env pour les variables disponibles.

Une configuration Traefik et un docker-compose.yml sont dans le dossier `conf/traefik` pour faciliter l'utilisation.

Pour démarrer Traefik:

```bash
cd conf/traefik
docker-compose pull
docker-compose up
```

## Q/R
### Comment trouver les noms des conteneurs ?

Vous pouvez utiliser la commande `docker ps` qui liste tous les conteneurs Docker démarrés.

![docker PS](http://i.imgur.com/SDgHsqs.png)

### Comment utiliser Drush dans Docker ?

Vous devez soit être dans le dossier du projet (`/project`), soit dans le dossier docroot (`/project/www`).

Optionel : vous pouvez utiliser Drush dans le conteneur web en utilisant l'alias `@docker.default`:

```bash
drush @docker.default status
```

### Comment importer un dump custom ?

Placer le dump dans le dossier `backups` et alors dans le conteneur **web** vous pouvez utiliser la commande suivante :

```bash
zcat /project/backups/DUMP_NAME.sql.gz | mysql -u drupal -pdrupal -h mysql drupal
```

Ou les commandes suivantes :

```bash
cd /project/backups
tar -xvzf /project/backups/DUMP_NAME.sql.gz
cd ..
drush sql-cli < /project/backups/DUMP_NAME.sql
```
