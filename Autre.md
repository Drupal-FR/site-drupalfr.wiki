## Pré-requis

* Composer 2
* PHP 7.3+ recommandé
* un serveur web (plutôt Apache) paramétré avec un virtual host sur un nom de domaine local
* une base de données (plutôt Mysql / Mariadb / Percona) avec un nom d'utilisateur
* un serveur Solr (6+, 7+ recommandé) paramétré avec la configuration fournie par le module search API solr (sinon certaines pages ou blocs ne fonctionneront pas)

Facultatif :
* un serveur Varnish : si non utilisé, configuration du module Purge à retirer
* un serveur Redis : si non utilisé, commenter la configuration dans le fichier `conf/drupal/default/settings.local.php`
* NodeJs (8+) : pour pouvoir compiler les assets

Voir les Dockerfile suivants pour avoir plus de détails sur les librairies installées :
* https://gitlab.com/florenttorregrosa-docker/images/docker-drupal-php/-/blob/develop/docker-images/drupal-php/7.3/apache/Dockerfile
* https://gitlab.com/florenttorregrosa-docker/images/docker-drupal-php-dev/-/blob/develop/docker-images/drupal-php-dev/7.3/apache/Dockerfile

## Installation

* Se placer à la racine du projet
* Lancer le script : `scripts/init.sh`
* Adapter les fichiers suivants à votre configuration:
  * scripts/script-parameters.local.sh
  * conf/drupal/default/settings.local.php
* Lancer le script : `scripts/install.sh`